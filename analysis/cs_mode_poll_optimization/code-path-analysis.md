# CUBRID SA vs CS 모드 코드 경로 분석

## 분석 대상
- `/home/perfopt/github/cubrid/src/communication/network_interface_cl.c` -- CS/SA 분기점 (156개 `#if defined(CS_MODE)` 블록, 11,513줄)
- `/home/perfopt/github/cubrid/src/communication/network_cl.c:474-543` -- `net_client_request_internal()` 핵심 전송
- `/home/perfopt/github/cubrid/src/connection/client_support.cpp:351-382` -- `css_send_req_to_server()` TCP 통신
- `/home/perfopt/github/cubrid/src/connection/connection_support.cpp:907-1004` -- `css_vector_send()` poll()+writev()
- `/home/perfopt/github/cubrid/src/connection/connection_support.cpp:369-489` -- `css_readn()` poll()+recv()
- `/home/perfopt/github/cubrid/src/connection/connection_defs.h:381-392` -- NET_HEADER 구조체 (28바이트)
- `/home/perfopt/github/cubrid/src/connection/tcp.c:178-204` -- TCP 소켓 옵션 (TCP_NODELAY 등)
- `/home/perfopt/github/cubrid/src/communication/network_sr.c:780-913` -- `net_server_request()` 서버 측 디스패치
- `/home/perfopt/github/cubrid/src/communication/network_interface_sr.cpp:3128-3163` -- `stran_server_commit()` 서버 측 COMMIT 핸들러
- `/home/perfopt/github/cubrid/src/connection/server_support.c:450-503` -- `css_internal_request_handler()` 요청 수신/스레드 할당

## 1. SA 모드 코드 경로

### enter_server() / exit_server() (network_interface_cl.c:119-173)
SA 모드에서는 모든 DB 호출이 동일 프로세스 내에서 직접 실행:
```
enter_server()    → db_on_server++, 에러 스택 push, private heap 설정
xlocator_fetch()  → 서버 함수 직접 호출 (in-process)
exit_server()     → db_on_server--, 에러 스택 pop
```
오버헤드: **수십 나노초** (카운터 증감, 스택 관리)

## 2. CS 모드 코드 경로

### 요청 1회당 경로:
```
[CAS 측]
or_pack_*()                    → 파라미터 직렬화
net_client_request_internal()  → NET_HEADER(28B) 구성 + 전송
  css_send_req_to_server()     → connection lookup + css_send_req_with_2_buffers
    css_vector_send()          → poll(POLLOUT) + writev()  [1회 poll + 1회 writev]
  css_receive_data_from_server() → 응답 대기
    css_readn()                → poll(POLLIN) + recv()     [1회 poll + 1회 recv]
    css_readn()                → poll(POLLIN) + recv()     [헤더 + 데이터 별도 수신]
or_unpack_*()                  → 응답 역직렬화

[cub_server 측]
css_internal_request_handler() → 요청 수신 + 스레드 할당
net_server_request()           → 요청 디스패치 + 서버 함수 실행
  → xlocator_fetch() 등       → 실제 DB 작업 (SA와 동일)
  → css_send_data()            → 응답 직렬화 + TCP 전송
```

### 요청 1회당 오버헤드 추정: ~65-150 마이크로초
- 직렬화/역직렬화: ~5-10μs
- poll() x 2-3회: ~10-30μs
- writev()/recv(): ~5-10μs
- TCP loopback 왕복: ~10-30μs
- 서버 측 디스패치: ~5-10μs
- 컨텍스트 스위칭: ~10-30μs

## 3. Sysbench oltp_read_write 라운드트립 분석

sysbench oltp_read_write 1 트랜잭션:
- 10 point SELECTs
- 1 range SELECT (SUM)
- 1 range SELECT (ORDER BY)
- 1 range SELECT (DISTINCT)
- 1 UPDATE (indexed)
- 1 UPDATE (non-indexed)
- 1 DELETE
- 1 INSERT
- 1 COMMIT

**총 18개 SQL문 + 1 COMMIT = 약 40 라운드트립**
(PREPARE x 18 + EXECUTE x 18 + QUERY_END 배치 3 + COMMIT 1)

## 4. 기존 CS 모드 최적화 메커니즘

1. **QUERY_END 지연 배치**: `NET_DEFER_END_QUERIES_MAX=5` (network_interface_cl.c:94)
   - 매 쿼리 종료를 개별 전송하지 않고 최대 5개까지 모아서 배치 처리
2. **COMMIT에 지연된 QUERY_END 포함**: (network_interface_cl.c:2946-2952)
   - COMMIT 시 미처리된 QUERY_END를 함께 전송
3. **EXECUTE_WITH_COMMIT 플래그**: (query_list.h:573)
4. **작은 바인드 데이터 인라이닝**: `EXECUTE_QUERY_WITHOUT_DATA_BUFFERS` (network_interface_cl.c:6960)
   - 512B 미만 바인드 데이터는 별도 버퍼 없이 인라인 전송

## 5. 핵심 결론

### 갭 추정 (40 라운드트립 × ~69μs = 2.76ms/tx)
- SA: 4.39ms/tx (직접 함수 호출)
- CS: 7.14ms/tx (40 라운드트립 네트워크 오버헤드 추가)
- 차이: 2.75ms/tx → 40 라운드트립 × ~69μs/라운드트립

### 잠재적 최적화 방향
1. **PREPARE+EXECUTE 통합**: 현재 PREPARE와 EXECUTE가 별도 라운드트립. 통합하면 ~18 라운드트립 절감 → ~22 라운드트립으로 감소 가능
2. **배치 크기 확대**: NET_DEFER_END_QUERIES_MAX를 5 이상으로 확대
3. **poll() 호출 최적화**: non-blocking read에서 데이터가 이미 도착한 경우 poll 스킵
4. **파이프라이닝**: 연속 요청을 파이프라인으로 전송 (응답 대기 없이)
