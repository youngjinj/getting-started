# intl_nextchar_utf8@plt 오버헤드 분석

- 날짜: 2026-04-07
- 관련 분석: `perf_char_readval_20260331.md`
- 대상: `mr_data_readval_char` → `intl_char_size` → `intl_nextchar_utf8` 호출 경로에서 관측된 `@plt` 4.29% overhead

## 1. @plt가 뭔가

PLT는 **Procedure Linkage Table**의 약자로, Linux 공유 라이브러리(`.so`)에서 함수를 호출할 때 거치는 간접 호출 메커니즘이다.

공유 라이브러리는 메모리 어디에 로드될지 컴파일 시점에 알 수 없다. 그래서 라이브러리 내 함수 호출은 직접 주소로 점프하지 못하고, PLT라는 중간 테이블을 경유한다.

```
caller → PLT entry → GOT(실제 주소 lookup) → 실제 함수
```

perf 프로파일에서 `intl_nextchar_utf8`가 30.84%, `intl_nextchar_utf8@plt`가 추가로 4.29% 잡힌 것은, 함수 본문 실행 비용과 **PLT를 경유하는 간접 호출의 오버헤드**가 따로 집계된 것이다.

## 2. 같은 .so 안인데 왜 PLT를 경유하는가

`intl_nextchar_utf8`는 `intl_support.c`에 정의되어 있고, 호출하는 쪽(`object_primitive.c` 등)도 모두 같은 `libcubridsa.so` 안에 있다. 그럼에도 PLT를 경유하는 이유는 두 단계에서 찾을 수 있다.

### 2.1 컴파일 단계 — Translation Unit 경계

컴파일러는 `.c` 파일을 하나씩 독립적으로 컴파일한다 (translation unit).

```
object_primitive.c  →  컴파일  →  object_primitive.o
intl_support.c      →  컴파일  →  intl_support.o
```

`object_primitive.c`를 컴파일할 때 컴파일러는 `intl_nextchar_utf8`의 **본문(body)** 을 볼 수 없고, 헤더의 선언(prototype)만 본다. 따라서 인라인할 수 없고, 외부 함수 호출 명령을 생성한다.

### 2.2 링크 단계 — 공유 라이브러리의 심볼 interpose 허용

```
object_primitive.o  ─┐
intl_support.o      ─┼─  링크  →  libcubridsa.so
...                 ─┘
```

공유 라이브러리는 기본적으로 모든 전역 함수 심볼을 외부에 노출한다. 링커는 런타임에 다른 `.so`나 `LD_PRELOAD` 등에 의해 `intl_nextchar_utf8`가 **interpose(대체)** 될 가능성을 고려해야 하므로, 같은 `.so` 내부 호출이라도 PLT를 경유하는 간접 호출로 만든다.

```
object_primitive.o의 호출:
  call intl_nextchar_utf8@plt    ← 직접 주소가 아닌 PLT 경유
       ↓
  PLT entry → GOT에서 실제 주소 읽기 → jump
```

결과적으로 `object_primitive.o`는 `intl_nextchar_utf8`의 본문을 못 보니 인라인도 안 되고, 링커는 interpose 가능성 때문에 직접 호출도 못 하는 상태가 된다.

## 3. 개선 방법

### 3.1 코드 수준 — 매크로/인라인 사용

`intl_support.h`에 이미 동일 기능의 매크로가 존재한다:

```c
// intl_support.h:71
#define INTL_GET_NEXTCHAR_UTF8(c, l) { \
    l = intl_Len_utf8_char[*(unsigned char*)(c)]; \
    c += (l); \
}
```

호출부를 함수 대신 매크로로 치환하면 컴파일 시점에 인라인되어 PLT와 함수 호출 오버헤드가 모두 사라진다. 또는 함수를 헤더에 `static inline`으로 정의하는 것도 동일한 효과.

### 3.2 빌드 수준 — 링커/컴파일러 플래그

코드 변경 없이 빌드 옵션만으로 PLT를 제거하는 방법.

#### (a) `-Wl,-Bsymbolic-functions`

같은 `.so` 안에서 함수 호출 시 PLT를 거치지 않고 직접 호출하도록 링커에 지시한다. 외부에서의 심볼 interpose를 포기하는 대신, 내부 호출이 모두 직접 바인딩된다.

- 코드 변경 없음
- 링커 플래그 한 줄 추가
- `.so` 전체에 적용
- 부작용: 외부에서 `LD_PRELOAD` 등으로 함수를 교체하는 게 불가능해짐

#### (b) `-fvisibility=hidden`

모든 심볼을 기본적으로 숨기고, 외부에 노출할 함수만 `__attribute__((visibility("default")))`로 명시한다. 숨겨진 심볼은 PLT를 경유하지 않는다.

- PLT 제거 + `.so`의 심볼 테이블 축소 → 로드 시간도 개선
- 부작용: 외부에 노출해야 하는 API 함수에 일일이 어노테이션 필요 → 적용 범위가 크면 작업량이 많음

#### (c) LTO (`-flto`)

컴파일 시 `.o` 대신 IR(중간 표현)을 생성하고, 링크 시점에 translation unit을 넘어서 인라인/최적화를 수행한다.

- PLT 제거뿐 아니라 cross-TU 인라인까지 가능 → `intl_nextchar_utf8`가 호출 지점에 인라인될 수 있음
- 코드 변경 없음
- 부작용: 빌드 시간이 크게 증가하고, 디버깅이 어려워짐. 대규모 C/C++ 프로젝트에서는 안정성 검증 필요

### 3.3 비교

| 방법 | PLT 제거 | 인라인 | 코드 변경 | 부작용 |
|------|---------|--------|----------|--------|
| 매크로/static inline 사용 | O | O | 호출부 수정 | 없음 |
| `-Wl,-Bsymbolic-functions` | O | X | 없음 | interpose 불가 |
| `-fvisibility=hidden` | O | X | API에 어노테이션 | 작업량 |
| `-flto` | O | O | 없음 | 빌드 시간 증가 |

## 4. 현재 CUBRID 빌드 상태

`CMakeLists.txt` 및 `cmake/` 이하에 `-fvisibility`, `-Bsymbolic`, `-flto`, `VISIBILITY` 관련 설정이 **전혀 존재하지 않는다.** 즉, 현재는 기본값(모든 심볼 노출, PLT 경유)으로 빌드되고 있다.

가장 간단한 방법은 `-Wl,-Bsymbolic-functions` 링커 플래그 추가이며, 코드 변경 없이 CMakeLists.txt에 한 줄이면 된다. CUBRID에서 `LD_PRELOAD`로 내부 함수를 교체하는 사용 사례가 없다면 부작용도 없다.

## 5. 정리

`intl_nextchar_utf8@plt`의 4.29% overhead는 함수 자체 로직과 무관한 **링크/동적 바인딩 메커니즘의 비용**이다. CHAR readval 병목(49.20%)의 근본 원인은 아니지만, PLT 오버헤드는 별도로 제거 가능한 저비용·고효과 개선 포인트이다.
