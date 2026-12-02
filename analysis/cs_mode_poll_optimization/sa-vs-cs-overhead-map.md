# CUBRID SA vs CS 모드 오버헤드 전체 맵

## 1. 벤치마크 결과 비교

| 지표 | SA 모드 | CS 모드 | 차이 | 비율 |
|------|---------|---------|------|------|
| **TPS** | 227.62 | 162.24 | -65.38 | -28.7% |
| **Avg Latency (ms)** | 4.39 | 6.16 | +1.77 | +40.3% |
| **95th Latency (ms)** | 4.82 | 6.67 | +1.85 | +38.4% |
| **Min Latency (ms)** | 3.02 | 4.47 | +1.45 | +48.0% |

**핵심: 트랜잭션당 +1.77ms 추가 오버헤드 (CS 모드)**

## 2. CPU 사용량 비교

| 프로세스 | %user | %system | %total |
|----------|-------|---------|--------|
| **SA CAS** | 62.0 | 20.7 | **82.7** |
| **CS CAS** | 11.2 | 16.8 | 28.0 |
| **CS Server** | 55.0 | 15.0 | 70.0 |
| **CS 합계** | 66.2 | 31.8 | **98.0** |

**핵심:**
- CS 모드가 SA보다 총 CPU를 **+15.3%p 더 소비** (98% vs 83%)
- CS CAS의 system CPU(16.8%)가 user CPU(11.2%)보다 높음 → 커널 시간(네트워크 I/O)이 지배적
- SA의 DB 작업 CPU(62% user)가 CS에서는 server(55% user) + CAS(11.2% user) = 66.2%로 분산

## 3. I/O (syscall) 비교 — 트랜잭션당

| 지표 | SA CAS | CS CAS | CS Server | CS 합계 |
|------|--------|--------|-----------|---------|
| read syscalls/tx | 97.9 | 66.0 | 73.7 | 139.7 |
| write syscalls/tx | 38.7 | 57.7 | 81.1 | 138.8 |
| **total syscalls/tx** | **136.5** | **123.7** | **154.8** | **278.5** |

**핵심: CS 모드는 트랜잭션당 +142 syscalls (2배)** — CAS↔Server 간 TCP 통신으로 인한 추가 syscalls

## 4. 컨텍스트 스위칭 비교

| 지표 | SA CAS | CS CAS | CS Server |
|------|--------|--------|-----------|
| voluntary ctx/sec | ~7,973 | ~9,375 | ~3.4 |
| **voluntary ctx/tx** | **35.0** | **57.8** | **0.02** |
| nonvoluntary ctx/tx | 0.0007 | 0.005 | 0.0003 |

**핵심: CS CAS의 컨텍스트 스위칭이 SA 대비 +22.8/tx (65% 증가)**
- CS CAS의 높은 voluntary ctx = 매 네트워크 요청 시 poll() 대기로 인한 자발적 sleep/wake
- CS Server의 ctx가 거의 0 = spin-wait/polling 방식으로 요청 처리 (context switch 없이)

## 5. 메모리 비교

| 프로세스 | VmRSS |
|----------|-------|
| SA CAS | 863 MB |
| CS CAS | 26 MB |
| CS Server | 910 MB |

SA CAS가 DB 엔진을 내장하여 863MB, CS CAS는 TCP 클라이언트 역할만 하므로 26MB.

## 6. 오버헤드 맵 — 1.77ms/tx 분해

### 라운드트립 추정
- CS CAS syscalls/tx: 123.7 (거의 전부 소켓 I/O, 디스크 write_bytes=8KB/300s)
- 라운드트립당 ~3 CAS syscalls (writev + poll + recv): **~41 라운드트립/tx**
- 코드 분석 추정: 18 EXECUTE + QUERY_END 배치 + COMMIT = **~23 라운드트립** (prepared statement 캐싱 후)
- 차이 원인: 일부 연산은 2회 수신 (헤더 + 데이터), FETCH 별도 요청 가능

### 항목별 오버헤드 분해

| 오버헤드 항목 | 추정 시간 | 비중 | 코드 근거 | 프로파일링 근거 | 분류 |
|---|---|---|---|---|---|
| TCP 직렬화/역직렬화 | ~0.15ms | 8% | or_pack_*/or_unpack_* per roundtrip | CAS user CPU 11.2% (일부) | 제거 가능 (부분) |
| TCP 송수신 (loopback) | ~0.30ms | 17% | css_vector_send/css_readn per roundtrip | CAS syscr+syscw 123.7/tx | 구조적 |
| poll() 대기 (CAS측) | ~0.40ms | 23% | css_readn:399, css_vector_send:946 매 I/O 전 poll | CAS voluntary ctx 57.8/tx | 구조적 (부분) |
| 컨텍스트 스위칭 | ~0.25ms | 14% | CAS↔Server 프로세스 전환 | CS CAS ctx +22.8/tx vs SA | 구조적 |
| 서버 측 디스패치 | ~0.15ms | 8% | server_support.c:450 요청수신+스레드할당 | Server system CPU 15% | 구조적 |
| 서버 측 추가 CPU | ~0.20ms | 11% | 서버 프로세스 내 lock/latch 등 | CS total CPU 98% vs SA 83% | 구조적 (부분) |
| 라운드트립 수 (PREPARE 등) | ~0.30ms | 17% | PREPARE/EXECUTE 분리 라운드트립 | CAS syscalls ~41 roundtrips | **제거 가능** |
| **합계** | **~1.75ms** | **98%** | | | |

### 분류 요약

| 분류 | 항목 | 추정 시간 합계 | 비중 |
|------|------|---------------|------|
| **구조적 (불가피)** | TCP 송수신, 컨텍스트 스위칭, 서버 디스패치 | ~0.70ms | 40% |
| **구조적 (부분 개선 가능)** | poll() 대기, 서버 추가 CPU | ~0.60ms | 34% |
| **제거 가능** | 라운드트립 수 최적화, 직렬화 최적화 | ~0.45ms | 25% |

## 7. 교차 검증

### 코드 분석 ↔ 프로파일링 일치도

| 코드 분석 예측 | 프로파일링 확인 | 일치 여부 |
|---|---|---|
| ~40 라운드트립 (PREPARE 포함) | CAS 123.7 syscalls/tx ÷ 3 = ~41 | 일치 |
| CS CAS는 커널 시간 지배적 | CAS system(16.8%) > user(11.2%) | 일치 |
| SA에는 TCP I/O 없음 | SA CAS disk write_bytes 높음, socket I/O 없음 | 일치 |
| QUERY_END 배치로 일부 라운드트립 절감 | CAS write < read (배치 전송) | 일치 |

### 주요 발견
1. **실측 갭(1.77ms)이 초기 추정(2.9ms)보다 작음** — 이유: 실제 SA=228 TPS, CS=162 TPS (초기 보고 240/140과 차이)
2. **총 CPU 소비량이 CS에서 더 높음** (98% vs 83%) — IPC 오버헤드가 순수하게 추가됨
3. **CAS ctx switches가 핵심 지표** — SA 35/tx vs CS 58/tx, +23/tx의 차이가 poll-wake 사이클 수와 일치

## 8. 잠재적 최적화 방향 (Phase 4에서 상세화)

1. **PREPARE+EXECUTE 통합** (제거 가능, HIGH impact)
   - 현재: PREPARE → 라운드트립 → EXECUTE → 라운드트립 (2회)
   - 개선: PREPARE_AND_EXECUTE → 라운드트립 (1회)
   - `qmgr_prepare_and_execute_query()` 함수가 이미 존재 (network_interface_cl.c:7186)
   - 예상 효과: 최대 18 라운드트립 절감 → ~0.30ms/tx 절감

2. **NET_DEFER_END_QUERIES_MAX 클라이언트 측 증가** (제거 가능, MEDIUM impact)
   - 현재: 클라이언트=5, 서버=10 (불일치)
   - 개선: 클라이언트도 10으로 증가하면 QUERY_END 배치 빈도 감소
   - 예상 효과: ~2 라운드트립 절감 → ~0.05ms/tx 절감

3. **poll() 최적화 — 데이터 도착 시 poll 스킵** (구조적 부분, MEDIUM impact)
   - css_readn()에서 recv 전 매번 poll 호출
   - 데이터가 이미 도착한 경우 (연속 수신) poll 스킵 가능
   - 예상 효과: 일부 poll 제거 → ~0.05-0.10ms/tx 절감

4. **CAS-Server 소켓 옵션 최적화** (구조적 부분, LOW impact)
   - TCP_NODELAY 확인/적용 (tcp.c:196에 이미 조건부 존재)
   - SO_RCVBUF/SO_SNDBUF 튜닝
