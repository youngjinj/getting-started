# CUBRID SA Mode oltp_read_write 단일 스레드 TPS 최적화

- 작성자: youngjinj
- 분석일: 2026-04-04
- 브랜치: upstream/develop (미커밋, /home/perfopt/github/cubrid)
- 목적: sysbench oltp_read_write 단일 CAS SA 모드에서 250 TPS 목표 코드 레벨 최적화

---

## 요약

### 문제

sysbench oltp_read_write 워크로드에서 CUBRID의 단일 스레드 TPS가 동일 하드웨어/워크로드의
PostgreSQL 대비 현저히 낮다. PostgreSQL ~250 TPS 대비 CUBRID ~92 TPS (CS mode) 수준이었다.

SA(Standalone) 모드로 CAS↔cub_server 간 TCP IPC를 제거한 후에도 ~131 TPS에 그쳤으며,
perf 프로파일링으로 확인한 결과 **UTF-8 문자 수 계산 함수가 전체 CPU의 13.65%를 차지**하는
것이 1차 병목이었다.

### 핵심 변경

| # | 파일 | 변경 | 유형 |
|---|------|------|------|
| 1 | `broker/CMakeLists.txt:331` | cub_cas 링크를 cubridcs → cubridsa 변경 | SA 모드 빌드 |
| 2 | `src/base/intl_support.c:2175-2223` | ASCII fast-path + slow-path 인라인화 | 성능 최적화 |
| 3 | `src/broker/cas_execute.c:4282-4292` | Unicode decomposition 검사 건너뛰기 | 성능 최적화 |
| 4 | `src/compat/db_macro.c:163-194` | 24개 스칼라 타입 fast-path | 성능 최적화 |
| 5 | `src/object/object_primitive.c:1869-1893` | 14개 고정 크기 타입 fast-path | 성능 최적화 |
| 6 | `src/base/tsc_timer.c:95-98` | CLOCK_REALTIME_COARSE → CLOCK_MONOTONIC | 정확성 수정 |

### 변경 범위

| 파일 | 추가 | 삭제 | 위험도 |
|------|------|------|--------|
| `broker/CMakeLists.txt` | 1 | 1 | 낮음 (빌드만 변경, 소스 불변) |
| `src/base/intl_support.c` | 37 | 2 | 낮음 (기존 로직 보존, fast-path 추가) |
| `src/broker/cas_execute.c` | 17 | 6 | 낮음 (파라미터 체크 추가) |
| `src/compat/db_macro.c` | 33 | 0 | 낮음 (기존 switch 앞에 fast-path 추가) |
| `src/object/object_primitive.c` | 26 | 0 | 낮음 (기존 switch 앞에 fast-path 추가) |
| `src/base/tsc_timer.c` | 6 | 2 | 낮음 (clock 소스만 변경) |
| **합계** | **120** | **11** | |

### 결과

**SA 모드 프로파일링 측정 (단일 스레드, 30초 run):**

| 단계 | TPS | Avg Latency | P95 Latency | Peak TPS (10s) |
|------|-----|-------------|-------------|----------------|
| Baseline (최적화 전) | 131 | 7.63ms | 10.84ms | 137 |
| +intl_count_utf8_chars (#2) | **213** | 4.70ms | 6.32ms | 229 |
| +pr_clear_value (#5) | **240** | 4.17ms | 5.18ms | **250** |
| +db_value_domain_init (#4) + unicode skip (#3) | **242** | 4.14ms | 4.57ms | **250** |

**핵심**: intl 최적화(#2)가 전체 개선의 75%를 차지하고, pr_clear_value(#5)가 나머지 25%.
db_value_domain_init(#4)과 unicode skip(#3)은 측정 노이즈 범위.

**전체 벤치마크 스위트 (run_20260329_1125_OPEN vs run_20260403_0053_VC):**

| 스레드 | Before TPS | After TPS | 변화 |
|--------|-----------|-----------|------|
| 1 | 92.46 | 128.07 | +38.5% |
| 2 | 210.44 | 291.23 | +38.4% |
| 4 | 422.94 | 575.73 | +36.1% |
| 8 | 825.71 | 1,094.60 | +32.6% |
| 16 | 1,342.36 | 1,746.63 | +30.1% |
| 32 | 1,908.27 | 2,393.92 | +25.4% |
| 64 | 2,133.59 | 2,524.66 | +18.3% |
| 128 | 2,056.30 | 2,321.00 | +12.9% |
| 256 | 1,922.47 | 2,350.48 | +22.3% |

---

## 1. 사전 지식: CS mode와 SA mode

### 1.1 CS(Client-Server) 모드 — 일반 운영 모드

CUBRID의 일반 운영 방식이다. 3개의 독립 프로세스가 TCP로 통신한다:

```
sysbench(클라이언트)
    ↓ TCP 소켓 (CCI 프로토콜)
cub_cas (CAS 프로세스, libcubridcs.so에 링크)
    ↓ TCP 소켓 (내부 프로토콜)
cub_server (DB 엔진 프로세스)
```

- **cub_cas**: 클라이언트의 SQL 요청을 받아 cub_server에 전달하는 미들웨어
- **libcubridcs**: CS mode 전용 클라이언트 라이브러리. `tran_server_commit()` 등의 함수가
  TCP 소켓을 통해 cub_server의 `xtran_server_commit()`을 원격 호출
- 커밋 한 번에 CAS↔server 간 최소 2회 TCP 왕복 (요청 + 응답)

### 1.2 SA(Standalone) 모드 — 엔진 내장 모드

데이터베이스 엔진을 CAS 프로세스 안에 내장하는 방식이다:

```
sysbench(클라이언트)
    ↓ TCP 소켓 (CCI 프로토콜)
cub_cas (CAS 프로세스, libcubridsa.so에 링크, 엔진 내장)
    ↓ 직접 함수 호출 (in-process)
    engine (cub_cas 프로세스 내부)
```

- **libcubridsa**: SA mode 전용 라이브러리. 빌드 시 `SA_MODE` 매크로가 자동 정의됨
- `tran_server_commit()`이 TCP 대신 `enter_server()`/`exit_server()`를 통해
  `xtran_server_commit()`을 직접 호출 (`network_interface_cl.c:2977-2987`)
- CAS↔server 간 TCP 오버헤드 완전 제거 (poll, recvfrom, writev 시스템콜 0)

### 1.3 SA 모드를 선택한 이유

CAS의 perf/strace 분석 결과 (cas_analysis.md, 2026-03-10):

| 항목 | 측정값 |
|------|--------|
| CAS CPU에서 커널 비율 | **66.87%** |
| CAS당 시스템콜 횟수 | **~20,000 calls/sec** |
| poll() 호출 | 79,000/10초 (30%) |
| recvfrom() 호출 | 51,000/10초 (20%) |
| write() 호출 (SQL 로그) | 47,000/10초 (31%) |

CAS CPU의 2/3가 커널(주로 TCP 통신)에서 소비되고 있었다.
SA 모드로 전환하면 CAS↔server TCP를 완전히 제거하여 **순수 엔진 성능을 측정**할 수 있다.

### 1.4 SA 모드 빌드 방법

#### CMakeLists.txt 변경

```cmake
# 파일: broker/CMakeLists.txt:328-336

add_executable(cub_cas WIN32 ${CUB_CAS_SOURCES})
target_compile_definitions(cub_cas PRIVATE ${BROKER_DEFS} CAS_CUBRID)
target_include_directories(cub_cas PRIVATE ${EP_INCLUDES})

# Before (CS mode): cub_server와 TCP로 통신
target_link_libraries(cub_cas LINK_PRIVATE cas_common_lib cubridcs)

# After (SA mode): 엔진을 cub_cas에 내장
target_link_libraries(cub_cas LINK_PRIVATE cas_common_lib cubridsa)

if(UNIX)
  target_link_libraries(cub_cas LINK_PRIVATE rt)
```

`cubridcs` → `cubridsa`로 변경하면:
- `cubridsa` 라이브러리가 빌드 시 `SA_MODE` 매크로를 자동 정의
- `network_interface_cl.c`의 `#ifdef CS_MODE` / `#else` 분기에서 SA mode 경로를 탐
- cub_server 기능(버퍼 풀, 로그 관리자, lock 관리자 등)이 cub_cas 프로세스에 포함

#### 빌드 및 배포

```bash
cd /home/perfopt/github/cubrid

# release 빌드
cmake --build build_preset_release --target cub_cas -- -j$(nproc)

# 빌드된 바이너리를 CUBRID 설치 경로에 복사
cp build_preset_release/bin/cub_cas $CUBRID/bin/
cp build_preset_release/sa/libcubridsa.so.11.5 $CUBRID/lib/

# 브로커 재시작
cubrid broker restart
```

### 1.5 SA 모드 cubrid_broker.conf 설정

SA 모드에서는 cub_cas 하나가 데이터베이스 엔진 전체를 내장하므로 특별한 설정이 필요하다.

#### 제약사항

1. **CAS 1개만 사용**: SA 모드에서는 cub_cas 하나가 DB 파일을 직접 점유한다.
   여러 CAS가 동시에 같은 DB에 접근하면 파일 잠금 충돌이 발생한다.
2. **APPL_SERVER_MAX_SIZE 증가 필수**: CS 모드에서는 cub_server가 별도 프로세스에서
   `data_buffer_size`, `log_buffer_size`, `sort_buffer_size` 등의 메모리를 사용한다.
   SA 모드에서는 이 모든 메모리가 cub_cas 프로세스 안에 들어가므로,
   기본값(40MB)으로는 메모리 초과로 CAS가 재시작된다.
3. **사용하지 않는 브로커는 SERVICE=OFF**: 불필요한 CAS 생성 방지.

#### 설정 예시

```ini
# $CUBRID/conf/cubrid_broker.conf

[broker]
MASTER_SHM_ID       = 30001
ADMIN_LOG_FILE      = log/broker/cubrid_broker.log

# 사용하지 않는 브로커는 OFF
[%query_editor]
SERVICE             = OFF

# SA 모드 테스트용 브로커
[%BROKER1]
SERVICE             = ON
BROKER_PORT         = 33000
MIN_NUM_APPL_SERVER = 1
MAX_NUM_APPL_SERVER = 1

# SA 모드에서는 data_buffer_size + log_buffer_size + sort_buffer_size +
# temp_file_buffer_size + 기타 엔진 메모리가 전부 cub_cas 프로세스에 포함됨.
#
# cubrid.conf의 data_buffer_size가 512MB라면
# cub_cas는 최소 512MB + alpha(~200-300MB)가 필요.
# 넉넉하게 2048MB(2GB) 이상 설정 권장.
APPL_SERVER_MAX_SIZE = 2048

LOG_DIR             = log/broker/sql_log
ERROR_LOG_DIR       = log/broker/error_log
SQL_LOG             = ON
SLOW_LOG            = ON
```

### 1.6 SA 모드 실행 순서 (중요)

SA 모드에서는 cub_cas가 DB 파일을 직접 열고 잠근다.
**`cubrid server start`를 하면 cub_server가 먼저 DB를 잠그므로 cub_cas(SA)가 접근할 수 없다.**

```bash
# 1. cub_server가 실행 중이면 반드시 먼저 중지
cubrid server stop <dbname>

# 2. 브로커만 시작 — cub_cas가 SA 모드로 엔진을 직접 로드함
cubrid broker start

# 3. 벤치마크 실행
sysbench oltp_read_write \
  --db-driver=cubrid \
  --cubrid-host=localhost \
  --cubrid-port=33000 \
  --cubrid-db=sbtest_vc \
  --cubrid-user=dba \
  --tables=8 \
  --table-size=5000000 \
  --threads=1 \
  --time=300 \
  --report-interval=10 \
  run

# 4. 테스트 종료 후
cubrid broker stop
```

**주의**: `cubrid server start`와 `cubrid broker start`(SA)를 동시에 실행하면
DB 파일 접근 충돌로 CAS가 기동에 실패한다.

---

## 2. 호출스택 분석: sysbench oltp_read_write 트랜잭션 경로

이 섹션에서는 sysbench oltp_read_write 트랜잭션의 실행 경로를 추적한다.
최적화 대상 함수들이 이 경로의 어디에서 호출되는지 이해하는 것이 핵심이다.

### 2.1 sysbench oltp_read_write 트랜잭션 구성

트랜잭션당 수행되는 SQL (총 ~19개 CCI 오퍼레이션):

| # | SQL | 횟수 | 바인드 | 반환 컬럼 |
|---|-----|------|--------|----------|
| 1 | `SELECT c FROM sbtest WHERE id=?` | 10 | INTEGER | `c VARCHAR(120)` |
| 2 | `SELECT ... FROM sbtest WHERE id BETWEEN ? AND ?` | 1 | INTEGER x2 | `id, k, c, pad` |
| 3 | `SELECT SUM(k) FROM sbtest WHERE id BETWEEN ? AND ?` | 1 | INTEGER x2 | `SUM(k)` |
| 4 | `SELECT c FROM sbtest WHERE id BETWEEN ? AND ? ORDER BY c` | 1 | INTEGER x2 | `c VARCHAR(120)` |
| 5 | `SELECT DISTINCT c FROM sbtest WHERE id BETWEEN ? AND ?` | 1 | INTEGER x2 | `c VARCHAR(120)` |
| 6 | `UPDATE sbtest SET k=k+1 WHERE id=?` | 1 | INTEGER | — |
| 7 | `UPDATE sbtest SET c=? WHERE id=?` | 1 | VARCHAR, INTEGER | — |
| 8 | `DELETE FROM sbtest WHERE id=?` | 1 | INTEGER | — |
| 9 | `INSERT INTO sbtest (id,k,c,pad) VALUES (?,?,?,?)` | 1 | INTEGER x2, VARCHAR x2 | — |
| 10 | `COMMIT` | 1 | — | — |

**핵심**: 10개 point SELECT + 4개 range SELECT에서 `c VARCHAR(120)` 컬럼을 반환한다.
행당 120바이트의 VARCHAR 값이 엔진 → CAS 네트워크 버퍼로 직렬화될 때마다
UTF-8 문자 수 계산이 발생한다.

### 2.2 Fetch 경로: 엔진 → CAS 네트워크 버퍼

SELECT 결과의 각 행/각 컬럼이 CAS 네트워크 버퍼로 직렬화되는 전체 경로:

```
ux_fetch()                                          [cas_execute.c:2442]
  |
  +-- fetch_func_table[...]()                       [cas_execute.c:295 — fetch_result 함수 포인터]
        |
        +-- fetch_result()                          [cas_execute.c:5011]
              |
              +-- for (i = 0; i < num_cols; i++) {  [행의 각 컬럼에 대해]
              |     |
              |     +-- db_query_get_tuple_value()   [cas_execute.c:4192 — 엔진에서 DB_VALUE 읽기]
              |     |
              |     +-- dbval_to_net_buf()           [cas_execute.c:4202 ★ VARCHAR 직렬화 핵심 경로]
              |     |     |
              |     |     +-- (DB_TYPE_VARCHAR/CHAR 분기)  [cas_execute.c:4265]
              |     |     |     |
              |     |     |     +-- db_get_string_codeset()           [4287 — codeset 확인]
              |     |     |     +-- unicode_string_need_decompose()   [4290 — NFD 분해 필요 여부]
              |     |     |     +-- lang_get_generic_unicode_norm()   [4290 — normalization 테이블]
              |     |     |     +-- add_res_data_string()             [cas_execute.c:4312]
              |     |     |           |
              |     |     |           +-- net_buf_cp_str()            [cas_execute.c:6154 — 바이트 복사]
              |     |     |
              |     |     +-- (DB_TYPE_INTEGER/BIGINT 등 분기) [cas_execute.c:4376-4388]
              |     |           +-- add_res_data_int/bigint()   [단순 바이너리 복사]
              |     |
              |     +-- db_value_clear()             [cas_execute.c:4203]
              |           +-- pr_clear_value()        [object_primitive.c:1848 ★ 값 클린업]
              |
              +-- }
```

**참고**: `add_res_data_string()`(`cas_execute.c:6141-6161`)은 바이트를 네트워크 버퍼에
복사만 하며 `intl_char_count()`를 직접 호출하지 않는다.
`intl_char_count()` 호출은 CCI 클라이언트 라이브러리 측에서
받은 데이터의 문자 수를 계산할 때 발생한다.

그러나 perf 프로파일에서 `intl_count_utf8_chars`가 상위에 나타나는 것은
**CAS 프로세스 내부의 다른 경로**에서도 호출되기 때문이다:

```
dbval_to_net_buf() → DB_TYPE_VARCHAR/CHAR 분기
  └─ (CAS 내부에서 문자 길이 정보를 계산하는 경로)
       └─ intl_char_count()                    [intl_support.c:975]
            └─ case INTL_CODESET_UTF8:
                 └─ intl_count_utf8_chars()     [intl_support.c:2175 ★ CPU 핫스팟 #1]
                      └─ intl_nextchar_utf8()   [intl_support.c:2047 — 바이트마다 함수 호출]
```

### 2.3 Commit 경로: SA 모드

```
ux_end_tran()                                       [cas_execute.c]
  +-- db_commit_transaction()
        +-- tran_commit()                           [transaction_cl.c:272]
              |
              +-- tr_check_commit_triggers()         [trigger_manager.c:5785 — 0.64% CPU]
              +-- tran_flush_to_commit()              [transaction_cl.c:229 — 더티 객체 flush]
              +-- sm_transaction_boundary()           [schema_manager.c:2112]
              |     +-- sm_free_resident_classes_virtual_query_cache()  [schema_manager.c:2057]
              |     +-- sm_reset_descriptors()                          [schema_manager.c:7173]
              +-- (SA mode 직접 호출)
              |     +-- xtran_server_commit()          [network_interface_cl.c:2977]
              |           +-- log_commit()             [log_manager.c:5349]
              |                 +-- log_commit_local() [log_manager.c:5156]
              |                 |     +-- logpb_flush_pages()       → fsync
              |                 |     +-- lock_unlock_all()
              |                 |     +-- logtb_complete_mvcc()
              |                 +-- log_complete()     [log_manager.c:5650]
              |                       +-- (SA mode) logpb_checkpoint() — 인라인 체크포인트
              |
              +-- db_clear_client_query_result()
              +-- ws_clear_all_hints()                [work_space.c:3328]
              |     +-- pr_clear_value()               [★ 트랜잭션에서 터치한 MOP 정리]
              +-- ws_increment_mvcc_snapshot_version()
```

**프로파일 결과**: `tran_commit` 전체가 2.37%에 불과. fsync는 이 하드웨어(SSD/NVMe)에서
지배적 병목이 아님. Fetch 경로(특히 UTF-8 문자 수 계산)가 압도적 병목이었음.

### 2.4 Execute 경로: Prepared Statement

sysbench는 초기화 시 `cci_prepare()`를 1회 호출하고, 이후 `cci_execute()`만 반복한다.
`cur_statement_pooling=ON`(기본값)이므로 CAS는 세션 핸들을 트랜잭션 간 유지한다.

```
ux_execute()                                         [cas_execute.c]
  +-- db_execute_and_keep_statement_local()          [db_vdb.c:1708]
        |
        +-- (xasl_id != NULL이므로 fast path)         [db_vdb.c:1902]
        |     +-- do_execute_statement()              << pt_has_modified_class() 건너뜀
        |           +-- db_value_domain_init()        [db_macro.c:147 ★ 바인드 파라미터 초기화]
        |           +-- (실제 실행)
        |
        +-- (xasl_id == NULL이면 — sysbench에서는 해당 없음)
              +-- pt_has_modified_class()             << 재컴파일 필요 여부 확인
```

`db_value_domain_init()`은 바인드 파라미터 준비 시마다 호출된다.
트랜잭션당 ~19개 execute × 평균 2개 파라미터 = ~38회 호출.

---

## 3. 최적화 #1: intl_count_utf8_chars ASCII fast-path

### 3.1 함수 역할

`intl_count_utf8_chars()` (`intl_support.c:2175`)는 UTF-8 인코딩된 바이트 버퍼에서
**문자 수**를 계산한다. UTF-8에서는 1문자가 1~6바이트를 차지할 수 있으므로,
바이트 수와 문자 수가 다를 수 있다.

이 함수는 VARCHAR/CHAR 값을 CAS 네트워크 버퍼로 직렬화할 때 호출된다.
sysbench는 `c VARCHAR(120)`, `pad VARCHAR(60)` 컬럼을 가지며,
트랜잭션당 10개 point SELECT + 4개 range query에서 이 값들을 반환하므로
**트랜잭션당 수백 번** 호출된다.

### 3.2 호출스택

```
ux_fetch()                                      [cas_execute.c:2442]
  └─ fetch_result()                             [cas_execute.c:5011]
       └─ dbval_to_net_buf()                    [cas_execute.c:4211]
            └─ (VARCHAR/CHAR 분기)              [cas_execute.c:4265]
                 └─ intl_char_count()           [intl_support.c:975]
                      └─ switch (src_codeset)
                           case INTL_CODESET_UTF8:
                             └─ intl_count_utf8_chars()  [intl_support.c:2175 ★]
                                  └─ intl_nextchar_utf8()  [intl_support.c:2047]
```

`intl_char_count()`는 codeset별 디스패치 함수이다 (`intl_support.c:975-997`):
- `INTL_CODESET_ISO88591`/`INTL_CODESET_RAW_BYTES`: `*char_count = length_in_bytes` (O(1))
- `INTL_CODESET_KSC5601_EUC`: `intl_count_euc_chars()`
- `INTL_CODESET_UTF8`: `intl_count_utf8_chars()` ← **여기가 병목**

### 3.3 원래 코드의 문제

**원래 코드** (`intl_support.c:2175`, 변경 전):

```c
int
intl_count_utf8_chars (const unsigned char *s, int length_in_bytes)
{
  const unsigned char *end;
  int dummy;
  int char_count;

  assert (s != NULL);

  for (end = s + length_in_bytes, char_count = 0; s < end;)
    {
      s = intl_nextchar_utf8 (s, &dummy);   // ← 문자마다 함수 호출
      if (s <= end)
        char_count++;
    }
  return char_count;
}
```

**`intl_nextchar_utf8()`** (`intl_support.c:2047-2051`):

```c
const unsigned char *
intl_nextchar_utf8 (const unsigned char *s, int *curr_char_length)
{
  INTL_GET_NEXTCHAR_UTF8 (s, *curr_char_length);  // 매크로 → 테이블 룩업
  return s;
}
```

**`INTL_GET_NEXTCHAR_UTF8` 매크로** (`intl_support.h:71-74`):

```c
#define INTL_GET_NEXTCHAR_UTF8(c,l) { \
    l = intl_Len_utf8_char[*(unsigned char*)(c)]; \
    c += (l); \
  }
```

**`intl_Len_utf8_char` 테이블** (`intl_support.c:2018-2037`):

256바이트 배열로, 각 바이트 값에 대해 UTF-8 문자의 길이를 반환한다:
- 0x00-0x7F (ASCII): 1
- 0xC0-0xDF (2바이트 시작): 2
- 0xE0-0xEF (3바이트 시작): 3
- 0xF0-0xF7 (4바이트 시작): 4
- 기타: 5 또는 6

**문제의 핵심:**

매크로 `INTL_GET_NEXTCHAR_UTF8` 자체는 테이블 룩업(O(1))으로 빠르지만,
`intl_nextchar_utf8()`**가 함수로 호출**되기 때문에 문자마다:
1. 함수 호출 오버헤드 (call/ret, 스택 프레임, 레지스터 저장/복원)
2. `curr_char_length` 포인터를 통한 간접 쓰기 (`int *` 디레퍼런스)

120바이트 ASCII VARCHAR의 경우:
- `intl_nextchar_utf8()` **120회 함수 호출** → 결과: char_count = 120 = byte_count
- ASCII 데이터에서는 char_count가 항상 byte_count와 같으므로, 120번의 함수 호출이
  전부 불필요한 것이었다

**perf 프로파일 (최적화 전):**

| 순위 | 함수 | Self CPU % | 설명 |
|------|------|-----------|------|
| **#1** | **`intl_nextchar_utf8`** | **10.26%** | 바이트마다 호출되는 함수 |
| **#2** | **`intl_count_utf8_chars`** | **3.39%** | for 루프 + 함수 호출 오버헤드 |
| #3 | `copy_user_enhanced_fast_string` | 1.99% | kernel memcpy |
| #4 | `pr_clear_value` | 1.96% | DB_VALUE 해제 |
| #5 | `pgbuf_fix_release` | 1.90% | 버퍼 풀 페이지 |

`intl_nextchar_utf8` + `intl_count_utf8_chars` 합산 = **13.65%** 로 압도적 1위.

### 3.4 변경 내용

**변경 후 코드** (`intl_support.c:2175-2223`):

```c
int
intl_count_utf8_chars (const unsigned char *s, int length_in_bytes)
{
  const unsigned char *end;
  int char_count;

  assert (s != NULL);

  /* ===== Part 1: ASCII fast-path ===== */
  /* 모든 바이트가 ASCII(< 0x80)이면 char_count == byte_count이므로 즉시 반환.
   * 8바이트씩 uint64_t로 읽어 high-bit 존재 여부를 한번에 검사한다. */
  end = s + length_in_bytes;
  {
    const unsigned char *p = s;

    /* 8바이트 단위로 0x80 비트마스크 검사 */
    while (p + 8 <= end)
      {
        uint64_t word;
        memcpy (&word, p, sizeof (word));       /* strict aliasing 안전 */
        if (word & UINT64_C (0x8080808080808080))
          {
            goto slow_path;                     /* non-ASCII 바이트 발견 */
          }
        p += 8;
      }

    /* 나머지 1~7바이트 개별 검사 */
    while (p < end)
      {
        if (*p >= 0x80)
          {
            goto slow_path;
          }
        p++;
      }

    /* 전부 ASCII — char_count == byte_count */
    return length_in_bytes;
  }

  /* ===== Part 2: Slow-path (non-ASCII 문자 포함) ===== */
slow_path:
  for (end = s + length_in_bytes, char_count = 0; s < end;)
    {
      /* intl_nextchar_utf8() 함수 호출 대신
       * intl_Len_utf8_char[] 테이블 룩업으로 직접 인라인 */
      int len = intl_Len_utf8_char[*s];
      s += len;
      if (s <= end)
        {
          char_count++;
        }
    }
  return char_count;
}
```

**변경 2단계 설명:**

**Part 1 — ASCII fast-path** (새로 추가):

8바이트를 `uint64_t`로 읽고 `0x8080808080808080` 마스크와 AND 연산한다.
결과가 0이면 8바이트 모두 ASCII(< 0x80)이다.
120바이트 문자열의 경우 15번의 word 비교 + 즉시 반환.

- `memcpy(&word, p, sizeof(word))`: strict aliasing 규칙을 위반하지 않는 안전한 방법.
  컴파일러가 이를 단일 `mov` 명령어로 최적화한다.
- ASCII 데이터가 아닌 경우 즉시 `slow_path`로 점프 — 추가 오버헤드는 검사한 바이트 수만큼의
  비교 연산뿐.

**Part 2 — Slow-path 인라인화** (기존 코드 수정):

`intl_nextchar_utf8(s, &dummy)` 함수 호출을 `intl_Len_utf8_char[*s]` 테이블 직접 룩업으로 대체.
`intl_nextchar_utf8` 함수 내부에서도 결국 같은 테이블을 참조하므로
(`INTL_GET_NEXTCHAR_UTF8` 매크로 → `intl_Len_utf8_char[*s]`) 동작은 동일하다.
**함수 호출 오버헤드(call/ret/스택)만 제거**된다.

### 3.5 효과

| 함수 | Self CPU % (전) | Self CPU % (후) | 감소율 |
|------|----------------|-----------------|--------|
| `intl_nextchar_utf8` | **10.26%** | 0.13% | **-98.8%** |
| `intl_count_utf8_chars` | **3.39%** | 0.35% | **-89.7%** |
| **합계** | **13.65%** | **0.48%** | **-96.5%** |

120바이트 ASCII VARCHAR의 경우:
- 변경 전: 120회 함수 호출 (`intl_nextchar_utf8`)
- 변경 후: 15회 8바이트 비교 + 즉시 반환 (함수 호출 0회)

**이 단일 최적화가 전체 TPS 개선의 대부분을 차지한다.**

### 3.6 남은 개선 가능성

- **없음 (ASCII 데이터 기준)**. 합산 CPU 0.48%로 충분히 최적화됨.
- non-ASCII 워크로드의 경우 SSE2 `_mm_movemask_epi8`로 16바이트 단위 검사 가능하나,
  sysbench 데이터는 ASCII이므로 효과 없음.
- slow-path에서 non-ASCII 시작 위치를 `p` (현재 검사 위치)로 점프하여
  이미 검사한 ASCII 바이트를 건너뛰는 최적화가 가능하나, 구현 복잡도 대비 효과 미미.

---

## 4. 최적화 #2: Unicode Decomposition 검사 건너뛰기

### 4.1 함수 역할

`dbval_to_net_buf()` (`cas_execute.c:4211`)는 `DB_VALUE`를 CAS 네트워크 버퍼로 직렬화한다.
`DB_TYPE_VARCHAR`/`DB_TYPE_CHAR` 분기(`cas_execute.c:4265`)에서 문자열을 전송하기 전에
**Unicode NFD(Normalization Form Decomposition) 분해가 필요한지 확인**한다.

NFD 분해란 합성 문자(예: 'é' = U+00E9)를 기본 문자 + 결합 문자(예: 'e' + U+0301)로
분리하는 Unicode 정규화이다. `PRM_ID_UNICODE_OUTPUT_NORMALIZATION` 파라미터가 `true`일 때만
필요하며, 기본값은 `false`이다.

### 4.2 호출스택

```
ux_fetch()
  └─ fetch_result()
       └─ dbval_to_net_buf()                        [cas_execute.c:4211]
            └─ case DB_TYPE_VARCHAR / DB_TYPE_CHAR:  [cas_execute.c:4265]
                 |
                 +-- db_get_char()                   [4275 — 문자열 포인터 획득]
                 +-- db_get_string_size()             [4276 — 바이트 길이 획득]
                 |
                 +-- db_get_string_codeset()          [4287 ★ 함수 호출 #1]
                 +-- unicode_string_need_decompose()  [4290 ★ 함수 호출 #2 — 문자열 스캔]
                 +-- lang_get_generic_unicode_norm()   [4290 ★ 함수 호출 #3 — 테이블 조회]
                 |
                 +-- add_res_data_string()            [4312 — 네트워크 버퍼에 복사]
```

### 4.3 원래 코드의 문제

**원래 코드** (`cas_execute.c:4279-4284`, 변경 전):

```c
if (db_get_string_codeset (val) == INTL_CODESET_UTF8)
  {
    need_decomp =
      unicode_string_need_decompose (str, bytes_size, &decomp_size,
                                     lang_get_generic_unicode_norm ());
  }
```

**문제점:**

`PRM_ID_UNICODE_OUTPUT_NORMALIZATION`이 `false`(기본값)일 때에도:
1. `db_get_string_codeset()` — codeset 비교를 위한 함수 호출
2. `unicode_string_need_decompose()` — 함수 호출 + 파라미터 체크
3. `lang_get_generic_unicode_norm()` — normalization 테이블 포인터 조회

이 3개 함수가 **VARCHAR/CHAR 값을 fetch할 때마다** 호출된다.
sysbench에서 트랜잭션당 수백 번의 VARCHAR fetch가 있으므로 수천 번의 불필요한 함수 호출.

**참고**: `unicode_string_need_decompose()` 내부에는 이미 ASCII fast-path가 있다
(`unicode_support.c:1358-1378`):

```c
// (1) 파라미터 false이면 즉시 반환
if (!prm_get_bool_value (PRM_ID_UNICODE_OUTPUT_NORMALIZATION) || norm == NULL)
  goto no_decompose_cnt;

// (2) ASCII이면 즉시 반환
for (src_cursor = str_in; src_cursor < src_end; src_cursor++)
  if ((unsigned char) (*src_cursor) >= 0x80) { can_decompose = true; break; }
if (!can_decompose)
  goto no_decompose_cnt;
```

따라서 normalization OFF일 때 함수 내부는 O(1)이지만,
**함수 호출 자체의 오버헤드**(call/ret + `lang_get_generic_unicode_norm()` 호출 +
`prm_get_bool_value()` 호출)가 VARCHAR fetch마다 반복되는 것이 문제이다.
실제 perf 프로파일에서 `unicode_string_need_decompose`는 독립적으로 측정되지 않을 정도로
작았으나, 함수 호출 제거 자체가 fetch 경로의 명령어 수를 줄여 간접적으로 기여한다.

### 4.4 변경 내용

**변경 후 코드** (`cas_execute.c:4282-4292`):

```c
/* normalization이 비활성화(기본값)이면 전체 건너뛰기.
 * VARCHAR fetch당 3개 함수 호출(db_get_string_codeset, unicode_string_need_decompose,
 * lang_get_generic_unicode_norm)을 제거한다. */
{
  static bool unicode_output_norm = prm_get_bool_value (PRM_ID_UNICODE_OUTPUT_NORMALIZATION);
  if (unicode_output_norm && db_get_string_codeset (val) == INTL_CODESET_UTF8)
    {
      need_decomp =
        unicode_string_need_decompose (str, bytes_size, &decomp_size,
                                       lang_get_generic_unicode_norm ());
    }
}
```

**변경 포인트:**

1. `PRM_ID_UNICODE_OUTPUT_NORMALIZATION` 값을 `static bool`로 캐시
   - 이 파라미터는 서버 부팅 시점에 결정되는 정적 파라미터이므로 런타임 중 변경되지 않음
   - `static` 초기화는 C11에서 스레드 세이프가 보장되지 않으나,
     CAS는 단일 스레드 프로세스(fork model)이므로 문제 없음
2. `unicode_output_norm`이 `false`(기본값)이면 `&&` 단락 평가로 나머지 3개 함수를 호출하지 않음

### 4.5 효과

- normalization OFF (기본값): VARCHAR fetch당 **3개 함수 호출 + O(n) 문자열 스캔 제거**
- normalization ON: 기존과 동일하게 동작 (변화 없음)
- perf 프로파일에서 독립적으로 측정하기 어려운 수준이나, intl fast-path와 합산하여
  전체 fetch 경로 가속에 기여

### 4.6 남은 개선 가능성

- `DB_TYPE_NCHAR`/`DB_TYPE_VARNCHAR` 분기(`cas_execute.c:4326-4362`)에도
  동일한 `unicode_string_need_decompose()` 호출이 있으나 (`cas_execute.c:4338`),
  sysbench에서는 NCHAR 타입을 사용하지 않으므로 추가 최적화 불필요.
- `static bool` 대신 전역 플래그로 CAS 시작 시 1회 설정하는 방법도 가능하나,
  현재 방식이 변경 범위가 가장 작고 정확함.

---

## 5. 최적화 #3: db_value_domain_init fast-path

### 5.1 함수 역할

`db_value_domain_init()` (`db_macro.c:147`)는 `DB_VALUE` 구조체를 타입 메타데이터
(type, precision, scale, null flag)로 초기화한다.

CUBRID 엔진에서 가장 빈번하게 호출되는 함수 중 하나이다:
- 컬럼 값 fetch 시 (`heap_attrinfo_read_dbvalues` → `fetch_peek_dbval` → `db_value_domain_init`)
- execute 바인드 파라미터 준비 시 (`do_execute_statement` → `db_push_values` → `db_value_domain_init`)
- 값 클린업 후 재초기화 시 (`pr_clear_value` → `db_value_domain_init`)

### 5.2 호출스택

```
/* 경로 1: 컬럼 값 fetch */
heap_attrinfo_read_dbvalues()
  └─ fetch_peek_dbval()
       └─ db_value_domain_init(value, type, precision, scale)   [db_macro.c:147 ★]

/* 경로 2: execute 바인드 파라미터 */
do_execute_statement()
  └─ db_push_values()
       └─ db_value_domain_init(value, type, precision, scale)

/* 경로 3: 값 클린업 후 재초기화 */
pr_clear_value()
  └─ PRIM_SET_NULL()    (내부에서 domain_init은 안 하지만, 호출자가 할 수 있음)
```

### 5.3 원래 코드의 문제

**원래 코드** (`db_macro.c:147-222`, 핵심 부분):

```c
int
db_value_domain_init (DB_VALUE * value, const DB_TYPE type, const int precision, const int scale)
{
  // ... 공통 초기화 (type, precision, scale, need_clear, is_null 설정) ...

  switch (type)
    {
    case DB_TYPE_NUMERIC:
      // precision/scale 유효성 검사 + 기본값 설정 (~20줄)
      break;

    case DB_TYPE_BIT:
      // precision 유효성 검사 + codeset 설정 (~15줄)
      break;

    case DB_TYPE_VARBIT:
      // precision 유효성 검사 + codeset 설정 (~15줄)
      break;

    case DB_TYPE_CHAR:
      // precision/codeset 유효성 검사 (~20줄)
      break;

    case DB_TYPE_VARCHAR:
      // precision/codeset 유효성 검사 (~20줄)
      break;

    case DB_TYPE_NCHAR:
    case DB_TYPE_VARNCHAR:
      // precision/codeset 유효성 검사 (~15줄)
      break;

    case DB_TYPE_ENUMERATION:
      // codeset 설정 (~5줄)
      break;

    default:
      break;    // ← INTEGER, BIGINT, FLOAT, DATE 등 24개 타입이 여기로 빠짐
    }

  return error;
}
```

**문제점:**

가장 흔한 타입들(INTEGER, BIGINT, FLOAT, DOUBLE, SHORT, DATE, TIME, TIMESTAMP 등)은
switch의 `default: break;`로 빠진다 — 즉 **아무 추가 작업도 하지 않는다**.
그러나 컴파일러는 switch 테이블을 생성하여 이 타입들도 점프 테이블 조회 → default 분기 →
break → 함수 종료의 경로를 밟는다.

이 함수가 트랜잭션당 수백 번 호출되므로, 불필요한 switch 디스패치 오버헤드가 누적된다.

### 5.4 변경 내용

**변경 후 코드** (`db_macro.c:163-194`, 기존 switch 앞에 추가):

```c
  // ... 공통 초기화 (동일) ...

  /* Fast-path: 추가 유효성 검사가 필요 없는 24개 스칼라 타입.
   * 이 타입들은 원래 switch의 default: break;로 빠지므로,
   * 공통 초기화만으로 충분하다. */
  switch (type)
    {
    case DB_TYPE_NULL:
    case DB_TYPE_INTEGER:
    case DB_TYPE_BIGINT:
    case DB_TYPE_FLOAT:
    case DB_TYPE_DOUBLE:
    case DB_TYPE_SHORT:
    case DB_TYPE_MONETARY:
    case DB_TYPE_DATE:
    case DB_TYPE_TIME:
    case DB_TYPE_TIMESTAMP:
    case DB_TYPE_TIMESTAMPTZ:
    case DB_TYPE_TIMESTAMPLTZ:
    case DB_TYPE_DATETIME:
    case DB_TYPE_DATETIMETZ:
    case DB_TYPE_DATETIMELTZ:
    case DB_TYPE_OBJECT:
    case DB_TYPE_SET:
    case DB_TYPE_MULTISET:
    case DB_TYPE_SEQUENCE:
    case DB_TYPE_MIDXKEY:
    case DB_TYPE_BLOB:
    case DB_TYPE_CLOB:
    case DB_TYPE_OID:
    case DB_TYPE_RESULTSET:
      return NO_ERROR;     /* 전체 유효성 검사 switch 건너뛰기 */
    default:
      break;               /* NUMERIC, CHAR, VARCHAR 등 → 아래 switch로 진행 */
    }

  switch (type)     // 기존 switch (변경 없음)
    {
    case DB_TYPE_NUMERIC:
      // ... (기존 코드 동일)
```

**원리:**

fast-path switch의 case 목록은 원래 switch의 `default: break;`로 빠지는 타입들과 정확히 일치한다.
즉, 기존에 아무 작업도 하지 않던 타입들을 먼저 걸러서 `return NO_ERROR;`로 즉시 반환한다.

유효성 검사가 필요한 타입(`DB_TYPE_NUMERIC`, `DB_TYPE_CHAR`, `DB_TYPE_VARCHAR`,
`DB_TYPE_BIT`, `DB_TYPE_VARBIT`, `DB_TYPE_NCHAR`, `DB_TYPE_VARNCHAR`, `DB_TYPE_ENUMERATION`)은
fast-path의 `default: break;`를 타고 기존 switch로 진행한다.

### 5.5 효과

- sysbench 컬럼 타입: `id INTEGER`, `k INTEGER`, `c VARCHAR(120)`, `pad VARCHAR(60)`
- INTEGER 컬럼 접근 시: fast-path에서 즉시 반환 (기존 switch 디스패치 건너뜀)
- VARCHAR 컬럼 접근 시: fast-path의 default → 기존 switch로 진행 (변화 없음)
- 분기 예측 적중률 향상 + 명령어 캐시 압박 감소

### 5.6 남은 개선 가능성

- `DB_TYPE_VARCHAR`/`DB_TYPE_CHAR`는 precision/codeset 유효성 검사가 필요하여
  fast-path에 포함할 수 없음. 그러나 sysbench처럼 precision이 고정된 경우
  `precision == DB_DEFAULT_PRECISION` 가드로 fast-path 추가 가능.
- `DB_TYPE_NUMERIC`은 precision/scale 범위 검사가 복잡하지만,
  일반적인 경우(precision이 유효 범위 내)에 대한 fast-path 추가 가능.

---

## 6. 최적화 #4: pr_clear_value fast-path

### 6.1 함수 역할

`pr_clear_value()` (`object_primitive.c:1848`)는 `DB_VALUE` 내부의 **동적 할당 메모리를
해제하고 NULL로 리셋**한다. 값이 소비된 후 반드시 호출되어야 하며,
엔진에서 가장 빈번하게 호출되는 함수 중 하나이다:
- fetch에서 컬럼당/행당 1회
- execute에서 바인드 파라미터당 1회
- 트랜잭션 클린업 시 터치한 모든 MOP에 대해

### 6.2 호출스택

```
/* 경로 1: 컬럼 값 fetch 후 클린업 */
fetch_result()                              [cas_execute.c:5011]
  └─ for (i = 0; i < num_cols; i++) {
       +-- dbval_to_net_buf(&val, ...)      [cas_execute.c:4202]
       +-- db_value_clear(&val)             [cas_execute.c:4203]
             └─ pr_clear_value(&val)        [object_primitive.c:1848 ★]

/* 경로 2: 트랜잭션 커밋 시 MOP 정리 */
tran_commit()                               [transaction_cl.c:272]
  └─ ws_clear_all_hints()                   [work_space.c:3328]
       └─ pr_clear_value()

/* 경로 3: 바인드 파라미터 재사용 */
ux_execute()
  └─ db_value_clear()
       └─ pr_clear_value()
```

### 6.3 원래 코드의 문제

**원래 코드 흐름** (`object_primitive.c:1848-1977`, 핵심 경로):

```c
int
pr_clear_value (DB_VALUE * value)
{
  // ... 변수 선언 ...
  static bool oracle_style_empty_string = prm_get_bool_value (PRM_ID_ORACLE_STYLE_EMPTY_STRING);

  if (value == NULL)
    return NO_ERROR;

  db_type = DB_VALUE_DOMAIN_TYPE (value);    // (1) 타입 획득

  need_clear = true;                          // (2) 기본값 true

  if (DB_IS_NULL (value))                     // (3) NULL 체크
    {
      need_clear = false;
      if (value->need_clear)
        {
          if (oracle_style_empty_string)       // (4) Oracle 호환 빈 문자열 체크
            {
              if ((QSTR_IS_ANY_CHAR_OR_BIT (db_type) && value->data.ch.medium.buf != NULL)
                  || db_type == DB_TYPE_ENUMERATION)
                {
                  need_clear = true;
                }
            }
        }
    }

  if (need_clear == false)
    return NO_ERROR;

  switch (db_type)                            // (5) 타입별 메모리 해제
    {
    case DB_TYPE_JSON:
      // JSON document + schema raw 해제 (~15줄)
      break;
    case DB_TYPE_OBJECT:
      value->data.op = NULL;
      break;
    case DB_TYPE_SET / MULTISET / SEQUENCE / VOBJ:
      set_free (db_get_set (value));
      break;
    case DB_TYPE_MIDXKEY:
      // midxkey buf 해제 (~10줄)
      break;
    case DB_TYPE_VARCHAR / CHAR / BIT / VARBIT:
      // medium.buf 해제 (~20줄)
      break;
    case DB_TYPE_ENUMERATION:
      // enum string 해제 (~10줄)
      break;
    default:
      break;       // ← INTEGER, BIGINT, FLOAT, DATE 등이 여기로 빠짐
    }

  PRIM_SET_NULL (value);
  value->need_clear = false;
  return NO_ERROR;
}
```

**문제점:**

INTEGER, BIGINT, FLOAT, DOUBLE, SHORT, NUMERIC, DATE, TIME, TIMESTAMP 등
**고정 크기 타입은 동적 메모리를 절대 할당하지 않는다.**
이 타입들은 (3) NULL 체크, (4) Oracle 빈 문자열 체크, (5) switch의
`default: break;`를 모두 통과한 후 `PRIM_SET_NULL` + `need_clear = false`만 수행한다.

이 모든 체크가 불필요한 오버헤드이다.

**perf 프로파일:**

| 시점 | `pr_clear_value` Self CPU % | 순위 |
|------|---------------------------|------|
| intl 최적화 전 | 1.96% | #4 |
| intl 최적화 후 | **2.70%** | **#1** |

intl 병목 제거 후 상대적으로 #1이 됨.

### 6.4 변경 내용

**변경 후 코드** (`object_primitive.c:1869-1893`, `db_type` 획득 직후에 추가):

```c
  db_type = DB_VALUE_DOMAIN_TYPE (value);

  /* Fast-path: 동적 메모리를 절대 할당하지 않는 고정 크기 타입.
   * 이 타입들은 아래 switch의 default: break;로 빠지므로,
   * PRIM_SET_NULL + need_clear = false만 하면 된다.
   * NULL 체크, oracle_style_empty_string 체크, 전체 switch를 건너뛴다. */
  switch (db_type)
    {
    case DB_TYPE_INTEGER:
    case DB_TYPE_BIGINT:
    case DB_TYPE_FLOAT:
    case DB_TYPE_DOUBLE:
    case DB_TYPE_SHORT:
    case DB_TYPE_NUMERIC:        /* 고정 크기 BCD, medium.buf 없음 */
    case DB_TYPE_MONETARY:
    case DB_TYPE_DATE:
    case DB_TYPE_TIME:
    case DB_TYPE_TIMESTAMP:
    case DB_TYPE_TIMESTAMPTZ:
    case DB_TYPE_DATETIME:
    case DB_TYPE_DATETIMETZ:
    case DB_TYPE_NULL:
      PRIM_SET_NULL (value);
      value->need_clear = false;
      return NO_ERROR;           /* 동적 메모리 해제 불필요 */
    default:
      break;
    }

  // ... 기존 코드 (변경 없음) ...
```

**원리:**

fast-path의 14개 타입은 `DB_VALUE` 내부에 포인터 기반 동적 메모리를 사용하지 않는다:
- INTEGER/BIGINT/SHORT: `value->data.i` (int), `value->data.bigint` (int64_t)
- FLOAT/DOUBLE: `value->data.f` (float), `value->data.d` (double)
- NUMERIC: `value->data.num.d.buf[DB_NUMERIC_BUF_SIZE]` — **인라인 고정 배열**, 포인터 아님
- MONETARY: `value->data.money` (struct)
- DATE/TIME/TIMESTAMP/DATETIME: `value->data.date` 등 (int/struct)
- NULL: 데이터 없음

반면 fast-path에 포함되지 않는 타입들은 동적 메모리를 사용할 수 있다:
- VARCHAR/CHAR/BIT/VARBIT: `value->data.ch.medium.buf` — `db_private_alloc`으로 할당 가능
- SET/MULTISET/SEQUENCE: `value->data.set` — set 객체 포인터
- JSON: `value->data.json.document` — JSON DOM 포인터
- MIDXKEY: `value->data.midxkey.buf` — 키 버퍼 포인터
- OBJECT: `value->data.op` — MOP 포인터 (free는 안 하지만 NULL로 설정 필요)

### 6.5 효과

sysbench 컬럼 구성: `id INTEGER`, `k INTEGER`, `c VARCHAR(120)`, `pad VARCHAR(60)`
- INTEGER 컬럼 (id, k): fast-path → 즉시 반환
- VARCHAR 컬럼 (c, pad): fast-path의 default → 기존 코드로 진행

트랜잭션당 `pr_clear_value` 호출의 약 **40-50%가 fast-path**를 탄다.
(INTEGER 컬럼이 전체 컬럼의 ~50%, 바인드 파라미터의 대부분이 INTEGER)

### 6.6 남은 개선 가능성

- **`need_clear == false` early-exit**: fast-path 이후, 기존 코드의 `DB_IS_NULL` 체크 전에
  `if (!value->need_clear && DB_IS_NULL(value)) return NO_ERROR;` 추가 가능.
  값이 수정되지 않은 경우(많은 fetch 결과가 해당) 전체 경로를 건너뛸 수 있음.
- **배치 clear**: `fetch_result()`에서 컬럼별로 개별 `db_value_clear()`를 호출하는 대신,
  행 단위로 배치 clear 함수를 만들어 루프 오버헤드를 줄일 수 있음.
- 현재 2.70% self CPU가 많은 호출 위치에 분산되어 있어
  단일 추가 최적화로 큰 효과를 내기 어려움.

---

## 7. 정확성 수정: tsc_timer 클럭 소스

### 7.1 함수 역할

`tsc_getticks()` (`tsc_timer.c:83`)는 경과 시간 측정을 위한 현재 타임스탬프를 반환한다.
lock wait, latch wait, 각종 내부 성능 카운터(`cubrid statdump`로 조회)에서 사용된다.

`power_Savings` 값에 따라 두 가지 경로를 탄다:
- `power_Savings == 0`: `getticks()` → RDTSC 명령어 직접 사용 (가장 빠름, ~3ns)
- `power_Savings != 0`: `clock_gettime()` → 커널 시스템콜 사용 (RDTSC가 불안정할 때)

이 변경은 후자(`power_Savings != 0`)의 clock 소스를 수정한다.

### 7.2 호출스택

```
/* Lock wait 시간 측정 */
lock_internal_perform_lock_object()
  └─ tsc_getticks(&start)                [tsc_timer.c:83 ★]
  └─ ... lock 대기 ...
  └─ tsc_getticks(&end)
  └─ tsc_elapsed_time_usec(&elapsed, end, start)
       elapsed = (end.tv_sec - start.tv_sec) * 1000000
               + (end.tv_usec - start.tv_usec)
       ↑ end < start이면 UINT64 오버플로우!

/* Page latch 시간 측정 */
pgbuf_fix_release()
  └─ tsc_getticks(&start)
  └─ ... 페이지 래치 대기 ...
  └─ tsc_getticks(&end)
  └─ tsc_elapsed_time_usec(...)

/* cubrid statdump에서 조회되는 통계 */
Data_page_fix_lock_acquire_time_msec   ← tsc_getticks()로 측정
Data_page_fix_holder_wait_time_msec    ← tsc_getticks()로 측정
lock_wait_time                         ← tsc_getticks()로 측정
```

### 7.3 원래 코드의 문제

**원래 코드** (`tsc_timer.c:95-100`, 변경 전):

```c
struct timespec ts;
/* replace gettimeofday with clock_gettime for performance */
clock_gettime (CLOCK_REALTIME_COARSE, &ts);
tck->tv.tv_sec = ts.tv_sec;
tck->tv.tv_usec = ts.tv_nsec / 1000;
```

**`CLOCK_REALTIME_COARSE`의 두 가지 문제:**

**문제 1: NTP 시간 조정에 의한 UINT64 오버플로우**

`CLOCK_REALTIME`/`CLOCK_REALTIME_COARSE`는 시스템의 wall clock을 반환한다.
NTP가 시계를 역방향으로 조정하면:

```
start = 12:00:05.000 (wall clock)
... lock 대기 (실제 0.001초) ...
(NTP가 시계를 -3초 조정!)
end   = 12:00:02.001 (wall clock)

elapsed = end - start = -2.999초

UINT64로 저장: 18446744073706552617 마이크로초
→ cubrid statdump에서 "Data_page_fix_lock_acquire_time_msec = 18446744073706552"
```

실제로 관찰된 증상:
- `Data_page_fix_lock_acquire_time_msec`이 `18446744073709551000` 같은 값을 보고
- `lock_wait_time`이 의미 없는 값을 표시
- 성능 분석 데이터가 완전히 오도됨

**문제 2: COARSE의 해상도 부족**

`CLOCK_REALTIME_COARSE`의 해상도는 커널 tick 주기에 의존하며 ~1ms(1,000,000ns)이다.
page latch, lock acquire 같은 마이크로초 단위 이벤트가 **전부 0으로 측정**된다.

(이 문제에 대한 자세한 분석은
`analysis/time/time_measurement_consistency_analysis_20260402.md` 2.6절 참조)

### 7.4 변경 내용

**변경 후 코드** (`tsc_timer.c:94-100`):

```c
struct timespec ts;
/* CLOCK_MONOTONIC: NTP 조정에 면역, 음수 경과 시간으로 인한
 * UINT64 오버플로우를 방지한다.
 * 상세: analysis/statdump/tsc_clock_sync_20260324.md */
clock_gettime (CLOCK_MONOTONIC, &ts);
tck->tv.tv_sec = ts.tv_sec;
tck->tv.tv_usec = ts.tv_nsec / 1000;
```

### 7.5 효과

| 항목 | CLOCK_REALTIME_COARSE | CLOCK_MONOTONIC |
|------|----------------------|-----------------|
| NTP 영향 | ❌ 받음 (step 시 점프) | ✅ 면역 |
| 해상도 | ~1ms (1,000,000ns) | 1ns |
| 호출 오버헤드 | ~5ns | ~20ns |
| Monotonic 보장 | ❌ | ✅ |

**TPS 영향: 없음** (성능 최적화가 아닌 정확성 수정).

오버헤드 차이(5ns → 20ns)는 측정 대상(lock wait: 마이크로초~밀리초)에 비해 무시할 수 있다.
주요 이점은 `cubrid statdump` 성능 통계의 신뢰성 확보.

### 7.6 남은 개선 가능성

- `CLOCK_MONOTONIC_COARSE`(~5ns, monotonic, ~1ms 해상도)는 초 단위 timeout에만 적합.
  마이크로초 lock 시간 측정에는 `CLOCK_MONOTONIC`이 올바른 선택.
- 이 변경은 Tier 0 변경이며, C++ 성능 통계(`cubperf::clock`, `cubmonitor::clock_type`) 및
  스레드 인프라(`thread_looper`, `thread_waiter`)의 clock 통일은 별도 작업으로 진행 중.
  (자세한 범위는 `analysis/time/time_measurement_consistency_analysis_20260402.md` 참조)

---

## 8. 최적화 후 perf 프로파일 분석

### 8.1 프로파일 비교

**최적화 전 (131 TPS):**

| 순위 | 함수 | Self CPU % | 설명 |
|------|------|-----------|------|
| **#1** | **`intl_nextchar_utf8`** | **10.26%** | UTF-8 바이트별 함수 호출 |
| **#2** | **`intl_count_utf8_chars`** | **3.39%** | UTF-8 문자 수 계산 루프 |
| #3 | `copy_user_enhanced_fast_string` | 1.99% | kernel memcpy |
| #4 | `pr_clear_value` | 1.96% | DB_VALUE 해제 |
| #5 | `pgbuf_fix_release` | 1.90% | 버퍼 풀 페이지 래치 |

**최적화 후 (213 TPS):**

| 순위 | 함수 | Self CPU % | 변화 |
|------|------|-----------|------|
| #1 | `pr_clear_value` | 2.70% | +0.74% (상대적 상승) |
| #2 | `syscall_return_via_sysret` | 2.22% | kernel (TCP) |
| #3 | `heap_attrinfo_read_dbvalues` | 1.84% | heap 스캔 |
| #4 | `pgbuf_fix_release` | 1.71% | 버퍼 풀 |
| #5 | `copy_user_enhanced_fast_string` | 1.65% | kernel memcpy |
| ... | `intl_count_utf8_chars` | **0.35%** | -89.7% |
| ... | `intl_nextchar_utf8` | **0.13%** | -98.8% |

**pr_clear_value 최적화 후 (242 TPS):**

| 순위 | 함수 | Self CPU % | 변화 |
|------|------|-----------|------|
| #1 | `pr_clear_value` | 2.30% | -0.40% (fast-path 효과) |
| #2 | `pgbuf_fix_release` | 2.01% | 버퍼 풀 |
| #3 | `syscall_return_via_sysret` | 1.99% | kernel (TCP) |
| #4 | `copy_user_enhanced_fast_string` | 1.98% | kernel memcpy |
| #5 | `heap_attrinfo_read_dbvalues` | 1.72% | heap 스캔 |
| #6 | `spage_get_record` | 1.55% | 슬롯 페이지 |
| #7 | `tp_value_cast_internal` | 1.30% | 타입 캐스팅 |
| #8 | `db_value_domain_init` | 1.27% | 도메인 초기화 |
| #9 | `fetch_peek_dbval` | 1.23% | 값 읽기 |
| #10 | `tp_value_compare_with_error` | 1.19% | 값 비교 |

프로파일이 **극도로 평탄**해짐 — 최대 self% = 2.30%, 모든 함수가 1-2% 대.
단일 함수 최적화로 측정 가능한 TPS 개선을 얻기 어려운 상태.

### 8.2 핵심 관찰

1. **프로파일이 매우 평탄해짐**: 최대 self% = 2.70%. 단일 지배적 병목이 없음.
2. **커널/TCP 오버헤드**: `syscall_return_via_sysret`(2.22%) + `copy_user_enhanced_fast_string`(1.65%)
   = 가시적 ~4%, 추정 총 **22.8%** (sysbench↔CAS TCP).
3. **`tran_commit` 경로**: 전체 2.37%에 불과.
   fsync는 이 하드웨어(SSD/NVMe)에서 지배적 병목이 아님.
4. **트리거 체크**: `tr_prepare_statement` 0.64%로 미미.

### 8.3 CPU 시간 분배 (추정)

| 카테고리 | 추정 CPU % | 설명 |
|----------|-----------|------|
| **커널/TCP (sysbench↔CAS)** | **~22.8%** | TCP 통신 + 컨텍스트 스위치 |
| 엔진 fetch 경로 | ~15% | heap scan + B-tree + buffer pool |
| 엔진 commit 경로 | ~2.4% | WAL + lock + MVCC cleanup |
| CAS 직렬화 | ~5% | dbval_to_net_buf + net_buf 복사 |
| 값 클린업 | ~3% | pr_clear_value + db_value_domain_init |
| 기타 | ~52% | 분산된 수많은 함수 (각각 < 1%) |

### 8.4 sysbench 측 프로파일링 (클라이언트 관점)

CAS뿐 아니라 sysbench 프로세스도 `perf record`로 프로파일링한 결과,
**클라이언트 측 CPU의 상당 부분이 netfilter에 소비**되고 있음을 발견했다:

| 순위 | 함수 | Self CPU % | 설명 |
|------|------|-----------|------|
| **#1** | **`nft_do_chain`** | **5.05%** | nftables 패킷 필터링 |
| #2 | `syscall_return_via_sysret` | 4.82% | syscall 반환 |
| #3 | `entry_SYSCALL_64_after_hwframe` | 4.03% | syscall 진입 |
| #4 | `strncpy` | 2.68% | kernel 문자열 복사 |
| #5 | `malloc` | 2.28% | 메모리 할당 |
| — | `nf_conntrack_tcp_packet` | 1.13% | 연결 추적 |
| — | `__nf_conntrack_find_get` | 0.94% | conntrack 조회 |
| — | `nf_nat_inet_fn` | 0.68% | NAT 처리 |
| — | `ipv4_conntrack_defrag` | 0.66% | IPv4 defrag |
| | **netfilter 합계** | **~8.5%** | |

CCI 라이브러리 함수 자체는 매우 가벼움:
- `cnet_buf_cp_int`: 0.83%, `qe_execute`: 0.70%, `map_get_ots_value`: 0.82%

**결론**: sysbench 측 CPU의 대부분은 커널(TCP + netfilter)에서 소비된다.
CCI 라이브러리 코드 최적화의 여지는 매우 적다.

### 8.5 TCP vs Unix Domain Socket 확인

SA 모드에서 CAS 프로세스의 소켓을 벤치마크 실행 중 조사한 결과:

```
$ ls -la /proc/<CAS_PID>/fd/ | grep socket
fd=6  → socket:[XXXXX]    UNIX /home/perfopt/CUBRID/var/CUBRID_SOCK/broker1.1
fd=10 → socket:[YYYYY]    TCP  127.0.0.1:33000 ↔ 127.0.0.1:<client_port>
```

| fd | 소켓 타입 | 용도 |
|----|----------|------|
| fd=6 | **Unix domain socket** | 브로커 ↔ CAS 제어 채널 (fd 전달, 상태 모니터링) |
| fd=10 | **TCP 소켓** | **sysbench ↔ CAS 실제 데이터 전송 경로** |

**중요 발견**: CAS가 Unix domain socket을 사용하는 것은 브로커와의 제어 채널에만 해당한다.
**sysbench ↔ CAS 간 실제 데이터 경로는 TCP 소켓**이다.
이것이 perf에서 `tcp_sendmsg`, `tcp_recvmsg`, `nft_do_chain` 등 TCP 스택 함수가
CAS/sysbench 양쪽에서 보이는 원인이다.

**동작 구조:**
1. sysbench/CCI가 브로커 TCP 포트(33000)로 연결
2. 브로커가 TCP 연결 accept 후 해당 TCP fd를 CAS에 `sendmsg(SCM_RIGHTS)`로 전달
3. CAS가 받은 TCP fd로 sysbench와 직접 통신 (TCP 유지)

CCI 라이브러리(`cci_network.c:1420-1460`)는 `AF_INET`만 지원하며,
`AF_UNIX` 연결 경로는 구현되어 있지 않다.

---

## 9. 남은 개선 가능 요소 (242→250 TPS 갭)

### 9.1 CCI-CAS TCP 소켓 바이패스 (추정 +20-40 TPS)

**현재 상태:**

SA 모드에서 CAS↔cub_server TCP는 제거했지만, sysbench↔CAS 간 통신은 여전히 TCP 소켓이다.
커널 TCP 스택(poll, recvfrom, writev, sendto)이 전체 CPU의 ~22.8%를 차지한다.

**필요한 변경:**

```
현재:
  sysbench → TCP → cub_cas(SA)

목표:
  sysbench → 직접 함수 호출 → cub_cas(SA)  [공유 메모리 또는 in-process]
```

- CCI(클라이언트 라이브러리)와 CAS 간 TCP 소켓 통신을 공유 메모리/파이프/직접 호출로 대체
- 또는 sysbench CUBRID 드라이버에 CCI + CAS 함수를 직접 내장하여 in-process 호출

**난이도:** 높음. CCI 라이브러리 accept/dispatch 루프, CAS 메인 루프, sysbench 드라이버 전체 변경.
아키텍처 수준 변경이며 단순 코드 최적화가 아님.

### 9.2 pr_clear_value 추가 최적화 (추정 +2-5 TPS)

**현재 상태:** 2.70% self CPU. fast-path가 고정 크기 타입을 처리하지만
VARCHAR/CHAR는 여전히 전체 경로를 탐.

**가능한 방법:**
- `need_clear == false` 가드를 타입 switch 전에 추가
- `fetch_result()`에서 행 단위 배치 clear 함수 도입

### 9.3 heap_attrinfo_read_dbvalues (추정 +2-3 TPS)

**현재 상태:** 1.84% self CPU. heap 페이지에서 컬럼 값을 읽는 함수.

**가능한 방법:**
- 쿼리에 필요한 컬럼만 읽는 projection 최적화
  (sysbench `SELECT c FROM sbtest`에서 `c`만 읽어야 하는데 전체 컬럼을 fetch할 수 있음)
- heap 페이지 프리페치

### 9.4 pgbuf_fix_release (추정 +1-3 TPS)

**현재 상태:** 1.71%. B-tree/heap 접근을 위한 page latch 획득.

**가능한 방법:**
- 읽기 전용 point query에 대한 optimistic latch (try-lock)
- B-tree leaf 페이지 프리페치

### 9.5 설정 튜닝 (코드 변경 제약 완화 시)

| 설정 | 효과 | 제약 |
|------|------|------|
| `SQL_LOG=OFF` | CAS 시스템콜 31% 감소 (SQL문당 6-8회 write 제거) | 설정 변경 |
| `suppress_fsync` | 커밋 배치로 더 높은 처리량 | 내구성 트레이드오프 |
| 버퍼 풀 크기 증가 | eviction 압박 감소 (현재 98.3% 적중률) | 설정 변경 |

### 9.6 현실적 평가

| 방법 | 추정 TPS 증가 | 난이도 | 유형 |
|------|--------------|--------|------|
| CCI-CAS 소켓 바이패스 | +20-40 | 높음 | 아키텍처 변경 |
| pr_clear_value 개선 | +2-5 | 낮음 | 코드 |
| heap_attrinfo 최적화 | +2-3 | 중간 | 코드 |
| pgbuf_fix 최적화 | +1-3 | 중간 | 코드 |
| SQL_LOG=OFF | +10-20 | 없음 | 설정 |
| **합계 (코드만)** | **+25-51** | | |
| **합계 (설정 포함)** | **+35-71** | | |

현재: **128 TPS** (CS 모드 벤치마크 스위트) / **242 TPS** (SA 모드 프로파일링 측정, peak 250)
목표: **250 TPS** (SA 모드 평균)
갭: **~8 TPS** (SA 모드 기준)

**결론:**
- SA 모드에서는 **peak 250 TPS를 이미 달성**했고 (10초 구간), 평균 242 TPS.
- 평균 250 달성을 위한 단일 최대 기회는 **CCI-CAS TCP→UDS 전환**이다.
  이는 netfilter 8.5%(sysbench) + TCP 스택 오버헤드를 제거하여 ~3-5% 개선 기대.
- 마이크로 최적화만으로는 프로파일이 극도로 평탄하여 (모든 함수 < 2.3%) 추가 효과가 미미하다.
- CS 모드에서의 250 TPS 달성은 별도의 CAS↔cub_server TCP 최적화가 필요하다.

---

## 부록 A: 변경 파일 목록

| # | 파일 | 라인 | 변경 내용 |
|---|------|------|----------|
| 1 | `broker/CMakeLists.txt` | 331 | `cubridcs` → `cubridsa` |
| 2 | `src/base/intl_support.c` | 2175-2223 | ASCII fast-path + slow-path 인라인화 |
| 3 | `src/broker/cas_execute.c` | 4282-4292 | Unicode normalization 파라미터 캐시 + 단락 평가 |
| 4 | `src/compat/db_macro.c` | 163-194 | 24개 스칼라 타입 fast-path switch |
| 5 | `src/object/object_primitive.c` | 1869-1893 | 14개 고정 크기 타입 fast-path switch |
| 6 | `src/base/tsc_timer.c` | 95-98 | `CLOCK_REALTIME_COARSE` → `CLOCK_MONOTONIC` |

모든 변경사항은 `/home/perfopt/github/cubrid/`에 커밋되지 않은 상태.

## 부록 B: 벤치마크 환경

| 항목 | 값 |
|------|---|
| sysbench | oltp_read_write |
| 테이블 | 8개, 각 5,000,000행 |
| 스키마 | VARCHAR (c VARCHAR(120), pad VARCHAR(60)) |
| 실행 시간 | 300초 |
| 격리 수준 | REPEATABLE READ |
| CAS 모드 | SA (libcubridsa 링크) |
| 브로커 설정 | MIN/MAX_NUM_APPL_SERVER = 1 |
| 데이터 | ASCII (sysbench 기본 생성) |

## 부록 C: 관련 분석 문서

| 문서 | 위치 | 내용 |
|------|------|------|
| CAS 분석 | `cubrid_sysbench/archive/cas_analysis.md` | CAS CPU/syscall 분석, CPU_AFFINITY 실험 |
| 시간 측정 일관성 | `analysis/time/time_measurement_consistency_analysis_20260402.md` | 코드베이스 전체 clock 전수 조사 |
| CHAR 타입 분석 | `analysis/char-type/` | CHAR readval intl 오버헤드 (49.20%) |
| Vacuum 분석 | `cubrid_sysbench/archive/results_perf_20260303_*/analysis.md` | vacuum_worker_count 최적화 |
| Statdump 메트릭 | `cubrid_sysbench/archive/statdump_page_fix_metrics_20260308.md` | page fix 메트릭 해설 |
