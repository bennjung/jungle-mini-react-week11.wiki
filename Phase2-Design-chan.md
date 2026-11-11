# Phase 2 설계안 — 찬 (chan95821)

> **읽는 순서:** 진행판 → 사용자 사례 → 함수 흐름 → 다음 결정.
> 설계 논의 중이다. **방향 결정과 세부 function flow 완성은 다르다.** 구현·테스트는 하지 않았다.

## 이번 설계의 완료 범위

**목표:** 사용자 행동을 주요 함수의 책임과 호출 관계로 끝까지 추적할 수 있는 function flow를 작성한다. 너무 얕아 구현자가 전체 흐름을 다시 설계해야 하거나, 세부 구현 선택 때문에 전체 연결이 늦어지는 것을 모두 피한다.

| 이번에 정할 것 | 구현 단계에서 구체화할 것 |
|---|---|
| 사용자 작성·사용 방식, 공개 API | 내부 변수·flag 이름 |
| 주요 함수의 책임과 입출력 의미 | 정확한 필드·타입 표현 |
| mount·update·Hook 호출 관계 | helper 세분화·반복문·자료구조 접근 코드 |
| 사용자에게 관찰되는 상태·화면 반영 순서 | 구체적인 예약 API |
| 정상·변경 없음·실패의 책임 경계 | 오류 문구·개별 예외 처리 코드 |

**완료 기준:** 시작·클릭·입력마다 어느 함수가 받고 무엇을 전달해 어떤 순서로 화면까지 반영하는지, 실패 시 어느 단계가 책임지는지 설명할 수 있다. 검증할 동작은 정하되 모든 테스트 구현을 선행 확정하지 않는다.

**기존 기록의 취급:** 앞서 논의한 microtask·실행 참조·slot 필드 등의 상세 선택은 근거 자료로 보존한다. 이미 확인한 개인 결정을 임의로 취소하지 않되, 이번 병합 설계의 필수 완료 항목은 관찰 가능한 동작·책임·순서이며 도구 수준의 구현 선택까지 모두 승인받는 작업으로 확대하지 않는다.

## 목표 변경: h() 우선, HTML 번역기는 후속

- **1차 목표:** `h()`로 VNode를 생성해 Component·State·Hook 및 기존 Diff·Patch 연결을 완성하고 검증한다.
- **후속 목표:** 여유가 생기면 HTML을 같은 VDOM 계약으로 변환하는 번역기를 추가한다. 기존 tagged template·event 표식 논의는 이 후속 목표의 검토 자료로 보존한다.
- **이유:** 핵심 실행 흐름을 먼저 완성하면서 HTML 친화적인 작성 경험이라는 차별화 가능성도 열어 둔다.
- **경계:** Hook·갱신·DOM 처리에서 화면이 `h()`와 HTML 중 어느 방식으로 작성됐는지에 의존하지 않도록 한다. 양쪽은 기존 VNode·VRoot와 event 정보 계약을 공유하는 방향이며, 새 범용 plugin 계층을 미리 추가하지 않는다.
- **아직 미결정:** `h()`의 props 분류·event 규칙, HTML 번역기의 실제 입출력·재사용 범위. children의 문자열·숫자는 h()가 Text VNode로 변환하고 Component의 원시 문자열·숫자 반환은 오류로 처리한다.

```mermaid
flowchart LR
    A["1차: h()"] --> C["공통 VNode·VRoot와 event 정보"]
    B["후속: HTML 번역기"] -.-> C
    C --> D["최초 render·Diff·Patch·event 연결"]
```

## 진행판

| 구간 | 상태 | 남은 핵심 |
|---|---|---|
| 사용자 작성·앱 시작 | 주요 방향 결정 | 정확한 타입·반환값 |
| h() → VDOM | **정규화·텍스트 변환·자식 직접 호출 결정** | props·event 계약 |
| HTML → VDOM 번역기 | **후속 목표** | tagged template·표식·검증·합성 세부 |
| 최초 DOM·event | **요소별 직접 연결만 사용** | event 데이터 계약·갱신 처리 경계 |
| Hook 공통 | 실행 문맥 방향 결정 | 현재 실행 인스턴스 연결·finally 해제; 검사 정책 미정 |
| useState·갱신 요청 | 주요 방향 결정 | slot·setter·즉시 저장·microtask 예약 결정; 정확한 타입·실패 정책 미정 |
| useMemo·useEffect | 정상 흐름 확인 | cleanup·기록·오류 세부는 후속 계약 |
| update·event 갱신 | event 갱신 책임·순서 결정 | 현재 VDOM 처리·실패 책임 경계 |
| 전체 function flow | **주요 흐름 대조·정리 수행** | 통합 문서의 책임표 참고; 상세 실패 정책·팀 승인 미완료 |

## 사용자 사례

**자식 호출 결정:** `Child(props)`로 직접 호출한다. 자식은 State·Hook 없는 순수 함수이므로 현재 요구는 반환된 VNode만으로 충족할 수 있다. `h(Component, props)`의 지연 실행 요청·resolve·Component 트리 보존은 도입하지 않는다. 실행 순서와 중간 타입을 추가 검증할 범위를 줄이기 위한 선택이다.

**검출 보완 제외:** 제안한 Hook 정적 분석 도구·사용자 코드 검사기는 이번 범위에서 제외한다. 자식에서 Hook을 호출하면 안 된다는 사용 제약은 유지하되 모든 위반을 자동 검출한다고 보장하지 않는다. 기존 runtime 검사의 구체 범위는 별도 논의하며 이 결정으로 전부 삭제하는 것은 아니다.

```js
// onClick은 설명용 표기다. count는 h()가 Text VNode로 변환한다.
function Child({ count, onIncrease }) {
  return h("button", { onClick: onIncrease }, count);
}

function App() {
  const [count, setCount] = useState(0);
  return h("main", {}, Child({ count, onIncrease: () => setCount(count + 1) }));
}

startApp(App, container);
```

**기대:** 최초 화면 표시 → click → State 변경 요청 → 자동 화면 갱신. 사용자는 `mount()`·`update()`를 직접 호출하지 않는다.

단일 VNode 반환은 아래 정규화 규칙으로 처리한다. count를 children으로 전달하면 h()가 Text VNode로 변환한다. `onClick` 표기 등 event 입력 계약은 미정이다.

## 정규화 결정: 구조 정리만 담당

Component 반환값과 `h()` children에 같은 정규화 규칙을 사용한다. 사용자는 단일 VNode·배열·조건부 빈 값을 반환할 수 있다. 기존 설계안에 나온 `normalizeChildren()`은 공통 처리 함수의 명칭 후보다.

| 입력 | 정규화 동작 |
|---|---|
| VNode | 그대로 사용 |
| 배열·중첩 배열 | 재귀적으로 펼쳐 각 원소 처리 |
| `null`·`undefined`·boolean | 제외 |
| 그 밖의 잘못된 객체·함수 등 | 오류 |
| 문자열·숫자 | **정규화에서 Text VNode로 변환하지 않음** |

**텍스트 변환 결정:** `h()`는 children으로 받은 문자열·숫자를 Text VNode로 변환해야 한다. 중첩 배열 안의 문자열·숫자도 구조 정리 후 같은 변환 대상이다. 정규화 함수는 구조 정리만 담당하고, 텍스트 생성 책임은 h()에 둔다. 사용자는 별도 text 생성 함수를 호출할 필요가 없다.

**Component 반환 결정:** Component는 VNode, 그 배열·중첩 배열, 조건부 빈 값을 반환할 수 있다. 원시 문자열·숫자를 직접 반환하면 오류로 처리하고, 반환 배열 안에 원시 문자열·숫자가 남아 있어도 오류로 처리한다. 텍스트는 h()의 children으로 전달한다. 구조 정리 규칙은 공유하지만 h() children은 텍스트 변환 단계를 거치며 Component 반환은 VNode·빈 값만 허용한다는 입력 계약 차이가 있다.

| 사용자 코드 | 처리 |
|---|---|
| `return h("p", {}, "안녕")` | 정상: h()가 Text VNode 생성 |
| `return [h("p", {}, 3)]` | 정상: h()가 숫자를 텍스트 자식으로 변환 |
| `return "안녕"` / `return 3` | 오류 |
| `return ["안녕", 3]` | 오류 |
| `return null` / `return []` | 표시할 노드 없음 |

예: `h("p", {}, "현재 값: ", 3)`은 문자열과 숫자를 텍스트 자식으로 변환해 `childNodes`에 Text VNode 두 개를 가진 요소 VNode를 만든다. 텍스트 입력을 HTML 태그로 해석하지 않으며, `0`도 누락하지 않는다. 인접 텍스트 병합 등 최적화 정책은 미결정이다.

```mermaid
flowchart LR
    A["h() children"] --> B["정규화: 배열 펼치기·빈 값 제외"]
    B --> C["h(): 문자열·숫자를 Text VNode로 변환"]
    C --> D["VNode만 담은 childNodes"]
    E["기존 VNode 자식"] -->|"그대로 유지"| D
```

## 결정과 이유

### 다음 제안: h()의 props 분류 — 미승인

**논의 구분:** 기존 VDOM의 attributes·properties와 event 함수 참조를 구분하는 것은 현재 계약에서 따라오는 처리이며, 대안을 선택할 충돌로 다루지 않는다. 아래의 구체 값 처리·지원 범위·오류 정책은 아직 미승인이다. 팀 병합 논의는 실제 충돌, 기존 결정에서 따라오는 처리, 새 정책이 필요한 미결정으로 나누며 모든 빈칸을 승인 질문으로 만들지 않는다.

`h(tagName, props, ...children)`의 props를 기존 VNode의 attributes·properties와 event 함수 정보로 분리한다. 기존 `src/vdom/create.ts`의 propertySchema는 INPUT(value/checked/indeterminate), TEXTAREA(value), SELECT(value), OPTION(selected)를 정의하므로 같은 태그별 분류를 재사용하는 방향이다. event field 이름은 아직 확정하지 않는다.

| 입력 | 제안한 분류 |
|---|---|
| 해당 태그의 기존 propertySchema에 있는 이름 | properties: 현재 입력·선택 상태 |
| 지원하는 event prop (예: onClick/onInput)과 함수 | event 정보: 문자열 변환 금지 |
| id/class/title/data-*/aria-* 등 일반 설정 | attributes |
| key | 기존 Phase 1처럼 attributes에 유지 |

일반 attribute의 문자열·숫자는 문자열 값으로 저장하고, HTML boolean attribute(예: disabled)는 true일 때 빈 문자열로 포함, false일 때 제외한다. aria-*와 data-*의 boolean은 이를 HTML boolean attribute와 혼동하지 않고 "true"/"false"로 표현한다. 미지원 객체·함수는 자동 문자열화하지 않고 오류로 처리하는 안을 제안한다. event 이름의 허용 목록·정규화와 style 객체 지원은 미정이다.

현재 applyProperties는 property 대입이 가능하지만, property가 다음 render에서 생략된 경우의 초기화는 자동 보장하지 않는다. 따라서 props 분류 확정이 controlled input 완성을 뜻하지 않는다. value/checked 등의 제어 해제·입력 DOM과 VDOM 비교 문제는 update 계약에서 별도 결정한다.

검증 후보: INPUT의 checked=false 및 value="" 보존, disabled=false 제외, aria-hidden=false는 문자열 "false", key 매칭 유지, event 함수가 attribute로 변환되지 않음. 오류 메시지·테스트 ID는 미확정이다.

| 결정 | 이유 |
|---|---|
| `startApp(App, container)` | 무엇을 어디에 표시하는지 명확히 함 |
| 최상위만 `FunctionComponent`, 자식은 일반 함수 | 현재 필요 없는 자식 인스턴스 관리 비용을 피함 |
| 1차는 h()로 VNode 생성 | HTML 해석 비용을 뒤로 미루고 Component·State·Hook 완성에 집중 |
| HTML 번역기는 후속 목표 | HTML 친화적 작성 경험을 이후 탐색하면서 공통 VDOM 코어 재사용 |
| 함수 참조는 VDOM에서 보존 | 작성 방식에 관계없이 실제 DOM event와 연결 |
| 최초 `renderChildren()`, 새 DOM event는 `renderNode()` | 기존 기능 재사용; 최초 Diff는 불필요 |
| `hooks` 유지, render마다 cursor 초기화 | 호출 순서별 기록 재사용 |

**후속 HTML 설계 이력:** `data-mini-react-event-marker`와 예약 attribute 검증은 HTML 번역기 검토 사항이다. 1차 `h()` 경로에는 HTML 파싱·event 임시 표식이 필요 없다. 후속에서도 기존 방법을 그대로 채택할지는 실제 번역 계약을 정하며 확인한다.

## 전체 흐름

**실선:** 결정된 주요 방향. **점선:** 계약·구현 경계 미정. App 내부의 Hook·자식 호출은 사용자 코드의 순서를 따른다.

```mermaid
flowchart TD
    A["startApp(App, container)"] --> B["FunctionComponent.mount()"]
    B --> H["실행 인스턴스 연결·cursor = 0"]
    H --> C["App 실행: Hook·자식·h()"]
    C --> R["finally: 실행 인스턴스 해제"]
    R --> D["Component의 화면 표현 결과"]
    D --> G["구조 정규화 → 기존 VNode·VRoot와 event 정보"]
    G --> I["renderChildren → renderNode"]
    I --> J["최초 DOM·event 연결"]
    J --> K["실행 대상 effect 동기 처리\ncleanup·오류 정책 일부 미정"]
    J --> L["사용자 event → handler → setter"]
    L --> S["State 즉시 저장·갱신 한 번 예약"]
    K -->|"setter 호출 시"| S
    S -. "현재 동기 실행 종료 후" .-> M["microtask → update"]
    M --> U["실행 인스턴스 연결·cursor = 0\nApp 재실행 후 finally 해제"]
    U --> N["다음 VDOM → Diff·필요한 Patch"]
    N --> V["event 별도 갱신\n현재 VDOM 처리 세부 미정"]
    V --> K
```

### 최초 표시 함수 트리

```text
startApp(App, container)
├─ FunctionComponent 준비                  생성자 계약 미정
└─ mount()
   ├─ 실행 인스턴스 연결·cursor 초기화       mount: 기록 생성
   ├─ try: App 실행                         사용자 코드의 순서를 따름
   │  └─ Hook·자식·h() 호출 → VNode 생성
   ├─ finally: 실행 인스턴스 해제
   ├─ [구조 정규화 후 VRoot로 연결]        정확한 함수 분리는 구현 단계
   ├─ renderChildren(root, container)
   │  └─ renderNode(vnode)                  새 DOM에 event 연결
   ├─ [현재 VDOM 보관]                     세부 계약 미정
   └─ [필요한 effect 동기 처리]             등록·실행 분리; cleanup 세부 미정
```

## 사용자 흐름별 function flow — 호출 경계 제안

`startApp`, `mount`, `update`와 기존 Phase 1 함수 외의 새 이름은 제안이다. 대괄호는 별도 함수로 분리하기로 정하지 않은 책임이다. 사용자 함수 호출과 비동기 예약은 구분한다.

### 1. 앱을 시작하고 최초 화면 보기

```mermaid
flowchart TD
    A["사용자: startApp(App, container)"] --> B["인스턴스 준비 → mount"]
    B --> C["실행 대상 연결·cursor 초기화"]
    C --> D["App 실행: Hook·자식·h()"]
    D --> E["finally: 실행 대상 해제"]
    E --> G["구조 정규화 → VNode 결과를 VRoot로 연결"]
    G --> H["renderChildren → renderNode"]
    H --> I["실제 DOM 생성·event 연결"]
    I --> J["현재 VDOM 보관"]
    J --> K["실행 대상 effect 처리"]
```

```text
startApp(App, container)
├─ new FunctionComponent(...)            생성자 계약 미정
└─ mount()
   ├─ 실행 인스턴스 연결·cursor = 0        mount: 기록 생성 목적
   ├─ try: App()                         사용자 Component 실행
   │  ├─ useState(...)                   초기값·setter 기록
   │  ├─ useMemo(...)                    계산 결과·의존성 기록
   │  ├─ useEffect(...)                  반영 후 실행 후보 등록만
   │  └─ Child(props) / h()              사용자 코드에 따라 호출
   ├─ finally: 실행 인스턴스 해제
   ├─ [구조 정규화 후 VRoot로 연결]       h() 텍스트 변환 결정; event 필드 후속
   ├─ renderChildren(root, container)
   │  └─ renderNode(vnode)               새 DOM 생성·event 연결
   ├─ [현재 VDOM 보관]
   └─ [이번 반영의 effect 처리]           DOM 반영 성공 후 동기 실행
      └─ [실행할 작업·cleanup 처리]       기록·세부 순서·오류 정책 미정
```

### 2. 클릭·입력으로 State 변경 요청

```mermaid
flowchart TD
    A["사용자 click·입력"] --> B["사용자 handler"]
    B --> C["setter: closure로 slot 확인"]
    C --> D{"값 또는 updater?"}
    D -->|"값"| E["전달된 값 사용"]
    D -->|"updater"| F["현재 slot 값으로 계산"]
    E --> G["State 즉시 저장"]
    F --> G
    G --> H{"update 예약됨?"}
    H -->|"예"| I["추가 예약 없이 반환"]
    H -->|"아니오"| J["microtask 예약 후 반환"]
```

```text
브라우저 event
└─ 사용자 handler(event)
   └─ useState가 반환한 setter(next)
      ├─ [기억한 slot 조회]
      ├─ 값이면 새 값 사용 / 함수면 이전 slot 값으로 updater 실행
      ├─ slot에 즉시 저장
      └─ scheduleUpdate(owner)           새 함수 이름 제안
         ├─ 이미 예약됨 → 추가 예약 없이 종료
         └─ 미예약 → microtask 등록
```

setter 실행 중 update를 직접 실행하지 않는다. updater가 오류를 던질 때의 정책, 같은 값 생략, render 중 setter 처리는 미결정이다.

### 3. 예약된 갱신으로 다음 화면 보기

```mermaid
flowchart TD
    A["현재 동기 실행 종료"] -.-> B["예약된 microtask"]
    B -. "예약 상태 해제 시점 제안" .-> C["update"]
    C --> D["실행 대상 연결·cursor 초기화"]
    D --> E["App 재실행: 기존 Hook 기록 사용"]
    E --> F["finally: 실행 대상 해제"]
    F --> G["구조 정규화 → 새 VNode·VRoot"]
    G --> H["diff: 이전·다음 VDOM"]
    H --> I{"DOM 변경 명령?"}
    I -->|"있음"| J["applyPatch: 필요한 DOM만 변경"]
    I -->|"없음"| K["DOM 데이터 Patch 생략"]
    J --> L["event 별도 갱신·현재 VDOM 처리"]
    K --> L
    L --> M["의존성에 따른 effect 처리"]
```

위 분기는 DOM 데이터 변경을 설명한다. 기존 Diff 계약은 유지하고 update가 event 갱신을 별도로 조율한다. 현재 VDOM을 변경 없음에서 어떻게 유지할지는 미정이다.

```text
예약된 microtask
├─ [예약 상태 해제]                      재예약 허용 시점 제안
└─ update()
   ├─ 실행 인스턴스 연결·cursor = 0        update: 기존 기록 사용 목적
   ├─ try: App()
   │  ├─ useState(...)                   현재 값·기존 setter 반환
   │  ├─ useMemo(...)                    의존성 비교 → 재사용 또는 재계산
   │  ├─ useEffect(...)                  의존성에 따른 실행 후보 등록
   │  └─ Child(props) / h()              사용자 작성 순서대로 호출
   ├─ finally: 실행 인스턴스 해제
   ├─ [구조 정규화 후 새 VRoot로 연결]     텍스트 입력·함수 경계 미정
   ├─ diff(이전 VDOM, 다음 VDOM)
   ├─ DOM 변경 명령 있음 → applyPatch(...)
   │  └─ insert/replace → renderNode(...)
   ├─ [event 연결 갱신]                   update가 DOM 반영과 별도로 조율
   ├─ [현재 VDOM 처리]                    변경 없음의 유지 규칙 미정
   └─ [이번 반영의 effect 처리]           의존성 기준 실행; cleanup 세부 미정
```

event 변경은 기존 Diff 명령에 넣지 않고 별도로 갱신한다. update가 새 화면 계산 → 필요한 DOM Patch → event 갱신 → effect 실행의 순서를 조율한다. DOM 변경 없음에서도 event 갱신·effect 판단은 생략하지 않는다. 담당 함수의 이름·저장 방식·비교 구현은 미정이다.

### 4. effect에서 다음 변경 요청

```mermaid
sequenceDiagram
    participant F as 프레임워크 effect 처리
    participant E as 사용자 effect
    participant S as setter
    participant M as microtask
    F->>E: 실행 대상 effect 호출
    E->>S: State 변경 요청
    S->>S: slot 즉시 저장
    S->>M: update 예약 또는 기존 예약 사용
    S-->>E: 반환
    E-->>F: 동기 실행 종료
    Note over F,M: 현재 동기 effect 처리 구간이 끝난 뒤
    M->>F: update 시작
```

effect가 시작한 비동기 작업 완료까지 기다리는 흐름은 아니다. 예외 발생 시 남은 effect 처리 정책은 미정이다.

```text
[이번 반영의 effect 처리]
├─ 실행 대상 effect와 cleanup 처리       정확한 순서·실패 정책 미정
│  └─ 사용자 effect가 setter 호출 가능
│     └─ State 즉시 저장 → scheduleUpdate(owner)
└─ 현재 동기 처리 구간 종료
   ··· 이후 microtask → update()          3번 흐름으로 연결
```

위 트리의 세 Hook 나열 순서는 설명용이다. 실제로는 App의 작성 순서대로 cursor를 사용한다. useState·useMemo의 정상 기록 흐름과 effect 등록·실행 분리 방향을 반영했으며, 모든 오류 분기와 기록 타입까지 확정한 것은 아니다.

### useState 내부 flow — 결정된 정상 흐름과 미결정 검사

```mermaid
flowchart TD
    A["useState(initialValue)"] --> B["실행 인스턴스·cursor로 slot 확인"]
    B --> C{"mount 또는 update?"}
    C -->|"mount"| D["초기값·setter 생성"]
    D --> E["setter가 slot·소유 인스턴스 기억"]
    C -->|"update"| F["기존 값·같은 setter 사용"]
    E --> G["값·setter 반환"]
    F --> G
```

```text
useState(initialValue)
├─ 현재 실행 인스턴스 참조로 소유자 확인   대상 부재 오류 정책 세부 미정
├─ cursor 위치 확인 후 다음 위치로 증가
├─ mount → 해당 위치에 값과 setter 생성
│  └─ setter는 slot과 소유 Component를 closure로 기억
├─ update → 기존 위치의 기록 사용
└─ [현재 값, 같은 setter] 반환

setter(next)
├─ 값이면 next 사용 / 함수면 next(slot의 현재 값) 계산
├─ 계산한 값을 slot에 즉시 저장
└─ [갱신 예약]                            scheduleUpdate 명칭은 제안
```

이 트리는 결정된 정상 흐름을 연결한 것이다. kind·개수 검사, 같은 값 생략, 함수 초기값, updater 예외 및 render 중 setter 정책은 미정이므로 useState 전체 계약 완료로 표시하지 않는다.

### useMemo 정상 흐름 — 방향 확인

```mermaid
flowchart TD
    A["useMemo(calculate, deps)"] --> B["실행 인스턴스·cursor로 slot 확인"]
    B --> C{"mount?"}
    C -->|"예"| F["calculate 실행"]
    C -->|"아니오"| D["이전 deps와 이번 deps 비교"]
    D --> E{"길이·각 값이 같음?"}
    E -->|"예"| H["기존 결과 반환"]
    E -->|"아니오"| F
    F --> G["성공 후 결과·deps 기록"]
    G --> I["새 결과 반환"]
```

Component 실행 중 자신의 slot을 찾아 mount에서는 계산 결과와 의존성을 기록하고, update에서는 의존성 길이와 각 값의 `Object.is`를 비교해 같으면 기록된 결과를 반환하고 다르면 계산·기록을 갱신한다. 비교 기준은 팀 통합 요구이며 이 호출 경계와 저장 내용은 설계 제안이다. 실행 후 계산 결과가 준비되기 전 기존 cache를 덮어쓰지 않는 안을 제안한다. 의존성 생략 호출과 cache 폐기 정책은 필수 범위가 아니므로 여기서 추가하지 않는다.

```text
useMemo(calculate, dependencies)
├─ 현재 실행 인스턴스·cursor로 slot 확인
├─ mount → calculate() → 결과·의존성 기록 → 결과 반환
└─ update
   ├─ 이전 의존성과 이번 의존성 비교
   ├─ 같음 → 이전 계산 결과 반환
   └─ 다름 → calculate() → 기록 갱신 → 새 결과 반환
```

**비교 대상과 실행 순서:** useMemo는 useState의 저장소를 직접 비교하지 않고 이전에 기록한 의존성 원소와 이번 호출에 전달된 원소를 비교한다. event에서 setter가 slot을 즉시 바꾼 뒤 예약된 update가 App을 실행하면, 앞선 useState 호출이 최신 값을 반환하고 이후 useMemo의 의존성에 그 값이 들어간다. useMemo 이후 event·effect에서 State가 다시 바뀌면 다음 update에서 비교한다. 동기 Component 실행 도중 다른 click·timer callback이 끼어드는 것은 아니지만 사용자 코드가 render 중 setter를 직접 호출하는 경우는 별도 미결정 정책이며 현재 흐름이 이를 해결한다고 간주하지 않는다. memo 계산 함수는 순수해야 한다는 통합 요구를 따른다.

### useEffect: 등록과 실행 분리 — 방향 확인

```mermaid
flowchart TD
    A["App 안에서 useEffect 호출"] --> B["실행 인스턴스·cursor로 slot 확인"]
    B --> C{"최초·deps 생략·deps 변경?"}
    C -->|"예"| D["이번 작업을 실행 후보로 등록"]
    C -->|"아니오"| E["이번 실행 생략"]
    D --> F["App 종료 → DOM 반영 성공"]
    F --> G["실행 대상 effect 처리"]
    G --> H["이전 cleanup → 새 effect"]
    H --> I["반환된 cleanup 보관"]
    H -->|"setter 호출 시"| J["State 저장·다음 update 예약"]
```

각 effect의 cleanup이 자신의 새 실행보다 먼저라는 요구를 표현한다. 여러 effect 사이의 cleanup 배치 순서는 아직 미승인이다.

App 실행 중 useEffect는 cursor로 자기 slot을 찾아 이번 작업 함수와 의존성을 기록하고 실행 필요성을 판단한다. 사용자 작업 함수 자체는 이때 실행하지 않고, DOM 반영 성공 후에 실행한다. 재실행 대상에 이전 cleanup이 있으면 cleanup 후 새 작업을 실행하고 반환된 cleanup을 기억한다. deps 생략은 매 반영, 빈 배열은 최초 한 번, 값 배열은 최초 및 값 변경 시 실행한다. 여러 effect 사이의 cleanup·작업 순서, 마지막 실행 의존성과 이번 render 후보의 구체 기록 방식, 반영 실패·effect 예외 처리는 아직 미정이다.

```text
App() 안의 useEffect(effect, dependencies)
├─ 현재 실행 인스턴스·cursor로 slot 확인
├─ 최초/의존성 생략/의존성 변경 → 실행 후보 등록
└─ 의존성 동일 → 이번 실행 생략

DOM 반영 성공 후 [effect 처리]
├─ 실행 대상의 이전 cleanup → 새 effect 실행
├─ 반환한 cleanup을 다음 실행을 위해 보관
└─ effect의 setter → 즉시 State 저장·다음 update 예약
```

각 effect의 이전 cleanup이 새 실행보다 먼저라는 것은 필수 동작이다. 여러 effect 사이에서 개별 cleanup·실행을 묶을지 전체 cleanup 후 실행할지는 아래 미승인 제안과 구분한다. 기록 방식과 실패 시점의 분기는 아직 미완성이다.

**React semantics와 범위:** 기본 의존성 동작은 팀 통합 요구와 React useEffect를 따른다. 여기서 반영은 commit 기준이며 DOM mutation 발생이나 browser paint 완료를 필수로 뜻하지 않는다. React 개발용 Strict Mode의 추가 setup·cleanup은 채택하지 않았고 unmount cleanup은 선택 범위다. 참고: https://react.dev/reference/react/useEffect

**cleanup 기록 제안 — 미승인:** 각 effect slot에 마지막 성공 실행 의존성, 이전 cleanup, 이번 render의 실행 후보를 구분해 기록한다. DOM 반영 성공 후 실행 대상 slot마다 이전 cleanup → 새 effect → 반환된 cleanup 저장 순으로 처리하는 안을 제안한다. 여러 effect가 있으면 호출 순서대로 이 묶음을 처리한다. 의존성이 같으면 cleanup과 effect 모두 생략한다. 이 순서는 React 전체 effect 처리 순서를 그대로 복제한다고 주장하지 않으며 오류 중단·재시도 정책은 미정이다.

**React semantic 확인:** [공식 useEffect 문서](https://react.dev/reference/react/useEffect)에 따르면 render 중 선언하고 commit 후 setup을 실행하며 변경된 의존성에 대해 이전 값의 cleanup 후 새 값의 setup을 수행하고 비교는 Object.is다. 이번 제안은 이 핵심 의미를 따른다. 그러나 DOM commit 완료는 browser paint 완료와 다르다. React는 interaction 여부 등에 따라 paint와 effect의 순서가 달라질 수 있어 DOM 반영 직후 동기 effect 처리가 전체 React scheduling과 같다고 할 수 없다. unmount cleanup은 이번 통합본에서 선택이고 Strict Mode 추가 실행과 concurrent rendering은 현재 설계에 포함하지 않는다. 전체 semantic 호환으로 표현하지 않는다.

## Hook 공통: 실행 문맥 연결 결정

**사용 사례:** 사용자가 `useState(0)`만 호출해도 어느 Component의 기록인지 프레임워크가 알아야 한다.

**결정:** 독립적인 `useState(0)` 사용자 문법을 유지하는 1번 방식을 선택했다. 프레임워크 모듈 내부의 참조 하나에 App 실행 중인 인스턴스를 연결하고, 정상 종료·오류 모두 `finally`로 해제한다. 아래의 구체 연결 제안 중 참조를 연결·해제하고 Hook이 이를 사용하는 방향은 승인됐다. 참조 명칭과 대상 부재·중첩 실행 등 오류 정책은 아직 미정이다.

**구체 연결 제안 — 미승인:** 프레임워크 모듈 내부에 `currentComponent`라는 참조 하나를 두고, `mount()`·`update()`에서 사용자 Component 호출 직전에 `this`를 연결한다. Component 호출을 감싼 `try/finally`에서 실행 종료 시 참조를 `null`로 해제한다. `useState` 등 Hook은 이 참조의 `hooks`·cursor를 사용하고 참조가 없으면 오류로 중단한다. 이는 새 명칭 제안이며 여러 소유자 stack이나 공개 API는 추가하지 않는다. 중첩 Component render와 자식 Hook 오용의 처리 정책은 별도 미결정이다. setter는 이 참조를 나중에 조회하지 않고 생성 시 기억한 소유 Component와 slot을 사용한다.

**연결 대안 비교 이력:** (A) 모듈 내부 실행 참조를 선택했다. `useState(0)` 사용자 문법을 유지하지만 임시 공유 상태의 연결·해제가 필요하다. (B) 인스턴스에 연결한 Hook을 App 인자로 제공하거나 (C) `owner.useState(0)`로 소유자를 명시하는 안은 사용자 계약을 바꾸므로 채택하지 않았다. 인자 없는 독립 `useState()`가 호출자 인스턴스를 JavaScript에서 자동 전달받는 것은 아니다.

**제약의 의미:** 이번 과제에서 Hook 소유자는 최상위 Component 하나다. 여러 Component 중 소유자를 고르는 것이 현재 요구는 아니다. 실행 대상 연결은 앞서 선택한 특정 전역 루트와의 의존 분리 및 실행 구간 제한을 위한 설계 후보이며, 최상위 전용 제약 자체가 이 구조를 강제하지 않는다. 과제에서 이 제약을 둔 의도는 원문에 명시돼 있지 않다.

**mount/update와 Hook 연결 결정:** `mount()`는 Hook 기록 생성, `update()`는 기존 기록 재사용이라는 실행 목적을 정한다. 두 경로 모두 같은 최상위 Component를 실행하고, 사용자 코드가 호출한 Hook은 해당 실행 목적에 맞게 동작한다. cursor는 두 경로에서 호출 순서를 찾는 데 사용한다. 생성·재사용 모드의 표현 및 전달 방법, 공유 함수 분리와 오류 정책은 아직 미결정이다. `useMemo` 재계산이나 `useEffect` 재실행까지 생략한다는 의미는 아니다.

```mermaid
flowchart LR
    A["소유 Component 연결"] --> B["cursor = 0"]
    B --> C["App 실행·Hook 기록 사용"]
    C --> D["정상 종료 또는 오류"]
    D --> E["finally: 소유 대상 해제"]
```

**한계:** 같은 종류·개수의 조건부 Hook이나 직접 호출한 자식의 Hook 오용은 이 방식만으로 검출하지 못한다. setter는 closure로 연결하기로 결정했으며 보완용 정적 분석 도입은 이번 범위에서 제외했다.

## 이후 결정 순서

### State 변경 적용 시점 — 즉시 저장 결정

**사용 사례:** `setCount(5); setCount(prev => prev + 1)`을 순서대로 처리하면 최종 State는 6이어야 한다. State 기록의 변경 시점과 실제 DOM 갱신 시점은 별개다.

| 대안 | 첫 setter | 다음 setter | render 전 처리 |
|---|---|---|---|
| 즉시 저장 | slot에 5 저장 | slot의 5를 읽어 6 저장 | 최종 slot 값 사용 |
| 요청 후 적용 | 값 5 요청 저장 | updater 함수 저장 | 요청을 순서대로 적용해 6 계산 |

**결정:** setter에서 값 또는 함수형 updater를 처리해 slot에 즉시 저장한다. 함수형 updater에는 처리 시점의 slot 값을 전달한다. 별도 State 변경 queue는 추가하지 않는다. B안은 비교 이력일 뿐 채택하지 않는다. update는 microtask로 예약하기로 결정했으며 render 중 setter 정책과 실패 처리는 미정이다.

**제안 원칙:** 현 요구를 충족하는 가장 단순한 안을 먼저 추천하고, 그 안으로 부족한 근거가 있을 때만 대안을 제시한다. 필요성이 확인되지 않은 queue 방식을 동등한 선택지로 제시해 선택 부담을 늘리지 않는다.

**사용자 코드의 값:** `const [count] = useState(0)`으로 읽은 이번 실행의 `count`는 slot이 바뀌어도 자동 변경되지 않는다. 즉시 저장안에서도 setter 뒤 같은 handler의 `count`를 읽으면 그 render에서 받은 값이다. 함수형 updater는 변경을 처리할 때의 slot 값을 사용한다.

### update 실행 시점 — microtask 예약 결정

**갱신 범위 확인:** State 변경 후 최상위 Component를 다시 실행하고 그 실행에서 호출되는 자식도 실행한다. 새 VDOM을 이전 VDOM과 비교해 실제 DOM은 변경된 부분만 반영한다. Component 재실행과 실제 DOM 전체 재생성은 다르며 자식별 독립 갱신은 이번 설계에 포함하지 않았다.

setter는 State를 즉시 저장하고, 아직 갱신이 예약되지 않았을 때만 microtask로 내부 `update()`를 예약하는 방향을 결정했다. 같은 예약이 실행되기 전 추가 setter는 값만 반영하고 이미 예약된 갱신을 사용한다. 별도 State 요청 queue는 만들지 않는다. 예약 실행 시 flag를 해제한 뒤 update를 시작해 effect의 setter는 다음 갱신을 예약할 수 있게 하는 구체 절차는 제안이며 아직 별도 확정하지 않았다.

**effect 실행 구간 결정:** 현재 commit에서 실행할 effect는 하나의 동기 처리 구간에서 순서대로 처리한다. 그 안에서 setter가 요청한 update는 현재 동기 effect 처리가 끝난 후 microtask에서 실행된다. effect가 시작한 fetch·timer 등 비동기 작업의 완료까지 기다린다는 뜻은 아니다. cleanup 세부 순서와 effect 오류 처리 정책은 미정이다.

이유는 effect 실행 도중 setter가 중첩 update를 시작하지 않게 하기 위해서다. 추가로 같은 예약이 실행되기 전의 여러 변경을 한 render로 합칠 수 있으므로 선택 과제인 batching도 포함하는 결정이다. 단순히 '같은 event이면 항상 한 번' 또는 '한 task 안의 모든 microtask까지 한 번'을 보장하는 계약은 아니다. DOM은 setter 직후가 아니라 예약된 update 이후 바뀌며 비동기 오류 처리 및 무한 반복 정책은 미정이다.

### useState 기록과 setter — 연결 방식 결정

mount 중 각 State slot에 현재 값과 setter를 만들고, setter가 그 slot 및 소유 Component를 closure로 기억하는 방식으로 결정했다. update에서는 같은 slot의 현재 값과 동일한 setter를 반환한다. closure는 render 종료 후에도 참조가 유지되는 동안 살아 있어 event나 effect에서 setter를 사용할 수 있다. setter에서 즉시 값을 계산·저장하고 update는 microtask로 예약한다. slot의 필드 이름·타입과 오류 정책은 미정이다.

예: 두 `useState`의 setter는 각자의 slot을 변경하고 다른 slot은 보존해야 한다. `setCount(prev => prev + 1)`의 prev는 해당 변경을 처리할 때의 이전 State다. 연속 updater의 적용 방식과 시점은 갱신 정책과 함께 정한다.

1. **Hook 공통:** 실행 문맥 → 종류·개수 검사·오류 정책.
2. **useState:** 기록·setter·함수형 updater → 갱신 시점.
3. **useMemo / useEffect:** 의존성·재사용·실행·cleanup.
4. **update:** event 갱신·변경 없음·현재 VDOM·실패 처리.
5. **h() 보완:** props 분류·children·Component 반환형. HTML 번역기는 후속.
6. **최종 검토:** 함수별 입출력·분기·보존 조건·검증 기준.

### 병렬 분석의 미결정 쟁점

| 쟁점 | 대안·확인할 점 |
|---|---|
| 갱신 시점 | microtask 예약 결정; 예약 flag 해제·실패 시 세부 처리 미정 |
| 예약 attribute 검증 | 파싱 전 검증 결정 vs 파싱 후 DOM 검사 제안 |
| 변경 없음의 현재 VDOM | 기존 VDOM 유지 요구와 최신 handler 관리 연결 |
| event 갱신 | update가 별도 갱신 조율로 결정; DOM 반영 후 effect 전 완료 |

배열의 구조 정규화는 선택했고 raw HTML·lazy initializer·같은 값 생략·unmount cleanup은 지원 여부 미정이다. 보완용 정적 분석은 이번 범위에서 제외했다. Batching은 예약된 update 실행 전의 여러 변경을 합치는 방향을 선택했다. 팀 통합본의 필수 동작을 선택 사항으로 바꾸는 것은 아니다.

---

<details>
<summary>기존 초안·HTML 후속 검토·논의 이력 펼치기</summary>

> 이하의 과거 제안과 당시 미결정 문구는 결정 이유를 보존하기 위한 기록이다. HTML·tagged template·표식 설계는 후속 검토 자료로 옮겼으며 1차 h() 흐름에 적용하지 않는다. 현재 상태는 위 진행판과 결정 요약을 기준으로 읽는다.

> 상태: **초안**  
> Phase 1 기준 담당: Diff 모듈(매칭·변경 계산·이동), 앱 흐름 통합

## 1. 설계 목표와 범위

- Phase 2의 State 변경을 기존 Diff/Patch 흐름과 어떻게 연결할지 설계한다.
- Hook slot과 Hook 배열 크기 검사를 Diff/Patch 경계에서 어떻게 보장할지 정리한다.
- 초안 메모:
  - Phase 2에서 Diff가 입력받는 이전·다음 VDOM의 생성 시점
  - State 변경 → Render → Diff → Patch에서 Diff의 책임 범위
  - 컴포넌트 identity/key가 Diff 매칭에 미치는 영향

## 2. 제안 구조

- 초안 메모:
  - 컴포넌트 Render 결과를 VDOM으로 변환하는 경계
  - Diff 호출 전후의 VDOM `dom` 참조 연결 방식
  - State 변경이 여러 번 발생했을 때 Diff를 언제 한 번 실행할지
  - Hook 순서 검사와 Diff 재귀의 관계

## 3. 공통 제약 — Hook slot

- `FunctionComponent`는 Hook 호출 기록을 담는 `hooks` 저장소를 가진다.
- `useState`, `useEffect`, `useMemo` 호출 하나가 slot 하나를 차지한다.
- 렌더링 시작 시 cursor는 0부터 시작하고, Hook 호출 순서대로 slot을 읽는다.
- 첫 렌더링에서 slot이 없으면 초기값으로 생성한다.
- 이후 렌더링에서는 기존 slot을 재사용하며, 같은 순서를 유지해야 한다.
- `useState` slot은 현재 값, setter, 업데이트 queue를 가진다.
- `useEffect` slot은 의존성, cleanup, 실행 정보를 가진다.
- `useMemo` slot은 의존성, 이전 계산 결과를 가진다.
- setter는 특정 Hook slot에 귀속되며 다른 slot이나 다른 컴포넌트 인스턴스와 공유하지 않는다.

## 4. 공통 제약 — Hook 배열 크기 검사

- 첫 렌더링에서는 cursor가 가리키는 slot이 없으면 새로 만든다.
- 업데이트 렌더링에서 slot이 없으면 “이전 렌더보다 Hook이 많다”는 오류를 낸다.
- 컴포넌트 렌더링이 끝난 뒤 `cursor !== hooks.length`이면 “Hook이 줄었다”는 오류를 낸다.
- 같은 위치의 Hook 종류(kind)가 다르면 Hook 순서 변경 오류를 낸다.
- 조건문·반복문·early return으로 Hook 개수나 순서가 바뀌면 허용하지 않는다.

## 5. 다른 모듈과의 연결

- [Phase 2 설계안 — 승수](Phase2-Design-bennjung): 초기화·Snapshot과 VDOM 생성 경계
- [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc): Patch, orderChanges와 State 갱신 순서
- [Phase 2 설계안 — 레이아웃](Phase2-Design-layout)
- [Phase 2 설계안 — 메인 페이지](Phase2-Design-main-page)

## 6. 열린 질문

- 컴포넌트 Render 결과가 VNode 배열일 때 Diff 루트는 어떻게 표현하는가?
- State 변경이 여러 번 발생하면 Diff를 한 번만 실행할 것인가?
- Hook 순서 검사를 Diff 진입점에서 할 것인가, `FunctionComponent.update()`에서 할 것인가?
- 컴포넌트 identity/key를 Diff 매칭에 어떻게 반영할 것인가?

## 7. 체크리스트

- [ ] Hook slot 제약을 설계에 반영했다.
- [ ] Hook 배열 크기 검사 시점과 오류를 정했다.
- [ ] State 변경 → Render → Diff → Patch 흐름을 정리했다.
- [ ] 다른 모듈과의 경계와 열린 질문을 정리했다.

## 8. 통합 요구사항 기반 설계 논의 기록

> 이 절은 논의 중인 내용을 기록한다. 기존 초안이나 미결정 사항을 합의된 설계로 간주하지 않는다.

### 현재 결정 요약

- `startApp(App, container)`로 최상위 Component와 표시 위치를 지정하며, `mount()`와 `update()`는 프레임워크 내부에서 호출한다. 정확한 타입과 반환값은 미정이다.
- Component는 tagged template로 화면을 표현하고 자식 Component 또는 다른 tagged template 결과를 조합한다. 텍스트 위치의 일반 문자열은 HTML이 아닌 텍스트로 표시한다.
- 시작 태그에서 `${{ onclick: handler }}` 형태로 event 함수 참조를 전달한다. `data-mini-react-event-marker`는 변환 중 요소와 event 정보를 연결하며 최종 DOM에 남기지 않는다. 사용자가 전용 attribute를 작성하면 표식 삽입·HTML 파싱 전에 오류로 중단한다.
- 최초 표시에서 기존 `renderChildren()`을 사용한다. 새 DOM 생성 시 기존 `renderNode()`가 VNode의 event 함수를 연결하도록 확장한다. State 변경 후에는 VDOM 비교와 변경 부분 반영을 사용한다.
- event 표식과 함수 대응 정보의 구체 구조, 자식 합성과 충돌 검증 방식, `createSnapshot()`의 인자, VNode 필드, Hook 및 `update()`의 세부 flow는 미정이다.

이하의 초기 구상과 검토 과정은 결정 이유를 보존하기 위한 기록이다. 과거 구상이 현재 결정과 다르면 위 요약 및 명시된 후속 결정을 따른다.

### 논의 범위와 관점

- **목표:** Phase 2 전체의 function flow를 완성할 수 있는 수준까지 설계한다. 최초 화면 표시, Component 조합, 세 Hook, State 변경과 Phase 1 Diff·Patch 연결을 포함한다.
- **출발점:** Phase 2 완성 후 프레임워크 사용자가 Component와 Hook으로 화면을 작성하고 사용하는 흐름을 먼저 살펴본다. 그 흐름을 뒷받침하는 내부 function flow를 논의한다.
- **이유:** 내부 함수부터 결정하기보다 프레임워크 사용자에게 제공할 경험을 기준으로 필요한 책임과 연결을 파악하기 위해서다.
- **데모 페이지:** function flow는 프레임워크 중심으로 작성하고, 특정 데모 페이지는 요구사항 확인을 위한 예시로 다룬다. 페이지 주제와 구성은 미정이다.

### Component의 화면 표현 방향

- **사용자 제안:** Component 함수가 HTML 문자열을 반환하고, State 값은 template literal로 표현한다.
- **이유:** Phase 1의 Diff·Patch뿐 아니라 HTML에서 VDOM을 만드는 기존 경로도 재활용할 수 있다는 판단이다.
- **확인한 기존 경로:** `src/vdom/create.ts`의 `parseHTML(html)`은 HTML 문자열을 임시 DOM으로 만들고, `createSnapshot(parsedRoot)`은 임시 DOM에서 `VRoot`를 만든다. 두 함수는 별도로 호출되며 `createSnapshot()`이 `parseHTML()`을 내부에서 호출하지 않는다.
- **당시 영향·열린 질문:** Component의 반환값과 기존 VDOM의 연결, 자식 Component 조합, 사용자 입력과 event 전달 방식을 검토했다. 이후 결정은 아래에 기록한다.

### DOM에서 시작되는 변경 요청

- **사용자 문제 제기:** Component가 반환한 HTML을 DOM으로 변환한 뒤 VDOM으로 옮기는 과정에서, 현재 변환 로직이 포함하지 않는 JavaScript event 처리도 번역할 수 있도록 확장이 필요하다.
- **현재 확인:** `createSnapshot()`은 DOM의 요소·텍스트·attribute·일부 property를 VDOM 데이터로 읽는다. 어떤 event에서 어떤 JavaScript 동작을 실행할지는 이 함수가 연결하지 않는다.
- **확인할 경계:** HTML 문자열 및 이를 파싱한 임시 DOM에서 event와 사용자가 작성한 JavaScript 동작의 연결 정보를 어떻게 표현하고 확보할지, 이를 VDOM과 실제 DOM까지 어떻게 전달할지.
- **당시 열린 질문:** event 작성 문법, 함수 연결 방식, VDOM 표현과 실제 DOM 연결·갱신·제거 방식. 이후 결정 및 미결정 항목은 아래에 기록한다.
- **사용자 구상:** HTML의 `onclick` 안에 실행할 함수 이름을 적는 방식. Component 지역 변수나 `props`로 전달된 함수는 HTML의 문자열에 이름이 적혔다는 이유만으로 event 발생 시 자동 연결되지 않으므로, 함수 참조를 어떻게 찾을지 논의가 필요하다.
- **추가 질문:** decorator를 event 연결에 활용할 수 있는지 검토한다. decorator가 함수 등록을 도울 수는 있지만 HTML의 이름과 함수 참조를 연결하는 방식은 별도로 필요하다. 어떤 decorator를 의도했는지와 적용 여부는 미결정이다.
- **브라우저 기본 동작:** inline `onclick` attribute는 문자열이지만 브라우저가 그 내용을 event handler 코드로 처리한다. 이름은 handler가 접근 가능한 범위에서 찾으며, HTML 문자열을 만든 Component의 지역 변수나 `props`를 자동으로 캡처하지 않는다. CSP에 따라 inline handler가 차단될 수 있다. 따라서 attribute 전달만으로 Component 지역 함수를 연결할 수 있는지는 별도 문제다. 참고: [MDN addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener).
- **웹 조사 — 다른 표현 방식:** [MDN Events](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events)는 `addEventListener`와 함수 참조를 사용해 event를 연결하는 방식을 설명한다. [Lit event expressions](https://lit.dev/docs/templates/expressions/#event-listener-expressions)는 tagged template에서 `@click=${handler}`처럼 함수 참조를 별도로 처리하는 사례다. 이는 일반 template literal이 아니며 Lit 도입이나 해당 문법을 채택했다는 뜻이 아니다. 함수 전달과 실제 DOM event 연결·갱신은 여전히 설계 대상이다.
- **웹 조사 — decorator 구분:** [Lit Events](https://lit.dev/docs/components/events/)의 `@eventOptions` decorator는 event listener의 옵션을 지정한다. HTML 문자열의 함수 이름을 지역 함수에 자동 연결하는 기능과는 다르다.
- **추가 검토:** HTML에서 임시 DOM까지는 event를 텍스트로 유지하고, VDOM 변환 시 실제 함수 참조를 찾는 방식. 임시 DOM의 문자열만으로 Component 지역 scope의 함수 객체를 복원할 수는 없으므로, 이름과 함수 참조를 연결하는 정보가 변환 단계에 별도로 제공되어야 한다. 구체적인 제공 방법과 VDOM 저장 방식은 미결정이다.
- **사용 편의성 질문:** 사용자가 이름과 함수를 별도로 대응시키지 않고 함수 참조를 직접 표현할 방법을 검토한다. tagged template는 표현식의 실제 값을 문자열 부분과 분리하여 받을 수 있는 후보이나, 일반 문자열 반환과 다른 계약이며 DOM·VDOM과의 연결 및 안전한 처리 방식은 미결정이다.
- **사용자 방향 선택:** 일반 HTML 문자열 반환을 고집하기보다, `html` 같은 tagged template를 사용하는 등 작성 방식이 달라지더라도 event 함수를 별도 이름 등록 없이 직접 전달하는 편을 선택했다. 이유는 프레임워크 사용자가 더 편하게 지역 함수와 `props` 함수를 표현할 수 있도록 하기 위해서다.
- **선택의 경계:** 함수 참조를 직접 전달하기 위해 tagged template를 사용한다. 구체적인 tag 이름·반환 형태와 함수 보존 방식은 미결정이다. event 작성 convention과 기존 변환 경로의 활용 방향은 아래 후속 결정에 기록한다. 기존의 일반 HTML 문자열 반환 구상은 이 방향으로 변경됐다.
- **함수 참조 연결 논의:** tagged template가 받은 함수 참조와 HTML 안의 event 위치를 기존 HTML → 임시 DOM → VDOM 변환을 거쳐 연결해야 한다. 임시 DOM에 대응 표식을 남기는 방식과 임시 DOM을 만든 뒤 별도 연결 정보를 이용하는 방식을 비교 대상으로 둔다. 구체적인 표식·대응 규칙·저장 위치는 미결정이다. 자식 Component 중첩과 update 시 handler 변경·제거도 확인해야 한다.
- **사용자 방향:** 임시 DOM은 VDOM 변환에만 사용하므로 HTML에 표식을 남기기보다, tagged template에서 받은 함수를 별도 정보로 유지해 VDOM에 직접 저장하는 방향을 제시했다. event 정보와 변환된 VNode를 어떻게 정확히 대응할지는 아직 정하지 않았다.
- **tagged template 언어 동작:** tag 함수는 첫 인자로 `${...}` 사이의 문자열 배열을, 이후 인자로 각 표현식의 평가 결과를 순서대로 받는다. 함수·객체도 문자열로 변환되지 않은 값으로 전달된다. 문자열 조각은 HTML 문맥을 담지만 브라우저가 분석한 DOM 노드나 event 구분을 자동 제공하지는 않는다. tag 함수의 반환값은 문자열일 필요가 없다. 참고: [MDN Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates).
- **선택한 방향 — 임시 표식으로 함수 참조 연결:** tagged template가 event 위치에 임시 표식을 넣은 HTML과 표식별 함수 참조를 함께 유지하고, 기존 HTML → 임시 DOM → VDOM 경로에서 일치하는 VNode에 함수 참조를 기록하는 방향을 찬이 확인했다. 표식은 변환용으로만 사용하며 최종 DOM의 inline event attribute로 전달하지 않는다. 구체적인 함수 인터페이스, 자식 결과의 표식 충돌 방지와 결합, event 외 일반 값 처리, update의 handler 교체·제거, 기존 Diff·Patch 계약 변경은 세부 설계가 필요하다.
- **React와의 관계:** [React의 event 문서](https://react.dev/learn/responding-to-events)는 handler를 문자열이 아닌 함수로 전달하고 부모에서 자식으로 전달하는 사용 경험을 설명한다. 다만 React가 이 프로젝트처럼 HTML 파싱과 임시 표식을 사용한다는 뜻은 아니다.
- **사용자 대안 제안:** event를 요소의 attribute 위치에서 `${{ "onclick": 함수 }}`처럼 객체로 감싸 표현한다. 이는 event 이름과 실제 함수 참조를 함께 제공하지만 어느 요소에 속하는지는 객체만으로 알 수 없다. 기존 `parseHTML()`을 재사용하려면 임시 표식 등으로 파싱 후 요소와 대응하는 정보가 여전히 필요하다. 일반 객체 값과의 구분, 표식 충돌 방지, 구체적인 연결 규칙은 미결정이다. 기존 표식 방향을 대체한다고 확정하지 않았다.
- **event 작성 convention 선택:** 사용자는 요소의 시작 태그 안에 `${{ onclick: handler }}` 형태로 event 객체를 작성한다. event 이름과 함수 참조를 함께 직접 전달하기 위해서다. 정확한 지원 event 범위와 다른 객체 표현식의 취급은 미결정이다.
- **요소 대응 검토:** 문제는 Component가 여러 root DOM을 반환할 수 있어서만이 아니라, 함수 객체가 문자열로 파싱되는 과정에서 사라져 어느 파싱된 요소의 event인지 다시 연결해야 한다는 데 있다. 시작 태그에 위치한다는 사실을 활용해 해당 위치에 임시 attribute 표식을 넣으면, DOM 파싱 후 그 표식을 가진 요소를 VDOM 변환 중 바로 식별할 수 있다. 별도 전체 검색이나 비용이 큰 비교가 필수는 아니며 기존 순회 중 확인할 수 있다. 표식은 최종 DOM에 남기지 않는다.
- **사용자 제안 — 표식 직접 조회:** 브라우저의 HTML 파싱이 임시 표식을 해당 요소에 붙이게 하고, VDOM 변환 시 표식을 key로 사용해 event 객체를 바로 조회하는 방식을 검토한다. key 조회는 일반적인 Map 구현에서 평균 O(1)로 기대하지만 HTML 파싱과 VDOM 순회 전체가 O(1)인 것은 아니다. 브라우저는 표식과 요소의 구조만 파싱하며 함수 참조 연결은 프레임워크가 수행한다. 자료구조와 표식 생성·자식 합성 규칙은 미결정이다.
- **방향 확인:** 임시 DOM 순회 중 표식을 key로 event 객체를 직접 조회해 해당 VNode에 함수 참조를 연결한다. 별도 DOM 검색이나 모든 함수와의 비교는 하지 않는다. 표식 생성·충돌 방지, 자식 Component 정보 합성 및 구체적인 저장 구조는 미결정이다.
- **사용자 지적 — 임시 표식 충돌:** 사용자가 같은 이름의 attribute를 작성하면 프레임워크의 표식과 충돌해 잘못된 event 연결이나 사용자 attribute 손실이 생길 수 있다. 프레임워크 전용 표식에 대한 검증과 충돌 시 처리 정책이 필요하다. 정적 HTML뿐 아니라 동적 값과 자식 Component 합성도 고려해야 하며 표식 이름·검증 시점·오류 정책은 미결정이다.
- **충돌 정책 결정:** 사용자가 프레임워크 전용 임시 표식 attribute를 작성해 충돌하면 오류로 중단한다. 오류 전파 및 복구 범위는 이후 설계에서 정한다.
- **검증 순서 결정:** 사용자 입력의 전용 attribute 충돌을 확인하고, 충돌하면 오류로 중단한 뒤에만 임시 표식을 삽입하고 HTML을 파싱한다. 파싱 뒤에는 중복 attribute 정보가 사라질 수 있기 때문이다. 동적 값 및 자식 Component 합성까지 포괄하는 구체 검증 방식·호출 경계는 미결정이다.
- **동적 값과 자식 결과 검토:** 부모 HTML에 자식 Component 결과를 합칠 때는 프레임워크가 이미 만든 표식을 사용자 작성 표식으로 오인하지 않아야 한다. 일반 문자열의 텍스트 위치 처리에 관한 후속 결정은 아래에 기록한다. attribute 위치의 처리와 문자열 인코딩은 별도 검토가 필요하다.
- **React 참고 동작:** React는 JSX의 일반 문자열 children을 HTML이 아닌 텍스트로 다루고, React element·배열·조건부 표현으로 동적 구조를 만든다. Component 함수를 모든 요소마다 만들 필요는 없다. raw HTML은 `dangerouslySetInnerHTML`로 명시적으로 넣을 수 있으나 XSS 위험이 있다. 이는 React 동작 설명이며 Phase 2에서 raw HTML 지원을 결정한 것은 아니다. 참고: [React DOM common components](https://react.dev/reference/react-dom/components/common).
- **동적 표현 결정:** 텍스트 위치의 일반 문자열은 HTML로 해석하지 않고 텍스트로 표시하며, tagged template 결과는 별도 Component 함수를 만들지 않고도 구조로 조합할 수 있게 한다. 자식 Component 결과도 조합한다. 이유는 동적 화면 구성의 자유를 보존하면서 일반 사용자 입력이 HTML로 해석되는 것을 막기 위해서다. attribute 위치의 값 처리, 중첩 결과의 실제 표현·결합 방법, raw HTML 별도 지원 여부는 미결정이다.
- **표식 이름 결정:** `data-mini-react-event-marker`. 현재 `src/`를 포함한 프로젝트 검색 범위에서 같은 이름을 찾지 못했다. 긴 접두사로 일반 사용자 attribute와의 우연한 충돌을 줄이되, 고유성은 이름이 아니라 충돌 검증으로 보장해야 한다. 임시 DOM에서 VNode 변환에만 사용하고 최종 DOM에는 남기지 않는다.
- **최초 표시 전체 흐름:** 내부 `mount()` → 최상위 Component 실행 및 Hook·자식 조합 → tagged template 처리 → HTML에서 임시 DOM 및 VDOM 생성 → event 함수 연결 → 최초 DOM 반영 → 화면 반영 후 필요한 effect 실행이라는 큰 순서를 찬이 확인했다. 최초 DOM 반영 함수의 후속 결정은 아래에 기록한다.
- **자식 Component 조합 방향:** 부모의 template 안에서 자식 Component를 호출하고 그 결과를 포함하는 사용자 경험을 선택했다. 부모는 자식에게 값과 동작을 전달한다. 이는 사용자 작성 흐름에 대한 선택이며 template의 정확한 문법, 자식 결과의 타입 및 결합 방식은 미결정이다.

### 앱 시작과 내부 호출 경계

- **관련 기존 문서:** `Phase2-Analysis-ldcldc.md` 2절은 `mount()`와 `update()`를 사용자 코드가 아니라 프레임워크 내부에서 호출한다고 명시한다.
- **팀 통합본과 구분:** 팀 통합본은 두 method의 역할을 명시하지만 사용자의 직접 호출 여부는 명시하지 않는다. 이번 설계에서 확인한 전제는 아래와 같다.
- **이번 설계 전제:** 프레임워크 사용자는 `mount()`와 `update()`를 직접 호출하지 않고 프레임워크 내부에서 호출한다는 방향을 찬이 확인했다. 이는 이번 설계 논의의 전제이며, 팀 통합본에 명시된 합의라고 단정하지 않는다. 사용자가 앱 시작을 요청하는 구체적인 방식은 미결정이다.
- **앱 시작 방식 평가:** 자동 탐색도 정해진 이름이나 위치에 대한 약속으로 가능하므로 boilerplate 생성 기능이 필수는 아니지만, 명시 방식은 암묵적인 약속 없이 앱의 시작점과 연결 대상을 읽을 수 있다. 사용자가 초기 설정을 직접 작성해야 하는 비용이 있다.
- **결정:** 프레임워크 사용자가 `startApp(App, container)`으로 최상위 Component와 표시할 위치를 명시한다. 이유는 앱 시작점과 연결 대상을 명확히 드러내기 위해서다. `mount()`와 `update()`는 프레임워크 내부에서 호출하며 정확한 인자 타입·반환값은 미결정이다.

### 사용자 행동과 State 변경

- **사용자 흐름 확인:** 페이지 사용자의 event로 handler가 실행되고, handler가 `useState`의 setter를 호출하면 프레임워크가 State 변경과 내부 `update()`를 이어받아 화면을 자동 갱신한다. handler가 `update()`를 직접 호출하지 않는다.
- **요구 경계:** 연속 변경의 최종 State와 화면은 일치해야 한다. setter 호출 직후 동일 실행에서 새로운 State를 읽는 동작, 동기·비동기, batching은 아직 정하지 않았다.

### 요구사항 기준 함수 큰 그림

- **원문이 명시한 함수·method:** `FunctionComponent.mount()`, `FunctionComponent.update()`, `useState`, `useEffect`, `useMemo`.
- **팀 통합 요구의 사용자 동작:** `useState`가 제공하는 setter는 값 지정과 함수형 updater를 받아 State 변경과 자동 갱신을 일으킨다.
- **이번 논의의 사용자 작성 경계:** 최상위·자식 Component 함수, tagged template의 tag 함수, `startApp`이 필요하다. tag의 이름과 구체 타입은 미결정이며, event handler는 프레임워크 사용자가 작성한다.
- **기존 Phase 1에서 확인한 함수:** `parseHTML`, `createSnapshot`, `diff`, `applyPatch`, `renderNode`, `renderChildren`. 존재와 재사용 경계는 확인했으나 모든 하위 구현의 완성을 뜻하지 않는다. `renderChildren`은 기존 DOM 자식 전체를 교체하므로 update에 쓰기로 결정한 것은 아니다.
- **이름·함수 분리 미정인 책임:** tagged template 결과와 자식 Component 조합, event 표식 조회와 VNode 연결, setter의 대상 State 식별, 변경 요청 처리, 화면 반영 후 effect 및 cleanup 처리. 책임이 있다는 것과 별도 함수를 만든다는 것은 다르다.

### 사용 사례별 top-down 흐름 제안

> 아래는 논의를 위한 호출·책임 지도다. 대괄호는 이름과 함수 분리 여부가 정해지지 않은 책임이며 호출 순서·인터페이스가 확정된 설계는 아니다.

1. **앱 시작:** `startApp` → `FunctionComponent.mount()` → [최상위 Component 실행: 사용자 코드에서 Hook·자식 Component와 tagged template 호출] → `parseHTML()` → `createSnapshot()` 및 [event 표식 조회·VNode 연결] → `renderChildren()` → [필요한 effect 실행].
2. **event로 State 변경:** [실제 DOM event] → [사용자 handler] → `useState` setter → [해당 State의 변경 처리] → 내부 `FunctionComponent.update()` → [Component 재실행 및 다음 VDOM 생성] → `diff()` → 변경이 있으면 `applyPatch()` → [필요한 effect 처리]. 동기·비동기와 중첩 요청 처리 방식은 미정.
3. **변경 없음:** `update()` → [다음 VDOM 생성] → `diff()`가 빈 명령 반환 → [Phase 1의 변경 없음 처리 경계를 검토]. DOM 변경 여부만으로 effect 생략 여부를 결정하지 않으며 의존성·화면 반영의 의미는 논의한다.
4. **effect 의존성 변경:** [화면 반영 후 effect 처리] → [의존성 비교] → 변경 시 이전 cleanup → 새 effect. 의존성 배열 생략·빈 배열도 요구에 맞게 구분한다. effect의 setter 요청은 State 변경 흐름으로 이어지며 중첩 실행 정책은 미정.
5. **memo 재사용:** Component 실행 중 `useMemo()` → [의존성 비교] → 최초 또는 변경 시 계산, 같으면 이전 결과 재사용. 계산 정확성이 cache 유지에 의존하지 않도록 한다.
6. **event 변경:** update의 이전·다음 VNode를 비교할 때 event 함수 추가·변경·제거를 [event 비교·DOM 연결 갱신]으로 처리해야 한다. 기존 `diff()`·`applyPatch()`의 확장 방식과 함수 분리는 미정.

### 앱 시작 접점: top-down 논의

- **위치:** 프레임워크 사용자가 최상위 Component와 DOM 표시 위치를 지정한 다음, 내부 `FunctionComponent.mount()`가 호출되기 전이다.
- **입력의 의미:** 최상위 Component와 화면을 표시할 DOM 위치. 구체적인 인자 타입이나 호출 문법은 아직 정하지 않았다.
- **기대 결과:** 지정한 위치에 최초 화면이 표시되고, 통합 요구에 해당하는 effect는 화면 반영 후 실행된다.
- **기존 코드:** `src/main.ts`는 Phase 1의 `init()`을 호출하고, `src/app/init.ts`의 `init()`은 편집기·버튼·History를 준비한다. Phase 2 시작 접점으로 그대로 쓰기로 결정한 것은 아니다.
- **논의 지점:** 최상위 Component 및 위치를 전달받은 시점에 `FunctionComponent`를 생성하고 `mount()`를 호출하는 책임을 어디에 둘지. 앱 시작 함수의 반환값과 실패 정책도 미결정이다.
- **Phase 2 npm script 검토:** 별도 개발 script는 필수가 아니다. 기존 `npm run dev`는 Vite를 실행하고 현재 `vite.config.ts`는 `/main.html`을 자동으로 연다. 다른 HTML 진입점을 두더라도 개발 서버에서 해당 경로로 접근할 수 있으나, 현재 build 입력은 `main.html`만 지정되어 있어 Phase 2 페이지를 build에 포함할지는 별도 설정 검토가 필요하다. Phase 1 페이지 유지 여부와 Phase 2 진입 경로는 미결정이며 파일·script 추가는 결정하지 않았다. 참고: [Vite Multi-Page App](https://vite.dev/guide/build.html#multi-page-app).
- **최초 반영 원칙:** Phase 1의 기능을 재사용하는 것이지 초기화 흐름까지 따라야 하는 것은 아니라는 점을 사용자가 명확히 했다. 최초 반영은 아래처럼 `renderChildren()`으로 결정했으며 State 변경 후에는 요구에 따라 VDOM 비교와 변경 반영이 필요하다.
- **최초 반영 결정:** `mount()`에서 Component 결과를 VDOM으로 변환한 뒤 기존 `renderChildren(root, container)`로 최초 DOM을 생성하고 연결한다. 기존 함수는 container의 자식을 전부 교체한다. 일반적인 빈 container에서는 제거할 기존 자식이 없지만 빈 상태가 언어상 보장되는 것은 아니다. `renderNode()`는 현재 event 함수를 연결하지 않으므로 event 연결을 추가하는 방법은 별도 설계가 필요하다. 성공 후 현재 VDOM 보관 및 필요한 effect 실행이 필요하다.
- **최초 event 연결 결정:** 기존 `renderNode()`가 요소 DOM을 만들 때 VNode의 event 정보를 읽어 `addEventListener`로 함수 참조를 연결한다. `renderChildren()`은 최초 표시 시 기존처럼 `renderNode()`를 호출하고, Patch의 insert·replace도 기존처럼 `renderNode()`를 사용하므로 새 DOM 생성 경로에서 재사용할 수 있다. 유지되는 DOM의 handler 추가·교체·제거는 별도 update 흐름이 필요하다. listener 저장 형태·event 이름 정규화·실패 정책은 미결정이다.
- **사용자 확인 — VNode 생성 확장:** `renderNode()`가 event 정보를 사용하려면 그 이전에 임시 DOM에서 VNode를 만드는 경로도 event 표식을 해석하고 함수 참조를 VNode에 보존하도록 확장해야 한다. 기존 코드에서 이 역할은 별도의 `createVNode()`가 아닌 `createSnapshot()` → 자식 순회 → `snapshotNode()`에 있다. 함수 인자·VDOM 타입·Phase 1 호환 방식은 미결정이다.
- **제안 — event 정보 전달 경계:** Phase 2에서 `createSnapshot()`에 임시 표식과 event 객체의 대응 정보를 함께 제공하고 `snapshotChildren()`을 거쳐 `snapshotNode()`까지 전달한다. 각 요소의 표식을 조회해 함수 참조를 해당 VNode에 보관하고 표식은 일반 attribute에서 제외한다. Phase 1의 기존 한 인자 호출은 event 정보 없이 기존대로 동작하게 한다. 전달 인자·VDOM 필드 이름과 선택적 타입 등 구체 계약은 미결정이며 사용자 승인 전이다.

#### 초기 함수 flow

```text
[Phase 2 앱 진입점]
└─ startApp(App, container)            Component와 표시 위치를 받아 시작
   ├─ new FunctionComponent(...)       원문 클래스; 생성자 계약 미결정
   └─ FunctionComponent.mount()        최초 표시
      ├─ [App 실행]                    Hook·자식·tagged template 처리
      ├─ parseHTML(...)                기존 함수
      ├─ createSnapshot(...)           기존 함수, event 정보 연결 확장 필요
      ├─ renderChildren(...)           최초 DOM 반영; renderNode에서 event 연결
      ├─ [현재 VDOM 보관]              보관 위치·시점의 세부 계약 미결정
      └─ [최초 반영 후 effect 실행]    실행 책임·함수 이름 미결정
```

사용자가 `startApp`이라는 이름과 최상위 Component·표시 위치를 전달하는 방향을 승인했다. 기존 확인된 함수는 아니며 정확한 인자 타입·반환값·실패 정책은 미결정이다. `[App 실행]` 내 Hook 및 template 호출은 App의 사용자 코드에 따라 발생하며 프레임워크가 세 Hook을 임의로 직접 호출하는 것이 아니다. Component 결과와 함수 참조 처리의 경계·세부 호출 순서는 미결정이다.

### 반복문과 자식 Component 배열

<!-- 이 절은 기존 배열 관련 논의 기록을 보존한다. -->

- **사용자 질문:** template에서 반복문으로 만든 자식 Component 결과 배열을 포함할 수 있는가?
- **확인한 동작:** tagged template는 표현식의 결과인 배열 자체를 전달받을 수 있다. 다만 배열을 화면에 어떻게 반영할지는 해당 tag 함수의 처리 방식에 달려 있으므로 자동 지원으로 간주하지 않는다.
- **일반 template literal과의 차이:** 일반 template literal에 배열을 넣으면 문자열로 변환되며, 배열 원소 사이에 쉼표가 들어갈 수 있다. tagged template에서도 배열 처리를 별도로 정의해야 한다.
- **미결정:** 배열 및 중첩 배열의 지원 범위, 자식 결과를 합칠 때 event 함수 참조를 보존하는 방법, 목록의 추가·삭제·이동과 Phase 1 key 기반 Diff의 연결 방식. 배열 지원을 요구사항이나 확정 설계로 정한 것은 아니다.

### Hook 공통 흐름 논의 — 승인 전 제안

논의할 때 현재 위치·완료 범위·남은 항목과 프레임워크 사용자의 사용 사례를 함께 제시한다. 방향 결정과 세부 function flow 완성을 구분한다.

- **cursor 결정:** `hooks` 기록은 render 간 유지하고, render 시작 시 cursor를 0으로 초기화해 각 Hook 호출마다 해당 위치를 사용한 뒤 증가시킨다.
- **조건부 Hook 검출 한계:** `if (cond) useState(A); else useState(B);`처럼 두 분기가 같은 종류·개수의 Hook을 호출하면 cursor·kind·개수 검사만으로 호출 위치 변경을 검출할 수 없다. 기록은 같은 slot으로 재사용되며 B를 새 초기값으로 반영한다는 보장이 없다. 조건부 Hook은 통합 요구상 미지원이지만, 모든 위반을 runtime에서 검출한다는 요구는 아니다. 정적 분석이나 호출 위치 식별을 추가할지 및 검출하지 못한 위반의 정책은 미결정이다.
- **사용 제한 방안 제안:** Hook의 호출 순서는 runtime slot 검사만으로 완전 검증하지 않고, 작성 단계의 정적 분석으로 조건문·반복문·early return에 따라 달라지는 Hook 호출을 제한하는 방식을 검토한다. 실행된 분기만 보는 runtime과 달리 양쪽 분기의 코드를 볼 수 있다는 이점이 있다. 규칙에 맞는 기존 도구의 적용 가능성은 아직 조사하지 않았으며, 문자열 검색으로 대체하거나 완전 검출을 보장하지 않는다. 별도 Hook 선언부를 강제하는 API 변경은 사용자 작성 방식을 바꾸고 일반 Hook 사용 경험과 멀어지므로 현재 추천하지 않는다. 도입은 미승인이다.

- **현재 위치:** `mount()` 또는 `update()`에서 최상위 Component를 실행하는 구간. 개별 Hook의 저장 형태와 setter·effect 실행 세부는 아직 설계하지 않았다.
- **기존 초안 재사용 후보:** `hooks` 배열의 호출 순서별 기록과 cursor. 이는 통합본이 강제한 구체 설계가 아니라 기존 설계 초안에 있는 방식이다.
- **제안:** 최상위 Component를 감싸는 `FunctionComponent` 하나가 `hooks`와 cursor를 소유하고, 최상위 Component 실행 전 현재 Hook 실행 대상 연결 및 cursor 초기화, 실행 중 각 Hook이 다음 기록에 접근, 실행 종료·실패 시 실행 대상 해제를 수행한다. 자식은 상태 없는 일반 함수로 호출하고 별도 `FunctionComponent`를 만들지 않는다.
- **이유:** State·Hook은 최상위 하나에만 허용되므로 호출별 기록을 순서로 다시 찾는 데 Component별 관리 구조를 추가할 필요가 없다. 여러 인스턴스 확장은 이번 제안에 포함하지 않는다.
- **미결정:** 자식에서 잘못 호출한 Hook의 검출 방법, 순서·종류·개수 오류 검사, 현재 실행 대상의 구체 표현, 개별 Hook 기록 형태와 실패 시 복구 정책. 실행 대상 해제만으로 자식 Hook 호출을 검출할 수 있다고 간주하지 않는다.
- **인스턴스 범위 판단 요청:** 사용자는 향후 확장을 위해 모든 Component를 감싸는 방식과 루트만 감싼 뒤 확장하는 방식의 재작성 비용을 비교하도록 요청했다. 최상위 Hook 사용 제약과 `FunctionComponent` 인스턴스 개수는 별도 결정이다.
- **사전 예측:** 모든 Component에 지속되는 인스턴스를 주려면 render 간 자식 호출의 identity·key 대응과 제거 시 lifecycle을 관리해야 한다. 현재의 `Child(props)` 직접 호출 및 template 결과 합성만으로 그 관리가 자동 제공되지는 않는다. 단지 매 render에서 새 wrapper를 만드는 것은 향후 자식 State 유지 문제를 해결하지 못한다. 반면 루트만 감싸는 안은 현재 단순하지만, 향후 자식 Hook을 지원하면 자식 인스턴스 대응·현재 Hook 대상 전환·cleanup 범위·갱신 경로를 추가하고 필요하면 사용자 Component 호출 계약도 변경해야 하므로 전체 재작성 비용이 작다고 단정할 수 없다. event 함수 연결을 위한 임시 표식은 Component identity와 같은 개념이 아니다.
- **평가·추천(미승인):** 현재 자식은 props만 사용하는 순수 함수라는 범위와 직접 호출 사용자 경험을 우선한다면 루트만 감싸는 안을 추천한다. 이는 자식 Hook 확장을 저비용으로 보장해서가 아니라, 아직 요구되지 않은 Component lifecycle 관리 비용을 현재 지불하지 않기 위해서다. 개별 Hook이 특정 전역 루트에 직접 의존하지 않도록 실행 중 소유 Component를 기준으로 기록을 찾는 분리를 검토할 수 있으나 구체 방식은 미결정이다. 구현·prototype 측정 전의 정성적 비용 예측이다.
- **결정:** 이번 범위에서는 최상위 Component만 `FunctionComponent`로 감싸고 자식은 일반 함수로 호출한다. Hook은 특정 전역 루트를 직접 참조하지 않고 현재 실행 중인 소유 Component의 기록을 사용하는 방향으로 설계한다. 이유는 현재 요구에 없는 자식 인스턴스·lifecycle 관리 비용을 피하면서 Hook의 소유 대상 의존을 분리하기 위해서다. 향후 자식 Hook 확장이 저비용이라고 보장하지 않으며, 현재 실행 대상 연결 방식·cursor·오류 검사는 아직 미결정이다.

### 병렬 분석 결과 — 미승인 제안과 충돌

사용자 요청으로 `commandcode/deepseek/deepseek-v4.1-flash#max`의 세 agent가 Hook·State, template·VDOM, update·event·실패 경계를 병렬 분석했다. 코드나 테스트를 구현하지 않았다. 아래는 분석 결과이며 기존 결정을 대체하지 않는다.

- **Hook 제안:** 실행 중 소유 대상 연결을 `finally`로 해제하고 kind·개수를 검사한다. State별 안정된 setter, memo 의존성 비교, render 중 effect 등록과 DOM 반영 후 실행을 분리한다. 같은 kind·개수 조건부 Hook과 직접 호출 자식의 Hook 오용은 이 검사만으로 검출하지 못한다.
- **갱신 정책 대안 충돌:** Hook agent는 microtask 예약·병합을, update agent는 동기 실행과 pending loop를 추천했다. 둘 다 effect 중 setter의 재진입을 막는 목적이나 실행·오류·batching 계약이 다르므로 합의된 단일 추천으로 취급하지 않는다. render 중 setter도 오류 중단과 다음 pass 반영이라는 서로 다른 제안이 나와 사용자 선택이 필요하다.
- **event-only 변경:** 화면 구조·텍스트가 같더라도 handler가 새 State를 캡처한 함수로 바뀔 수 있다. DOM 변경 명령이 없다는 이유로 event 갱신이나 effect 판단까지 생략하면 안 된다. update agent는 Diff 계약을 유지하고 별도 event 동기화를 수행하는 안을 추천했다. Diff에 event 명령을 넣는 방식도 대안이며 미결정이다.
- **현재 VDOM 처리 충돌:** agent들은 변경 없음에서도 최신 VDOM으로 교체하는 안을 제시했으나 통합본이 참조하는 Phase 1 FLOW-03에는 기존 VDOM 유지가 포함된다. 이를 단순히 History 맥락이라고 축소해 변경할 수 없으며, 요구 해석을 확인하기 전에는 기존 VDOM 유지 여부를 변경하지 않는다.
- **template 제안의 합의 변경 필요:** template agent는 DOM 파싱으로 표현식 위치를 식별한 뒤 예약 attribute를 검사하고 표식을 DOM API로 추가하는 방식을 추천했다. 이는 기존 'HTML 파싱 전 충돌 검사' 결정과 순서가 다르므로 승인 없이 채택하지 않는다. 기존 순서를 유지하면서 HTML 문맥을 정확히 구분하는 검증 비용과 비교가 필요하다.
- **추가 template 주의:** 자식 fragment를 별도로 파싱한 후 합치면 table·p 등 부모 HTML 문맥과 다른 결과가 생길 수 있다. 객체 표현식·일반 텍스트·attribute 값의 처리와 안전한 escaping, 재사용한 template 결과가 함수 참조를 보존하는 계약이 필요하다. agent의 다수 helper 함수·class 제안은 최소화 검토 전이며 채택하지 않았다.
- **범위 경계:** Phase 2 History 제외에 따라 `cloneSnapshotData()`의 event 복사 확장을 자동으로 추가하지 않는다. 배열·raw HTML·lazy initializer·같은 값 생략·정적 분석·unmount cleanup은 여전히 미결정 또는 선택 범위다.
- **실패 정책:** DOM 변경 전 실패와 Patch 도중 실패, commit 후 effect 실패는 상태가 다르다. 자동 rollback·재시도·계속 갱신 가능 여부는 agent별 제안도 달라 확정하지 않았다.

검증 후보는 State 독립 유지·함수형 updater 누적, Hook 실행 문맥 오류 후 해제, 의존성별 memo/effect 동작과 cleanup 순서, 두 번 클릭 시 stale closure 방지, event-only 추가·교체·제거, DOM 변경 없음의 event/effect 처리, 예약 attribute의 대소문자·텍스트/attribute 구분, 자식 중첩·표식 충돌, Phase 1 계약 유지, 단계별 실패다. 테스트 ID·기대 결과·구현 계약은 아직 승인된 명세가 아니다.

#### 다음 결정안: Hook 실행 문맥 — 미승인

`mount()`와 `update()`에서 최상위 Component를 실행하는 구간에만 현재 소유 Component를 연결하고, 실행이 끝나거나 예외가 발생하면 `finally`로 해제하는 안을 제안한다. 각 Hook은 연결된 소유 대상의 `hooks`와 cursor를 사용하며 대상이 없으면 오류로 중단한다. 별도 소유자 class나 stack은 제안하지 않는다. 이 안은 실행 문맥 수명만 정하며 Hook 기록의 구체 형태, 종류·개수 검사, render 중 setter, 비동기 갱신, 자식 Hook 오용 검출 및 정적 분석 도입을 확정하지 않는다.
- **당시 인스턴스 범위 비교:** 사용자는 모든 Component를 `FunctionComponent`로 감싸는 확장성과 이후 재작성 비용을 비교하도록 요청했다. 현재 자식은 `${Child(props)}`로 직접 호출하므로 매 render 새 wrapper를 만드는 것만으로는 인스턴스가 유지되지 않는다. 모든 Component의 wrapper를 유지하려면 자식 호출 경계와 이전·다음 인스턴스 대응 및 제거 처리가 필요하다. root만 감싸더라도 미래에 자식별 State를 지원할 때 이 작업은 필요하며, 단순히 wrapper 생성 한 줄을 옮기는 정도로 확장된다고 보장할 수 없다. 반면 HTML 파싱·DOM VNode 생성·DOM Patch 같은 하위 기능은 event 계약과 Component 경계 설계에 따라 재사용할 여지가 있다. 정확한 변경량은 아직 확정하지 않았다. 이후 최상위만 감싸는 방향을 선택했으며 현재 결정 요약에 반영했다.

</details>
