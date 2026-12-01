# hjoin_execute_internal 실행 흐름도

## 전체 흐름

```
hjoin_execute_internal(thread_p, manager, context)
│
├── list_id = qfile_open_list()           ← 결과 출력용 빈 리스트 생성
├── hjoin_init_context()                  ← context 초기화 (build/probe 방향 결정)
├── qfile_open_list_scan(build->list_id)  ← 빌드 입력 스캔 준비
│
├── hjoin_build()                         ← 해시 테이블 빌드 (read-only 완성)
│   │
│   └── build 입력 전체 스캔 → MHT_HLS_TABLE에 삽입
│       (method: memory / hybrid / hash_file)
│
├── qfile_open_list_scan(probe->list_id)  ← 프로브 입력 스캔 준비
│
├─── IS_OUTER_JOIN? ──────────────────────────────────────┐
│    YES                                                  │
│    └── hjoin_outer_probe()  ← NULL-fill 순차 처리       │
│                                                         │
│    NO (INNER JOIN)                                      │
│    └─── Probe Parallel Gate ────────────────────┐       │
│         │                                       │       │
│         │ 조건 체크:                              │       │
│         │ ① context_cnt == 0 (SINGLE 경로)       │       │
│         │ ② px_worker_manager == NULL (중첩 아님) │       │
│         │ ③ HASH_METH_IN_MEM (인메모리 해시)      │       │
│         │                                       │       │
│         ├── 조건 불충족 ──────────┐               │       │
│         │                       ▼               │       │
│         │              hjoin_probe() ← Serial   │       │
│         │              (단일 스레드 프로브)        │       │
│         │                       │               │       │
│         ├── 조건 충족            │               │       │
│         │                       │               │       │
│         ▼                       │               │       │
│   compute_parallel_degree()     │               │       │
│   (HASH_JOIN, probe_page_cnt,   │               │       │
│    hint_parallelism)            │               │       │
│         │                       │               │       │
│         ├── degree < 2 ─────────┘ ← Serial      │       │
│         │                       fallback        │       │
│         ├── degree >= 2                         │       │
│         │                                       │       │
│         ▼                                       │       │
│   try_reserve_workers(degree)                   │       │
│         │                                       │       │
│         ├── NULL (워커 부족) ────┘ ← er_clear()  │       │
│         │                       Serial fallback │       │
│         ├── 성공                                 │       │
│         │                                       │       │
│         ▼                                       │       │
│   ┌─────────────────────────────────────┐       │       │
│   │      probe_partitions()             │       │       │
│   │      (Parallel Probe Path)          │       │       │
│   │                                     │       │       │
│   │  상세 흐름은 아래 참조               │       │       │
│   └─────────────────────────────────────┘       │       │
│         │                                       │       │
│         ├── 성공: list_id 폐기, goto cleanup    │       │
│         │   (context->list_id는 probe_partitions│       │
│         │    가 이미 설정)                       │       │
│         │                                       │       │
│         └── 실패: goto error_exit               │       │
│                                                 │       │
│   release_workers() ← 항상 실행                  │       │
│                                                 │       │
├── (Serial Path) qfile_close_list(list_id) ──────┘       │
│   context->list_id = list_id                            │
│                                                         │
├── cleanup: ─────────────────────────────────────────────┘
│   qfile_close_scan(outer)
│   qfile_close_scan(inner)
│   hjoin_clear_hash_scan(context)
│
└── return error
```

## probe_partitions() 상세 흐름

```
probe_partitions(thread_ref, manager, context)
│
├── shared_info 초기화
│   ├── scan_mutex 생성
│   ├── next_vpid = probe->list_id->first_vpid  ← 첫 페이지부터
│   └── task_list_ids[N] = NULL 배열 할당
│
├── task_manager 생성 (probe_wm의 worker pool 사용)
│
├── probe_task × N개 push
│   │
│   │  ┌──── probe_task[0] ──────────────────────┐
│   │  │                                         │
│   │  │  1. task-local HASH_LIST_SCAN 복제       │
│   │  │     (해시 테이블은 공유, 커서만 독립)      │
│   │  │                                         │
│   │  │  2. task-local temp_key/temp_new_key     │
│   │  │     (qdata_alloc_hscan_key)             │
│   │  │                                         │
│   │  │  3. qfile_open_list_scan(build->list_id) │
│   │  │     (task별 독립 build scan)             │
│   │  │                                         │
│   │  │  4. local_list_id = qfile_open_list()    │
│   │  │     (task별 독립 출력 리스트)             │
│   │  │                                         │
│   │  │  5. Loop:                               │
│   │  │     ┌──────────────────────────┐        │
│   │  │     │ get_next_page()          │        │
│   │  │     │ (mutex 보호, shared      │        │
│   │  │     │  next_vpid에서 claim)    │        │
│   │  │     │                          │        │
│   │  │     │ page 없음 → Loop 종료    │        │
│   │  │     │                          │        │
│   │  │     │ page 내 tuple 순회:      │        │
│   │  │     │  ├── hjoin_fetch_key     │        │
│   │  │     │  ├── hjoin_probe_key     │        │
│   │  │     │  │   (hash table lookup) │        │
│   │  │     │  └── match → local_list  │        │
│   │  │     │      에 tuple append     │        │
│   │  │     └──────────────────────────┘        │
│   │  │                                         │
│   │  │  6. Cleanup:                            │
│   │  │     qfile_close_list_scan(build)        │
│   │  │     free temp_key/temp_new_key          │
│   │  │     qfile_close_list(local_list_id)     │
│   │  │     shared_info.task_list_ids[i]        │
│   │  │       = local_list_id                   │
│   │  └─────────────────────────────────────────┘
│   │
│   │  probe_task[1] ... probe_task[N-1] 동일 구조
│   │  (각자 다른 page를 claim하여 병렬 처리)
│   │
│   └── task_manager.join()  ← 모든 worker 완료 대기
│
├── 에러 체크
│
├── per-task list_id merge
│   │
│   │  task_list_ids[0] ──┐
│   │  task_list_ids[1] ──┼── qfile_connect_list()
│   │  task_list_ids[2] ──┤   로 O(1) 포인터 연결
│   │  ...               ──┘
│   │
│   └── context->list_id = 병합된 최종 리스트
│
├── Cleanup:
│   ├── task_list_ids 배열 해제
│   └── scan_mutex 삭제
│
└── return error
```

## 페이지 분배 (get_next_page) 상세

```
      Probe Input (probe->list_id)
      ┌────────┬────────┬────────┬────────┬────────┐
      │ Page 0 │ Page 1 │ Page 2 │ Page 3 │ Page 4 │ ...
      └────────┴────────┴────────┴────────┴────────┘
         ↑
     shared next_vpid (mutex 보호)

  Worker 0 claims Page 0  →  next_vpid = Page 1
  Worker 1 claims Page 1  →  next_vpid = Page 2
  Worker 0 claims Page 2  →  next_vpid = Page 3   (Worker 0이 먼저 끝남)
  Worker 2 claims Page 3  →  next_vpid = Page 4
  ...
  next_vpid = NULL_VPID  →  모든 worker 종료
```

## Serial vs Parallel 경로 비교

```
┌─────────── Serial Path ──────────────┐  ┌────────── Parallel Path ─────────────────┐
│                                      │  │                                          │
│  hjoin_probe()                       │  │  probe_partitions()                      │
│  ┌────────────────────────────┐      │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │ 단일 스레드                 │      │  │  │ Worker 0 │ │ Worker 1 │ │ Worker 2 │  │
│  │                            │      │  │  │          │ │          │ │          │  │
│  │ Page 0 → probe → list_id  │      │  │  │ Page 0,3 │ │ Page 1,4 │ │ Page 2,5 │  │
│  │ Page 1 → probe → list_id  │      │  │  │    ↓     │ │    ↓     │ │    ↓     │  │
│  │ Page 2 → probe → list_id  │      │  │  │ local[0] │ │ local[1] │ │ local[2] │  │
│  │ Page 3 → probe → list_id  │      │  │  └──────────┘ └──────────┘ └──────────┘  │
│  │ ...                        │      │  │        │            │            │        │
│  │                            │      │  │        └────────────┼────────────┘        │
│  │ 순차 출력                   │      │  │                    ▼                      │
│  └────────────────────────────┘      │  │         qfile_connect_list()              │
│                                      │  │         (O(1) 포인터 연결)                 │
│  결과: list_id                       │  │                    ▼                      │
│                                      │  │         context->list_id (병합 결과)       │
└──────────────────────────────────────┘  └──────────────────────────────────────────┘
```
