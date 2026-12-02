# perf record/report 사용법

- 날짜: 2026-04-07
- 관련 분석: `perf_char_readval_20260331.md`, `CBRD-26663.txt`

## 1. perf record — 프로파일 수집

```bash
perf record -g -F 997 -o perf.data -- <대상 명령>
```

| 옵션 | 의미 |
|------|------|
| `-g` | call graph(스택 트레이스) 수집 — 병목의 호출 경로를 추적할 수 있게 해준다 |
| `-F 997` | 샘플링 주파수 (Hz). 997Hz는 1ms마다 한 번 샘플링. 1000Hz 대신 997Hz 같은 소수를 쓰는 이유는 다른 주기 이벤트와 aliasing을 피하기 위함 |
| `-o perf.data` | 출력 파일명 (기본값 `perf.data`) |
| `-p <pid>` | 실행 중인 프로세스에 attach |
| `-a` | 전체 CPU 대상 시스템 와이드 수집 |
| `--call-graph dwarf` | frame pointer 대신 DWARF 사용 (최적화 빌드에서 스택이 끊길 때) |
| `--call-graph lbr` | Last Branch Record 기반 (Intel CPU, 오버헤드 적음) |

### CUBRID 분석 예시

```bash
perf record -g -F 997 -o perf.data -- csql -S -u dba demodb \
  -c "select /*+ parallel(0) */ count(*) from t1 where c2 = 'CUBRID TEST';"
```

실행 중인 서버 프로세스에 attach 하려면:

```bash
perf record -g -F 997 -p $(pgrep cub_server) -o perf.data -- sleep 30
```

## 2. perf report — TUI 모드

```bash
perf report
```

기본적으로 `perf.data`를 읽어서 함수별 overhead를 대화형 TUI로 표시한다.

### 주요 인터랙션

| 키 | 동작 |
|----|------|
| `Enter` / `+` | call graph 펼치기/접기 |
| `a` | 선택 함수의 어셈블리 annotate — 핫스팟 라인이 붉게 표시됨 |
| `/` | 함수명 검색 |
| `d` | DSO(공유 라이브러리) 필터 |
| `t` | thread 필터 |
| `h` | 도움말 |
| `q` | 종료 / 이전 화면으로 |

### 주요 옵션

| 옵션 | 의미 |
|------|------|
| `-i <file>` | 다른 perf.data 파일 지정 |
| `-g` | call graph 표시 (record 시 `-g`로 수집했을 때) |
| `--no-children` | children(누적) 제외, self overhead만 표시 |
| `-n` | 샘플 수 표시 |
| `--sort comm,dso,symbol` | 프로세스/라이브러리/심볼별 정렬 |
| `--stdio` | TUI 대신 텍스트 출력 |

## 3. 텍스트 추출 — 문서/CI 첨부용

### Top N 함수 (self overhead 기준) — Hotspot 확인

```bash
perf report --stdio --no-children --percent-limit 1 -n | head -40
```

- `--no-children`: 호출된 함수들의 비용을 누적하지 않음. "이 함수 본문이 직접 소비한 CPU"만 표시
- `--percent-limit 1`: 1% 미만 함수는 제외하여 노이즈 줄임
- 일반 `perf report`는 children overhead 기준으로 정렬되어, 상위 호출자(main, 스레드 엔트리 등)가 최상단에 오기 때문에 읽기 어려움

**장점**: 어느 함수가 비싼지 한눈에 파악. CPU bound 분석의 첫 단계로 적합.
**단점**: 호출 경로가 보이지 않아 "왜 이 함수가 호출되었는지"는 알 수 없음.

### Call chain 포함

```bash
perf report --stdio -g graph,0.5,caller
```

- `graph,0.5,caller`: 0.5% 이상의 노드만, caller 방향으로 표시
- `callee` 방향으로 보려면 `-g graph,0.5,callee`

### Call graph 노이즈 줄이기 — 주요 항목만 남기는 방법

기본 `graph,0.5,caller`도 깊은 트리에서는 노이즈가 많다. 다음 옵션들로 압축할 수 있다.

#### (a) 임계값 올리기

```bash
perf report --stdio -g graph,2,caller
```

- 2% 이상 노드만 표시. 5나 10까지 올리면 핵심 경로만 남음.

#### (b) 스택 깊이 제한

```bash
perf report --stdio -g graph,1,caller --max-stack 10
```

- `--max-stack 10`: 최대 10단계까지만 표시. 깊은 라이브러리 내부 호출 트리를 잘라냄.

#### (c) 특정 함수 주변만 추출

```bash
perf report --stdio -g graph,1,caller --symbol-filter=intl_char_size
```

- `--symbol-filter=<symbol>`: 해당 함수가 등장하는 호출 경로만 표시. 의심 함수 주변의 컨텍스트를 집중적으로 볼 때 가장 유용.
- 1차 hotspot 확인 후 의심 함수가 정해지면 이 옵션으로 좁혀서 본다.

#### (d) caller vs callee 방향

```bash
# caller: 누가 이 함수를 불렀나 (위로 추적)
perf report --stdio -g graph,1,caller

# callee: 이 함수가 누구를 불렀나 (아래로 추적)
perf report --stdio -g graph,1,callee
```

- 핫스팟이 어디서 호출되었는지 추적하려면 `caller`
- 어디로 시간을 흘려보내는지 추적하려면 `callee`

#### (e) 비율 표시 방식 (fractal)

```bash
perf report --stdio -g graph,1,caller,fractal
```

- `fractal`: 부모 비율 대비 상대값 표시. 호출 트리 안에서의 상대 비중을 보고 싶을 때.

### 특정 심볼만 필터 (간단한 prefix 필터)

```bash
perf report --stdio --no-children --symbol-filter=intl_
```

`intl_` 로 시작하는 함수만 표시.

## 4. perf annotate — 어셈블리 라인별 hotspot

```bash
perf annotate -s intl_nextchar_utf8
```

해당 함수의 어셈블리 각 명령어에 overhead 비율이 표시되어, 루프 안 어느 명령어가 병목인지 알 수 있다.

`perf report` TUI에서 함수 선택 후 `a` 키를 눌러도 동일한 결과를 볼 수 있다.

## 5. perf script — raw 샘플 덤프

```bash
perf script > perf.script.txt
```

각 샘플의 PID, 시간, 스택 트레이스가 모두 출력된다. flame graph 생성이나 커스텀 후처리용.

## 6. Flame Graph 생성

Brendan Gregg의 FlameGraph 스크립트를 사용:

```bash
git clone https://github.com/brendangregg/FlameGraph.git
cd FlameGraph

perf script -i ../perf.data | ./stackcollapse-perf.pl | ./flamegraph.pl > flame.svg
```

SVG로 열면 함수별 CPU 점유가 가로 막대 형태로 시각화된다. 클릭해서 특정 프레임으로 줌인 가능.

## 7. 자주 만나는 문제

### 7.1 권한 문제

```
You may not have permission to collect stats.
Consider tweaking /proc/sys/kernel/perf_event_paranoid
```

- 임시: `sudo sysctl -w kernel.perf_event_paranoid=-1`
- 영구: `/etc/sysctl.conf` 에 `kernel.perf_event_paranoid = -1` 추가

### 7.2 함수명이 주소로만 보임

- 디버그 심볼이 없는 경우 → debug 빌드로 재측정하거나 debuginfo 패키지 설치
- CUBRID의 경우 `./build.sh -m debug` 로 빌드한 바이너리를 사용

### 7.3 Call chain이 중간에 끊김

- 최적화(-O2 이상)로 frame pointer가 생략된 경우 발생
- 해결: record 시 `-g dwarf` 또는 `-g lbr` 사용
- DWARF는 디버그 섹션 기반이라 정확하지만 데이터 크기와 오버헤드가 큼
- LBR은 Intel CPU 전용이지만 오버헤드가 가장 낮음

### 7.4 kernel 심볼이 안 보임

- `sudo sysctl -w kernel.kptr_restrict=0`
- `/proc/kallsyms` 에 심볼이 있어야 함

## 8. 분석 워크플로우 예시

전형적인 분석 흐름은 "넓게 → 좁게 → 더 좁게" 단계로 진행한다.

```bash
# 0. 수집
perf record -g -F 997 -o perf.data -- <target>

# 1차. Hotspot 빠른 확인 — 어느 함수가 비싼지
perf report --stdio --no-children --percent-limit 1 -n -i perf.data | head -30

# 2차. 의심 함수 주변의 호출 경로 추적
perf report --stdio -g graph,1,caller --symbol-filter=<의심함수> -i perf.data

# 3차. 의심 함수 내부의 라인별 hotspot
perf annotate -s <의심함수>

# (선택) 전체 구조 시각화
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > flame.svg
```

**예: CHAR readval 분석에서의 적용**

```bash
# 1차에서 intl_nextchar_utf8 30.84%, intl_char_size 14.07% 발견
perf report --stdio --no-children --percent-limit 1 -n | head -30

# 2차에서 mr_data_readval_char → intl_char_size → intl_count_utf8_bytes → intl_nextchar_utf8 경로 확인
perf report --stdio -g graph,1,caller --symbol-filter=intl_char_size

# 3차에서 intl_nextchar_utf8 내부 어셈블리 hotspot 확인
perf annotate -s intl_nextchar_utf8
```

## 9. 참고

- 공식 문서: `man perf-record`, `man perf-report`, `man perf-annotate`
- Brendan Gregg의 perf Examples: http://www.brendangregg.com/perf.html
- FlameGraph: https://github.com/brendangregg/FlameGraph
