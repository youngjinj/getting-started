# Parallel Probe 구현 및 벤치마크

> 2026-04-16. `parallel-popping-steele` 플랜 기반 구현 완료 후 기록.

## 1. 구현 요약

### 변경 파일 (+641 lines)

| 파일 | 변경 | 내용 |
|------|------|------|
| `query_hash_join.h` | +27 | `HASHJOIN_SHARED_PROBE_INFO` 구조체, `hint_parallelism` 필드, `num_probe_workers` stats 필드, `hjoin_probe_key`/`hjoin_merge_tuple_to_list_id` extern 선언 |
| `query_hash_join.c` | +62 | probe-parallel gate (`hjoin_execute_internal` c.672-717), `hint_parallelism` 초기화, `hjoin_probe_key`/`hjoin_merge_tuple_to_list_id` static→non-static |
| `px_hash_join.hpp` | +6 | `probe_partitions()` 선언 |
| `px_hash_join.cpp` | +119 | `probe_partitions()` 구현 — shared info 초기화, N개 probe_task push, join, per-task list_id merge |
| `px_hash_join_task_manager.hpp` | +22 | `probe_task` 클래스, `push_entry_task` |
| `px_hash_join_task_manager.cpp` | +401 | `probe_task::execute`, `get_next_page`, `retire`, constructor |

### Gate 조건 (`hjoin_execute_internal` c.677)

```c
if (manager->context_cnt == 0           /* SINGLE 경로 */
    && manager->px_worker_manager == NULL  /* 중첩 병렬 아님 */
    && context->hash_scan.hash_list_scan_type == HASH_METH_IN_MEM)  /* 인메모리 해시만 */
```

- `compute_parallel_degree(HASH_JOIN, probe_page_cnt, manager->hint_parallelism)` 으로 degree 결정
- `hint_parallelism`: `xasl->parallelism` 원본 값 보존 (hjoin_try_parallel이 num_parallel_threads를 덮어쓰는 문제 회피)
- degree >= 2일 때 `try_reserve_workers` → `probe_partitions` → `release_workers`
- 실패 시 `er_clear()`로 serial `hjoin_probe` fallback

### probe_task 스레드 안전 설계

| 대상 | 전략 |
|------|------|
| `HASH_LIST_SCAN` | task-local shallow copy. 해시 테이블 자체는 공유 (read-only) |
| `temp_key` / `temp_new_key` | task-local `qdata_alloc_hscan_key` |
| `build list_scan_id` | task별 `qfile_open_list_scan` / `qfile_close_list_scan` |
| probe input 분배 | `get_next_page()`로 shared `next_vpid`에서 mutex 보호 claim (split_task 패턴) |
| 결과 출력 | per-task `local_list_id` → 사후 `qfile_connect_list` merge |

### 비지원 (serial fallback)

- Outer join (`IS_OUTER_JOIN_TYPE`) — NULL-fill 순차 의미 보존
- `HASH_METH_HYBRID` / `HASH_METH_HASH_FILE` — 공유 `list_scan_id` 스레드 안전성 미확보
- `HASHJOIN_STATUS_PARALLEL` 내부 — join_task가 이미 병렬, 중첩 금지

## 2. 벤치마크

### 환경

- CUBRID 11.5.0.2172 debug build
- 빌드 사이드: `build_t` 1,000행 (작은 테이블, 파티션 없이 인메모리 해시 빌드)
- 프로브 사이드: `probe_t` 500,608행, VARCHAR(200) payload (~100MB)
- temp 볼륨 1GB 사전 할당 (temp 볼륨 할당에 의한 시간 차이 제거)
- `parallel_hash_join_page_threshold=0` (probe parallel 강제 활성화)

### 테스트 SQL

```sql
/* Warmup */
SELECT /*+ USE_HASH */ COUNT(*)
FROM probe_t p INNER JOIN build_t b ON p.fk_id = b.id;

SET TRACE ON;

SELECT /*+ USE_HASH PARALLEL(N) */ COUNT(*)
FROM probe_t p INNER JOIN build_t b ON p.fk_id = b.id;

SHOW TRACE;
```

### 결과 1: Heap Scan Parallel 4 고정, Probe Parallel만 ON/OFF

| | Probe OFF | Probe ON | 개선 |
|---|---|---|---|
| 전체 시간 | 787ms | 491ms | **-38%** |
| HASHJOIN 시간 | 651ms | 354ms | **-46%** |
| PROBE 시간 | 405ms (serial) | 0ms (parallel path) | — |
| Heap scan workers | 4 | 4 | 동일 |
| 결과 행수 | 500,608 | 500,608 | 일치 |

### 결과 2: PARALLEL(16) — Heap 16 고정, Probe만 ON/OFF

| | Probe OFF | Probe ON | 개선 |
|---|---|---|---|
| 전체 시간 | 663ms | **277ms** | **-58%** |
| HASHJOIN 시간 | 516ms | **131ms** | **-75%** |
| PROBE 시간 | 444ms (serial) | 0ms (parallel path) | — |
| Heap scan workers | 16 | 16 | 동일 |
| 결과 행수 | 500,608 | 500,608 | 일치 |

### 결과 3: 힌트별 비교 (threshold=0)

| 힌트 | 전체 시간 | HASHJOIN | Heap workers | 개선 (vs P(0)) |
|---|---|---|---|---|
| `PARALLEL(0)` | 1,582ms | 1,446ms | 없음 | 기준 |
| `PARALLEL(4)` | 494ms | 357ms | 4 | **-69%** |
| `PARALLEL(16)` | **274ms** | **133ms** | **16** | **-83%** |
| auto (no hint) | 426ms | 286ms | 4 | **-73%** |

### Trace 출력 예 (PARALLEL(16), Probe ON)

```
Trace Statistics:
  SELECT (time: 277, fetch: 62504, fetch_time: 120, ioread: 0)
    SCAN (temp time: 63, fetch: 4972, ioread: 0, readrows: 500608, rows: 500608)
      HASHJOIN (time: 131, fetch: 57404, fetch_time: 110, ioread: 0)
        BUILD (time: 2, fetch: 0, ioread: 0, rows: 1000, method: memory)
        PROBE (time: 0, fetch: 0, ioread: 0, readrows: 0, readkeys: 0, rows: 0)
        SUBQUERY (uncorrelated)
                 (parallel workers: 2, time: 68, fetch: 43108, fetch_time: 62, ioread: 0)
          SELECT (time: 68, fetch: 43088, fetch_time: 62, ioread: 0)
            SCAN (table: dba.probe_t), (heap time: 67, fetch: 43080, ioread: 0, readrows: 500608)
                 (parallel workers: 16, heap time: 52..67, readrows: 30720..35712)
          SELECT (time: 1, fetch: 20, fetch_time: 0, ioread: 0)
            SCAN (table: dba.build_t), (heap time: 0, fetch: 16, ioread: 0, readrows: 1000)
```

- `PROBE (time: 0)`: serial probe 미호출, parallel path가 처리
- probe parallel worker 상세는 trace stats 미구현 상태 (코드 리뷰 HIGH #3)

## 3. 코드 리뷰 이슈

### CRITICAL (1건)

**`qfile_connect_list`의 `membuf` assertion 위험** (`px_hash_join.cpp:334`)

`probe_task`가 적은 tuple만 쓰면 `local_list_id`가 in-memory buffer에만 남아서 `qfile_connect_list`가 `membuf == NULL` assertion 실패 가능.

- 해소: `qfile_close_list`가 membuf를 flush하는지 확인 필요. 아니면 `QFILE_FLAG_USE_TEMP_FILE` 강제.

### HIGH (2건)

1. **`probe_task`가 `base_task`를 상속하지 않음** (`px_hash_join_task_manager.hpp:177`)
   - `cubthread::entry_task` 직접 상속으로 `m_task_manager`, `m_manager`, `m_index` 중복
   - `base_task` 상속으로 변경 + `push_entry_task` 제거 권장

2. **`num_probe_workers` 미할당 + trace 누락**
   - `HASHJOIN_STATS.num_probe_workers` 선언만 있고 값 미기록
   - `hjoin_trace_start`/`hjoin_trace_drain_worker_stats`/`hjoin_trace_end` 호출 누락
   - probe parallel workers 상세가 trace에 안 보이는 원인

### MEDIUM (3건)

1. **overflow page reassembly에서 double-free 위험** (`px_hash_join_task_manager.cpp:1019-1024`)
2. **`qfile_connect_list` 실패 시 `context->list_id` leak** (`px_hash_join.cpp:335-349`)
3. **`#pragma once` 사용** — 프로젝트 컨벤션 위반이나 기존 코드에서 온 것

### 긍정 평가

- hash_scan shallow copy + task-local temp_key 설계 올바름
- gate 조건 (SINGLE, IN_MEM, no outer join) 정확
- error path의 리소스 정리 철저
- `get_next_page` mutex 패턴은 검증된 `split_task` 패턴 재사용

## 4. 설계 결정 기록

### `hint_parallelism` 필드 추가 이유

`manager->num_parallel_threads`는 `xasl->parallelism` (힌트 원본)으로 초기화되지만, `hjoin_try_parallel()`이 partition-level degree 계산 후 0으로 덮어씌울 수 있다. SINGLE 경로에서 probe gate에 도달할 때 이미 0이면 `compute_parallel_degree(hint_degree=0)` → disabled.

`hint_parallelism` 필드로 원본 힌트를 보존하여, `PARALLEL(N)` 힌트가 probe parallel degree에도 정상 전달되도록 수정.

### `-1` (auto-compute) vs 힌트 전달

초기 구현은 `-1`을 하드코딩하여 항상 auto-compute. 힌트를 무시하는 문제 발생 (`PARALLEL(16)` 줘도 auto_degree=3으로 제한). `hint_parallelism` 전달로 수정 후 힌트 우선 동작 확인.

## 5. 남은 작업

- [ ] CRITICAL: `qfile_connect_list` membuf assertion 확인/수정
- [ ] HIGH: `probe_task` → `base_task` 상속으로 리팩토링
- [ ] HIGH: `num_probe_workers` 할당 + trace stats 구현
- [ ] MEDIUM: overflow page double-free 수정
- [ ] MEDIUM: `qfile_connect_list` 실패 시 `context->list_id` cleanup
- [ ] Outer join 지원 검토
- [ ] HYBRID/HASH_FILE 메서드 지원 검토
- [ ] 스트레스 테스트: TSAN/valgrind, 동시 세션 memory leak
- [ ] SQL 회귀: CircleCI SQL/shell 테스트 suite
- [ ] TPC-H Q5/Q7 벤치마크
