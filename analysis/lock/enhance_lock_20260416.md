# CUBRID Lock Wait 분석 및 Lock Manager 개선 방안

## 배경

WS_LOCK(key share), WX_LOCK(no key exclusive) 도입으로 TPC-C deadlock은 0건으로 해결됨.
그러나 lock wait는 여전히 발생하며, PostgreSQL 대비 ~17% 낮은 tpmC를 보임.

### 벤치마크 조건
- 100 warehouses, 200 terminals, BenchmarkSQL 4.1, waitScale=0

### 수치 비교

| 항목 | CUBRID | PostgreSQL |
|------|--------|------------|
| tpmC (200t) | 61,278 | 71,565 |
| tpmTOTAL | 136,108 | 159,101 |
| Deadlocks | 0 | 0 |
| Lock waits (누적) | 335 | 측정 불가 (스냅샷 0) |
| NewOrder P90 | 0.21s | 0.15s |
| Payment P90 | 0.12s | 0.11s |

### CUBRID statdump (200 terminals, 누적)

```
Num_object_locks_acquired     =  75,919
Num_object_locks_converted    =  13,243
Num_object_locks_re-requested = 324,886
Num_object_locks_waits        =     335
Num_deadlocks                 =       0
```

---

## 1. Lock Wait 발생 지점: CUBRID vs PostgreSQL

### TPC-C Hotspot SQL

| Hotspot | 트랜잭션 | SQL | 경합도 |
|---------|---------|-----|--------|
| **warehouse** (100행) | Payment (43%) | `UPDATE warehouse SET w_ytd += ?` | ~10 tx/sec/row |
| **district** (1,000행) | New-Order (45%) | `SELECT district FOR UPDATE` + `UPDATE d_next_o_id` | ~2 tx/sec/row |
| **district** (1,000행) | Payment (43%) | `UPDATE district SET d_ytd += ?` | New-Order와 교차 |
| **stock** (100K행) | New-Order | `SELECT stock FOR UPDATE` + `UPDATE stock` | 분산, 낮음 |

### 1.1 Warehouse UPDATE 경합 (가장 뜨거운 hotspot)

**PostgreSQL 동작:**

```
TX1: UPDATE warehouse SET w_ytd += ? WHERE w_id = 1

  1. index scan → target tuple 찾음 (heap page pin + content lock)
  2. tuple header의 xmax에 TX1의 XID 기록 (= row lock)
     → 별도 lock manager 호출 없음. page는 이미 pin 상태.
  3. 새 tuple 버전 생성 (MVCC copy-on-write)
  4. page content lock 해제

TX2: 같은 row UPDATE 시도

  1. index scan → target tuple 찾음
  2. xmax에 TX1의 XID 발견 → "이미 잠김" 인식
  3. XactLockTableWait(TX1's XID) 호출
     → TX1의 "transactionid" lock에 대해 대기
     → lock manager의 heavyweight lock이지만, TX당 1개만 존재
  4. TX1 commit → transactionid lock 해제 → TX2 깨어남
  5. TX2는 t_ctid를 따라 새 tuple 버전을 찾아서 UPDATE 재시도
```

**CUBRID 동작:**

```
TX1: UPDATE warehouse SET w_ytd += ? WHERE w_id = 1

  1. lock_internal_perform_lock_object() 호출
     a. lock-free hashmap에서 warehouse row OID로 LK_RES 검색/생성
     b. res_mutex 획득
     c. LK_ENTRY 할당 (freelist에서)
     d. holder list에 삽입, total_holders_mode 갱신
     e. lock_insert_into_tran_hold_list() → tran_lock->hold_mutex 획득/해제
     f. res_mutex 해제
  2. heap page fix → tuple 수정 → page unfix

TX2: 같은 row UPDATE 시도

  1. lock_internal_perform_lock_object() 호출
     a. hashmap에서 같은 LK_RES 검색
     b. res_mutex 획득
     c. holder list 순회 → TX1의 entry 발견
     d. lock_Comp[WX][WX] = NO (또는 X vs X = NO)
     e. LK_ENTRY 할당 → waiter list에 추가
     f. total_waiters_mode 갱신
     g. res_mutex 해제
     h. lock_suspend() → thread 수면
  2. TX1 commit → lock_internal_perform_unlock_object()
     a. res_mutex 획득
     b. TX1 entry를 holder list에서 제거
     c. lock_grant_blocked_waiter() → waiter list 순회
     d. TX2의 entry를 waiter→holder로 이동
     e. lock_resume(TX2) → TX2 깨움
     f. res_mutex 해제
```

### 1.2 핵심 구조 차이

| 구분 | PostgreSQL | CUBRID |
|------|-----------|--------|
| **Row lock 저장** | tuple header (xmax 필드) | 중앙 lock table (LK_RES + LK_ENTRY) |
| **동기화 포인트** | **1개** — page content lock (update에 이미 필요) | **2개** — res_mutex + page latch |
| **Wait 대상** | blocker의 transactionid (TX당 1개) | 개별 row의 LK_RES (row마다 별도) |
| **Lock 취득 비용** | xmax 기록 (이미 pin된 page에 쓰기) | hash lookup + mutex lock + alloc + list insert + mutex unlock |
| **Lock 해제** | commit 시 transactionid lock 1개 해제 → 대기자 일괄 깨움 | row별 res_mutex 잡고 waiter 순회 후 개별 grant |
| **메모리** | 추가 0바이트 (tuple header 재사용) | LK_ENTRY (~128B) + LK_RES (최초) per row |
| **Cache 친화도** | lock 정보가 tuple과 같은 page (이미 캐시됨) | LK_ENTRY가 별도 메모리에 산재 |
| **Deadlock 감지** | on-demand, transactionid 수만큼 (작은 그래프) | 100ms 주기 daemon, 전체 hash table 순회 |

**결론:** PostgreSQL은 row lock을 tuple header에 내장하여 별도 lock manager 동기화 없이 처리.
CUBRID는 같은 row에 대해 **res_mutex(lock table) + page latch**로 이중 동기화 필요.
이것이 contention window를 넓히는 구조적 차이.

### 1.3 District 경합 (New-Order + Payment 교차)

**New-Order:**
```sql
SELECT d_next_o_id, d_tax FROM district WHERE d_id = ? AND d_w_id = ? FOR UPDATE
UPDATE district SET d_next_o_id = d_next_o_id + 1 WHERE d_id = ? AND d_w_id = ?
```

**Payment:**
```sql
UPDATE district SET d_ytd = d_ytd + ? WHERE d_w_id = ? AND d_id = ?
```

PostgreSQL: FOR UPDATE가 xmax에 직접 기록, 후속 UPDATE는 같은 TX이므로 lock 재취득 없음.
CUBRID: FOR UPDATE로 X_LOCK 취득 (res_mutex 1회) → UPDATE 시 lock re-request (res_mutex 1회 더).
  → 이 패턴이 `Num_object_locks_re-requested = 324,886`의 주요 원인.

---

## 2. Lock Manager Latch 개선 분석

### 2.1 현재 아키텍처

CUBRID lock manager는 이미 fine-grained 설계:

```
lk_Gl (LK_GLOBAL_DATA)
  ├─ m_obj_hash_table: lock-free hashmap (global latch 없음)
  ├─ DL_detection_mutex: deadlock 감지 전용 (주기적)
  └─ tran_lock_table[]: per-transaction
       ├─ hold_mutex: hold list 보호
       └─ non2pl_mutex: non2pl list 보호

LK_RES (per-resource, per-row)
  ├─ res_mutex: 이 row의 holder/waiter list 보호 ← 주요 경합 지점
  ├─ holder list: LK_ENTRY 연결 리스트
  └─ waiter list: LK_ENTRY 연결 리스트
```

### 2.2 주요 비용 분석 (statdump 기반)

| 연산 | 횟수 | res_mutex 필요 | 비고 |
|------|------|---------------|------|
| Lock acquired | 75,919 | O | 새 lock 취득 |
| Lock re-requested | 324,886 | O (현재) | 이미 보유한 lock 재확인 |
| Lock converted | 13,243 | O | mode 승격 |
| Lock waits | 335 | O | 실제 blocking |

**핵심:** res_mutex를 잡는 총 횟수 ≈ 414,048+ (acquired + re-requested + converted)
이 중 re-requested가 **78%** 를 차지. 이미 잡고 있는 lock을 재확인하는데 res_mutex를 잡는 것이 최대 비효율.

### 2.3 개선안

#### 개선 1: Re-request Fast Path (res_mutex 우회)

**현재 코드** (`lock_manager.c:3618-3654`, `lock_tran_lk_entry`):

```c
// res_mutex를 잡은 상태에서 실행
if (entry_ptr->granted_mode >= lock)
{
  // 이미 같거나 더 강한 lock을 보유 중
  entry_ptr->count++;
  pthread_mutex_unlock (&res_ptr->res_mutex);
  return LK_GRANTED;  // Num_object_locks_re-requested 증가
}
```

**개선안:**

res_mutex를 잡기 전에, 트랜잭션의 `LK_TRAN_LOCK.inst_hold_list`에서 해당 OID의 entry를 먼저 검색.
같은 mode 이상의 lock을 이미 보유 중이면 res_mutex 없이 atomic increment만으로 처리.

```c
// lock_internal_perform_lock_object() 진입 시, res_mutex 잡기 전
entry_ptr = lock_find_tran_hold_entry (tran_index, oid);
if (entry_ptr != NULL && entry_ptr->granted_mode >= lock)
{
  // Fast path: res_mutex 없이 re-request 처리
  ATOMIC_INC_32 (&entry_ptr->count, 1);
  perfmon_inc_stat (PSTAT_LK_NUM_RE_REQUESTED_ON_OBJECTS);
  return LK_GRANTED;
}
// 그 외: 기존 경로 (res_mutex 획득 후 처리)
```

**필요 작업:**
- `LK_TRAN_LOCK.inst_hold_list` 검색을 hold_mutex 없이 안전하게 수행할 수 있는지 검증
  - hold_list는 해당 트랜잭션만 추가/삭제하므로 같은 thread에서는 안전
  - 단, lock release 시 다른 thread에서 삭제 가능 → entry_ptr 유효성 확인 필요
- `entry_ptr->granted_mode` 읽기가 atomic하도록 보장 (int 크기면 보통 안전)
- `entry_ptr->count` atomic increment

**예상 효과:**
- res_mutex 접근 ~78% 감소 (324,886건의 re-request 대부분 우회)
- Warehouse/district hotspot에서 res_mutex 경합 대폭 감소
- 난이도: 중간 (thread-safety 검증 필요)

#### 개선 2: FOR UPDATE + UPDATE 중복 Lock 제거

**현재 패턴 (New-Order의 district):**

```
1. SELECT ... FOR UPDATE  → lock_object(X_LOCK)  → res_mutex 1회
2. UPDATE ...             → lock_object(X_LOCK)  → res_mutex 1회 (re-request)
```

같은 트랜잭션이 같은 row에 대해 FOR UPDATE 후 UPDATE하면, UPDATE 시점에 lock을 다시 요청할 필요 없음.

**개선안:**

scan manager 또는 query executor에서 FOR UPDATE로 이미 lock을 잡은 row에 대해
UPDATE 시 lock 재요청을 생략하는 플래그 전달.

```c
// query_executor.c 또는 scan_manager.c에서
if (scan->scan_op_type == S_SELECT_WITH_LOCK && already_locked_by_current_scan)
{
  // lock_object() 호출 생략
  // 이미 FOR UPDATE에서 X_LOCK 보유 중
}
```

**예상 효과:**
- Lock re-request 중 FOR UPDATE→UPDATE 패턴 제거
- district: New-Order당 1회 감소 (약 306K txns × 1 = 306K 감소)
- stock: New-Order당 5~15회 감소 (order line 수만큼)
- 난이도: 중간 (scan context에 lock 상태 전달 필요)

#### 개선 3: Lock Conversion 최적화

**현재:** `Num_object_locks_converted = 13,243`

Lock conversion은 이미 보유한 lock을 더 강한 mode로 승격할 때 발생.
승격 시 res_mutex를 잡고 compatibility check + holder list의 다른 entry 순회 필요.

**발생 패턴:**
- SELECT (S_LOCK) → UPDATE (X_LOCK) 승격
- WS_LOCK → WX_LOCK 승격 (FK 검사 후 UPDATE)

**개선안:**

UPDATE가 예정된 SELECT에서 처음부터 적절한 lock mode로 취득.
현재 FOR UPDATE는 이미 이렇게 동작하지만, FK 검사 경로 등에서 불필요한 conversion 발생 가능.

**예상 효과:** 13,243건의 conversion 제거 → res_mutex 경합 감소
**난이도:** 낮음 (lock mode 결정 로직 수정)

#### 개선 4: Deadlock Detection On-demand 전환

**현재:** 100ms 주기 daemon이 전체 hash table을 순회하며 WFG(Wait-For Graph) 구성

```c
// lock_manager.c:7741-7743
for (res_ptr = iterator.iterate(); res_ptr != NULL; res_ptr = iterator.iterate())
{
  // 모든 LK_RES를 순회하며 waiter→holder 관계 수집
}
```

TPC-C에서 lock entry가 수만~수십만 개이므로, 100ms마다 전체 순회는 불필요한 오버헤드.
실제 waiter는 335건뿐인데 전체 테이블을 스캔.

**PostgreSQL 방식:** wait 발생 시점에 해당 wait chain만 따라가며 cycle 검출.
비용이 wait 중인 트랜잭션 수에 비례 (전체 lock 수가 아님).

**개선안:**

```
기존: 100ms timer → 전체 hash table 순회 → WFG 구성 → cycle 검출
개선: lock_suspend() 시점에 해당 waiter의 wait chain만 추적
      → chain에서 cycle 발견 시 즉시 victim 선정
      → 주기적 full scan 제거
```

**예상 효과:**
- 100ms 주기 full scan 오버헤드 제거
- Deadlock 감지 지연 감소 (현재 최대 100ms → 즉시)
- DL_detection_mutex 경합 제거
- 난이도: 높음 (WFG 관리 로직 재설계)

#### 개선 5: (장기) Tuple Header 기반 Row Lock Fast Path

**현재 MVCC record header** (`src/transaction/mvcc.h:37-46`):

```c
struct mvcc_rec_header {
  int mvcc_flag;
  MVCCID mvcc_ins_id;
  MVCCID mvcc_del_id;      // ← 여기에 lock 정보 내장 가능
  LOG_LSA prev_version_lsa;
};
```

**PostgreSQL 방식:**
- xmax 필드에 locker의 XID 기록 = row lock
- 별도 lock table entry 불필요 (단일 exclusive holder인 경우)
- MultiXact는 shared lock이 필요한 경우만 사용

**CUBRID 적용 방안:**

단일 트랜잭션이 exclusive로 잡는 일반적인 경우:
- `mvcc_del_id` 또는 별도 필드에 locker의 MVCCID 기록
- Lock 취득 시 lock table이 아닌 tuple header만 확인/수정
- Page latch가 이미 잡혀 있으므로 추가 동기화 불필요

복잡한 경우 (shared lock, 다중 holder)만 lock table fallback:
- WS_LOCK 등 shared mode가 필요한 경우
- Lock escalation이 필요한 경우

**예상 효과:**
- Uncontended case에서 lock table 접근 완전 제거
- res_mutex 경합 근본적 해소
- PostgreSQL과 동등한 row lock 성능
- 난이도: 매우 높음 (아키텍처 수준 변경, tuple header ↔ lock table 상태 동기화)

---

## 3. 개선안 우선순위

| # | 개선안 | 난이도 | 예상 효과 | 우선순위 |
|---|--------|--------|----------|---------|
| 1 | Re-request fast path (res_mutex 우회) | 중간 | res_mutex 접근 ~78% 감소 | **P0** |
| 2 | FOR UPDATE + UPDATE 중복 lock 제거 | 중간 | re-request 추가 감소 | **P1** |
| 3 | Lock conversion 최적화 | 낮음 | 13K conversion 제거 | **P1** |
| 4 | Deadlock detection on-demand 전환 | 높음 | 100ms full scan 제거 | **P2** |
| 5 | Tuple header row lock fast path | 매우 높음 | lock table 접근 근본 제거 | **P3** (장기) |

### P0부터 시작하는 이유

개선 1(re-request fast path)만으로 **가장 큰 비용인 324,886건의 res_mutex 접근 대부분을 제거**할 수 있음.
구현 변경 범위가 `lock_internal_perform_lock_object()` 함수 진입부에 한정되어 리스크가 낮음.

---

## 4. 관련 코드 위치

| 파일 | 라인 | 설명 |
|------|------|------|
| `src/transaction/lock_manager.c:3220` | `lock_internal_perform_lock_object()` | lock 취득 메인 함수 |
| `src/transaction/lock_manager.c:3341` | `find_or_insert()` | hash table 조회 + res_mutex 획득 |
| `src/transaction/lock_manager.c:3618` | `lock_tran_lk_entry` | re-request 처리 (res_mutex 보유 상태) |
| `src/transaction/lock_manager.c:3943` | `lock_internal_perform_unlock_object()` | lock 해제 + waiter grant |
| `src/transaction/lock_manager.c:2627` | `lock_grant_blocked_waiter()` | 대기자 grant 루프 |
| `src/transaction/lock_manager.c:5814` | deadlock detection daemon | 100ms 주기 full scan |
| `src/transaction/lock_manager.c:7694` | `lock_detect_local_deadlock()` | WFG 구성 (전체 hash 순회) |
| `src/transaction/lock_manager.h:174` | `LK_RES` 구조체 | res_mutex, holder/waiter list |
| `src/transaction/lock_manager.c:322` | `LK_TRAN_LOCK` 구조체 | per-transaction hold_mutex |
| `src/transaction/lock_table.c:90` | `lock_Comp[][]` | lock 호환성 매트릭스 |
| `src/transaction/mvcc.h:37` | `mvcc_rec_header` | MVCC record header (장기 개선 대상) |

## 5. 벤치마크 결과 참조

- CUBRID: `cubrid_tpcc/results/run_20260415_2353/`
- PostgreSQL: `pg_tpcc/results/pg_run_20260329_1606_OPEN/`
- 이전 분석 (deadlock): `analysis/lock/tpcc_deadlock_scenario.md`
