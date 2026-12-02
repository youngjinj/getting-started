# CUBRID SA vs CS 모드 성능 갭 분석 및 개선 — 최종 보고서

## 요약

CUBRID cub_cas의 SA 모드(in-process DB)와 CS 모드(TCP를 통한 별도 cub_server) 간 성능 갭을 분석하고,
코드 수정을 통해 **CS 모드 TPS를 9.6% 개선** (162.24 → 177.89 TPS)했습니다.

## 1. 벤치마크 환경

- CUBRID 11.5.0
- sysbench 1.0.17 oltp_read_write, 1 thread, 300초
- DB: sbtest_vc (5M rows x 8 tables)
- 설정: default 프로파일 (SQL_LOG=OFF, MIN/MAX_APPL=1)

## 2. 성능 비교

| 지표 | SA 모드 | CS (수정 전) | CS (수정 후) | 개선 |
|------|---------|-------------|-------------|------|
| TPS | 227.62 | 162.24 | **177.89** | +9.6% |
| Avg Latency (ms) | 4.39 | 6.16 | **5.62** | -8.8% |
| 95th Latency (ms) | 4.82 | 6.67 | **6.09** | -8.7% |
| Min Latency (ms) | 3.02 | 4.47 | **4.17** | -6.7% |

### SA↔CS 갭 변화
- 수정 전: 65.38 TPS 갭 (1.77ms/tx)
- 수정 후: 49.73 TPS 갭 (1.23ms/tx)
- **갭의 23.9% 제거**

## 3. 오버헤드 맵 (수정 전 기준)

### CPU 프로파일
| 프로세스 | %user | %system | %total |
|----------|-------|---------|--------|
| SA CAS | 62.0 | 20.7 | 82.7 |
| CS CAS | 11.2 | 16.8 | 28.0 |
| CS Server | 55.0 | 15.0 | 70.0 |
| CS 합계 | 66.2 | 31.8 | **98.0** |

### 트랜잭션당 오버헤드 분해 (1.77ms/tx)

| 항목 | 추정 시간 | 비중 | 분류 |
|------|----------|------|------|
| TCP 송수신 (loopback) | ~0.30ms | 17% | 구조적 |
| poll() 대기 (CAS측) | ~0.40ms | 23% | 구조적 (부분) |
| 직렬화/역직렬화 | ~0.15ms | 8% | 제거 가능 (부분) |
| 컨텍스트 스위칭 | ~0.25ms | 14% | 구조적 |
| 서버 디스패치 | ~0.15ms | 8% | 구조적 |
| 서버 추가 CPU | ~0.20ms | 11% | 구조적 (부분) |
| 라운드트립 수 | ~0.30ms | 17% | **제거 가능** |
| 합계 | ~1.75ms | 98% | |

## 4. 코드 수정 내역

### 수정 1: NET_DEFER_END_QUERIES_MAX 증가
- **파일**: `src/communication/network_interface_cl.c:94`
- **변경**: `#define NET_DEFER_END_QUERIES_MAX 5` → `10`
- **이유**: 서버 측은 이미 10 (`network_interface_sr.cpp:111`). 클라이언트를 일치시켜 QUERY_END 배치 크기 확대.
- **효과**: QUERY_END 라운드트립 감소 (~2회/tx)

### 수정 2: css_readn() poll 최적화
- **파일**: `src/connection/connection_support.cpp:392` (css_readn 함수)
- **변경**: `recv(MSG_DONTWAIT)`를 먼저 시도, 데이터가 있으면 poll 생략. EAGAIN일 때만 poll 폴백.
- **이유**: loopback TCP에서 서버 응답은 대부분 즉시 도착. poll()은 불필요한 추가 syscall.
- **효과**: 트랜잭션당 ~20-30개의 poll syscall 제거

### 수정 3: css_vector_send() poll 최적화
- **파일**: `src/connection/connection_support.cpp:969` (css_vector_send 함수)
- **변경**: writev()를 먼저 시도, EAGAIN일 때만 poll 폴백.
- **이유**: loopback TCP 전송 버퍼는 거의 항상 사용 가능. 사전 poll 불필요.
- **효과**: 트랜잭션당 ~10-20개의 poll syscall 제거

## 5. 남은 갭 분석

수정 후에도 49.73 TPS (1.23ms/tx) 갭이 남아 있습니다. 이는 주로:

1. **구조적 TCP 왕복 비용** (~0.30ms): loopback이라도 TCP 패킷 처리 비용 존재
2. **컨텍스트 스위칭** (~0.25ms): CAS↔Server 프로세스 간 전환
3. **서버 디스패치 오버헤드** (~0.15ms): 요청 수신, 스레드 할당, 응답 전송
4. **남은 poll 호출**: EAGAIN이 발생하는 경우 여전히 poll 필요

### 추가 최적화 기회 (미구현)
- **PREPARE+EXECUTE 통합**: `qmgr_prepare_and_execute_query()` 활용으로 ~18 라운드트립 추가 절감 가능
- **Unix Domain Socket**: TCP loopback 대신 UDS 사용으로 패킷 처리 비용 절감
- **FETCH 인라이닝**: 작은 결과셋을 EXECUTE 응답에 포함하여 별도 FETCH 라운드트립 제거

## 6. 파일 목록

- `.omc/analysis/sa-vs-cs-overhead-map.md` — 상세 오버헤드 맵
- `.omc/analysis/code-path-analysis.md` — SA/CS 코드 경로 분석
- `.omc/analysis/sa_profile/sysbench_output.txt` — SA 모드 벤치마크 결과
- `.omc/analysis/cs_profile/sysbench_output.txt` — CS 모드 (수정 전) 결과
- `.omc/analysis/cs_optimized/sysbench_output.txt` — CS 모드 (수정 후) 결과
- `.omc/specs/deep-interview-cubrid-sa-cs-gap.md` — Deep Interview 스펙
- `.omc/plans/ralplan-sa-cs-gap.md` — Ralplan 합의 계획
