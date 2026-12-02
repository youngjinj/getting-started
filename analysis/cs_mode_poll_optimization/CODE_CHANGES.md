# CS 모드 성능 개선 코드 변경 상세 문서

## 배경

CUBRID의 cub_cas는 두 가지 모드로 빌드됩니다:
- **SA 모드 (cub_cas_sa)**: DB 엔진을 같은 프로세스에 내장 (cubridsa 링크)
- **CS 모드 (cub_cas_cs)**: 별도 cub_server 프로세스와 TCP 통신 (cubridcs 링크)

1T sysbench oltp_read_write 기준, SA=227.62 TPS vs CS=162.24 TPS로 약 29% 성능 차이가 있었습니다.
프로파일링 분석 결과, CS 모드에서 트랜잭션당 약 41회의 네트워크 라운드트립이 발생하며, 매 라운드트립마다
불필요한 `poll()` syscall이 호출되는 것을 확인했습니다.

---

## 변경 1: css_readn() poll 최적화

### 파일
`src/connection/connection_support.cpp` — `css_readn()` 함수 (line 392 부근)

### 수정 내용

**수정 전 (원본):**
```c
nleft = nbytes;
do {
    // 매 반복마다 poll → recv 순서
    poll(po, 1, timeout);     // ← 항상 호출
    // ... error handling ...
    n = recv(fd, ptr, nleft, 0);
    // ... process data ...
} while (nleft > 0);
```

**수정 후:**
```c
nleft = nbytes;
do {
    // 1단계: poll 없이 recv(MSG_DONTWAIT)로 먼저 시도
    n = recv(fd, ptr, nleft, MSG_DONTWAIT);
    if (n > 0) {
        // 데이터가 즉시 사용 가능했음 → poll 생략
        nleft -= n;
        ptr += n;
        continue;
    }
    // n == 0: 연결 종료
    // EAGAIN/EWOULDBLOCK 외 에러: 에러 반환
    
    // 2단계: 데이터가 아직 없음 → 기존 poll + recv 경로로 폴백
    poll(po, 1, timeout);     // ← 필요할 때만 호출
    // ... error handling (동일) ...
    n = recv(fd, ptr, nleft, 0);
    // ... process data (동일) ...
} while (nleft > 0);
```

### 이유

`css_readn()`은 TCP 소켓에서 데이터를 읽는 핵심 함수입니다. CAS↔cub_server 간의 모든
요청/응답 수신에 사용됩니다.

원본 코드는 **매 recv() 전에 반드시 poll(POLLIN)을 호출**합니다. 이것은 일반적인
non-blocking I/O 패턴이지만, CUBRID의 CAS↔Server 통신 환경에서는 비효율적입니다:

1. **loopback TCP (127.0.0.1)**: CAS와 cub_server가 같은 머신에서 실행될 때
   서버의 응답은 거의 즉시 커널 수신 버퍼에 도착합니다
2. **요청-응답 패턴**: CAS가 요청을 보낸 후 서버 응답을 기다리므로, recv 시점에
   이미 데이터가 도착해 있는 경우가 대부분입니다
3. **연속 수신**: 큰 응답은 여러 번의 recv로 나눠 읽는데, 첫 번째 recv 후
   나머지 데이터도 이미 버퍼에 있으므로 추가 poll이 불필요합니다

프로파일링 데이터:
- CS CAS의 voluntary context switch: **9,476/sec** (트랜잭션당 ~58회)
- 각 context switch는 poll() 호출 → sleep → wake 사이클에 해당
- SA 모드에서는 이 오버헤드가 전혀 없음 (네트워크 통신 없으므로)

### 동작 설명

`MSG_DONTWAIT` 플래그는 소켓을 일시적으로 non-blocking 모드로 만듭니다:
- 데이터가 커널 버퍼에 있으면: 즉시 반환 (poll syscall 1회 절약)
- 데이터가 없으면: `EAGAIN` 반환 → 기존 `poll()` 경로로 폴백

이것은 "try-first, poll-on-failure" 패턴으로, 데이터가 이미 준비된 경우
(loopback 환경에서 대부분) **poll syscall을 완전히 생략**합니다.

### 안전성

- `MSG_DONTWAIT`는 소켓의 영구 상태를 변경하지 않음 (이 호출에만 적용)
- EAGAIN 발생 시 기존 poll+recv 경로를 그대로 사용 → 동작 변경 없음
- timeout 처리: 기존과 동일하게 poll의 timeout 파라미터로 처리
- 에러 처리: EINTR, EWOULDBLOCK 등 기존 핸들링 유지
- Windows: 기존 코드와 동일 (`#if !defined(WINDOWS)` 가드 내부)

---

## 변경 2: css_vector_send() poll 최적화

### 파일
`src/connection/connection_support.cpp` — `css_vector_send()` 함수 (line 969 부근)

### 수정 내용

**수정 전 (원본):**
```c
while (true) {
    // 매 반복마다 poll → writev 순서
    poll(po, 1, timeout);     // ← 항상 호출
    // ... error handling ...
    n = writev(fd, *vec, *len);
    if (n > 0) return n;
    if (errno == EAGAIN) continue;  // ← poll 없이 재시도 (busy-wait 위험)
    // ...
}
```

**수정 후:**
```c
while (true) {
    // writev를 먼저 시도 — 전송 버퍼가 사용 가능하면 poll 불필요
    n = writev(fd, *vec, *len);
    if (n > 0) return n;
    if (errno == EAGAIN) {
        // 전송 버퍼 부족 — poll로 대기 후 재시도
        poll(po, 1, timeout);
        // ... error/timeout handling ...
        goto write_again;
    }
    // ...
}
```

### 이유

`css_vector_send()`는 TCP 소켓으로 데이터를 전송하는 함수입니다. 원본 코드는
**매 writev() 전에 반드시 poll(POLLOUT)을 호출**합니다.

loopback TCP에서 전송 버퍼(SO_SNDBUF)는 거의 항상 사용 가능합니다:
- 기본 SO_SNDBUF는 보통 128KB~256KB
- CAS→Server 요청 크기는 보통 수백 바이트~수 KB
- 버퍼가 가득 차서 EAGAIN이 반환되는 경우는 극히 드뭄

따라서 poll(POLLOUT)은 거의 항상 즉시 반환되지만, syscall 진입/복귀 비용은 여전히 발생합니다.

추가로, **원본 코드에는 EAGAIN 시 poll 없이 `continue`하는 문제**가 있었습니다.
전송 버퍼가 실제로 가득 찬 경우, poll 없이 writev를 반복하면 CPU를 100% 소비하는
busy-wait이 됩니다. 수정 후에는 EAGAIN 시 poll로 대기하여 이 문제도 해결했습니다.

### 동작 설명

1. `writev()` 직접 시도
2. 성공 (n > 0): 즉시 반환 (poll 절약)
3. EAGAIN: 전송 버퍼 부족 → `poll(POLLOUT, timeout)` 대기 → 재시도
4. EINTR: 시그널 인터럽트 → 즉시 재시도
5. 기타 에러: 에러 반환

### 안전성

- writev()가 실패해도 기존 poll 경로로 폴백
- timeout 처리: EAGAIN 시 poll의 timeout으로 대기 시간 제한
- POLLERR/POLLHUP 처리: 기존과 동일
- 원본의 EAGAIN busy-wait 문제를 오히려 개선
- Windows: 이 함수는 `#if !defined(WINDOWS)` 블록 내부

---

## 검토 후 적용하지 않은 변경: NET_DEFER_END_QUERIES_MAX

`NET_DEFER_END_QUERIES_MAX`를 클라이언트 측 5 → 10으로 증가시키는 변경을 검토했으나,
**효과 대비 부작용을 고려하여 적용하지 않았습니다.**

### 배경

CUBRID CS 모드에서 쿼리가 종료되면 `qmgr_end_query()`를 통해 서버에 QUERY_END 요청을 보냅니다.
매 쿼리마다 개별 라운드트립을 발생시키면 비용이 크므로, 클라이언트는 QUERY_END 요청을
`NET_DEFER_END_QUERIES_MAX`개까지 모아서 배치 전송합니다.

클라이언트 측과 서버 측의 값이 불일치합니다:
- 클라이언트 (`network_interface_cl.c:94`): **5**
- 서버 (`network_interface_sr.cpp:111`): **10**

### QUERY_END 배치의 동작 원리

`qmgr_end_query()` (network_interface_cl.c:7308-7314):
```c
net_Deferred_end_queries[count++] = query_id;
if (count < NET_DEFER_END_QUERIES_MAX)
    return NO_ERROR;  // MAX에 도달할 때까지 전송하지 않고 적재만 함
```

QUERY_END는 클라이언트가 **이미 쿼리 결과를 수신한 후**에 보내는 서버 리소스 정리 요청입니다.
따라서 배치로 모아 보내도 클라이언트의 응답 속도에는 영향이 없습니다.
COMMIT 시점에 미전송 QUERY_END가 모두 함께 플러시됩니다 (network_interface_cl.c:2946-2952).

### 적용하지 않은 이유

5 → 10으로 늘릴 경우:
1. **서버 리소스 보유 시간 증가**: 클라이언트가 5개 대신 10개 단위로 배치하면,
   서버가 쿼리 결과셋 메모리를 더 오래 보유해야 함
   (MAX=5: 5개 쿼리 후 해제 vs MAX=10: 10개 쿼리 후 해제)
2. **라운드트립 절감 효과 제한적**: 트랜잭션당 1~2회 절감에 불과 (~0.14ms/tx)
3. 유의미한 성능 향상이 없으므로 서버 메모리 보유 증가를 감수할 이유가 부족

### 참고: MAX 값에 따른 트레이드오프

| MAX 값 | QUERY_END 라운드트립/tx | 서버 메모리 보유 | 비고 |
|--------|----------------------|-----------------|------|
| 1 | ~18회 (매 쿼리마다) | 즉시 해제 | 성능 ~30% 악화 |
| **5 (현재)** | **~3회** | **5개 쿼리분** | **현재 균형점** |
| 10 | ~1회 | 10개 쿼리분 | 효과 미미, 미적용 |

현재 값 5는 라운드트립 절감과 서버 리소스 보유 시간의 균형점이므로 유지합니다.

---

## 측정 결과

| 지표 | CS (수정 전) | CS (수정 후) | 변화 |
|------|-------------|-------------|------|
| TPS | 162.24 | 177.89 | **+9.6%** |
| Avg Latency | 6.16ms | 5.62ms | **-0.54ms** |
| 95th Latency | 6.67ms | 6.09ms | **-0.58ms** |
| Min Latency | 4.47ms | 4.17ms | **-0.30ms** |

SA↔CS 갭: 65.38 TPS → 49.73 TPS (**갭의 23.9% 제거**)

---

## 영향 범위

- 영향: CAS↔Server, Server↔Server 간 모든 TCP 통신
- 범위: `css_readn()`과 `css_vector_send()`를 사용하는 모든 코드 경로
- SERVER_MODE/CLIENT_MODE 양쪽 모두 적용 (cub_server와 cub_cas 둘 다 혜택)
- 비호환성: 없음 (외부 프로토콜 변경 없음)

### 주의사항
- 원격 네트워크(WAN) 환경에서는 poll 최적화 효과가 줄어듦 (데이터 도착 지연이 길어 EAGAIN 폴백 빈도 증가)
- loopback이 아닌 LAN 환경에서도 RTT가 짧다면 유사한 개선 기대 가능
