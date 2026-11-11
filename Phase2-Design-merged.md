# Phase 2 설계안 — 승인안

> 상태: **설계 승인안**
> 목적: 승인된 function flow와 개인 설계안 간 차이를 구분한다.
> 범위: 설계 문서. 코드 구현·테스트 완료를 뜻하지 않는다.
> 원칙: 이 문서가 팀 승인 설계안이다. 개인 설계안의 '확정'은 별도 근거 없이 팀 합의로 보지 않는다.
> 검증 항목: `docs/p2_test_cases.md` — 현재 명세·진행표 41개 모두 통과. 타입 검사와 Phase 2 실행 100개·전체 293개 통과. 이전 Phase 2 77개·전체 270개는 변경 전 기준선이다. 사용자 브라우저 실화면 검증은 수행하지 않았다.
> 2026-11-11 사용자 승인 변경: 자식 직접 호출 선택을 `h(Child, props)` 즉시 실행 경계로 대체한다. [변경 계획](../docs/p2_component_boundary_plan.md), [결정 P2-CHILD-01](../docs/p2_decisions.md#p2-child-01--자식-즉시-실행과-hook-소유자-차단)을 따른다. 도겸 원본의 ComponentVNode·resolve·자식 식별 설계를 채택한 변경은 아니다.

## 병합 설계의 논의 범위

사용자와 이번 설계 범위를 **사용자 흐름별 주요 함수의 책임·입출력 의미·호출 관계·상태와 화면 반영 순서·실패 책임 경계**까지로 정했다. 내부 flag, 정확한 필드·타입, helper 세분화, 구체적인 예약 API, 오류 문구는 구현 단계에서 구체화한다.

기존 상세 제안은 비교 근거로 보존하지만, 문서가 더 구체적이라는 이유만으로 더 적합하거나 팀이 승인한 설계로 취급하지 않는다. scheduling 비교에서도 사용자에게 관찰되는 순서와 보장을 먼저 결정하고, 기존 개인 결정과 충돌하는 보장은 확인한다. 세부 구현 수단의 선택만으로 논의가 길어지지 않도록 한다.

## 후속 결정 반영: h() 우선

찬은 **1차 목표를 `h()`로 Component·State·Hook과 VDOM 갱신을 완성하는 것**으로 변경하고, **HTML → VDOM 번역기는 추가 목표**로 두기로 했다. 이유는 핵심 기능 완성과 HTML 친화적인 사용자 경험 탐색을 단계로 나누기 위해서다. 찬안의 변경으로 반영하며 팀 전체의 나머지 계약까지 승인됐다고 간주하지 않는다.

```mermaid
flowchart LR
    A["1차: h()"] --> C["공통 VNode·VRoot와 event 정보"]
    B["추가 목표: HTML 번역기"] -.-> C
    C --> D["공통 render·Diff·Patch"]
```

새 plugin 체계를 선행 구현하지 않고 기존 VDOM을 연결 경계로 삼는다. 이번 논의에서 Component 반환·자식 호출 방향을 선택했다. event의 구체 저장 필드와 HTML 번역기의 실제 변환 방법은 후속 설계한다.

## 1. 한눈에 보는 진척도

| 설계안 | 문서 수준 | 강점 | 비어 있는 부분 |
|---|---|---|---|
| 찬 | 사용자 흐름·결정 이유·function flow 상세 | 작성 경험, event 함수 전달, microtask, Hook 정상 흐름 | Hook 오류, event 갱신, 변경 없음, 실패 정책 |
| 승수 | 사용자 결정 기록·카운터 함수 흐름 | `h()`·`VNode[]`·`currentVDOM` 결정이 명시적 | event 저장·연결, Hook 검사, 갱신 정책 |
| 도겸 | 인터페이스·분기·오류 정책까지 가장 구체적 | Render 정규화, Hook slot, effect, controlled input | event 연결 방식, unmount, 데모는 팀 결정 |
| 레이아웃 | 목차·공통 제약만 있음 | 범위와 질문은 정리됨 | 실제 화면 구조 미작성 |
| 메인 페이지 | 목차·공통 제약만 있음 | 루트·데모 질문은 정리됨 | 데모 주제·구성 미작성 |

### 저장소 진척도 — 최초 비교 당시의 역사적 기록

| 영역 | 확인 결과 |
|---|---|
| Phase 2 소스 | `src/`에 `FunctionComponent`, Hook, `startApp`, `createRoot` 구현 없음 |
| Phase 2 문서 | `docs/`에 Phase 2 함수 흐름 문서 없음. 승수 문서가 참조하는 `docs/p2_function_flow.md`도 현재 작업 트리에 없음 |
| Phase 2 테스트 | Phase 2용 테스트 없음. 기존 테스트는 Phase 1 범위 |
| 코드 연결 | Phase 1의 `VNode`·`parseHTML`·`createSnapshot`·`diff`·`applyPatch`·`renderChildren`만 확인됨 |

**당시 진척도 해석:** 세 설계안 모두 **문서 설계 단계**였고, 구현 착수 가능성은 도겸안이 가장 높다고 비교했다. 현재 구현 상태를 뜻하지 않는다. 현재 구현·타입 검사·자동 테스트 결과는 `docs/p2_test_boards.md`를 따른다.

## 2. 공통 기반

원문·통합 요구와 개인안의 공통 방향을 요약한다. 모든 항목이 세 개인안의 확정 계약으로 일치하는 것은 아니며 제안·미결정 차이는 표에서 구분한다.

```mermaid
flowchart LR
    A["루트 Component 실행"] --> B["Hook 기록 사용<br/>hooks + cursor"]
    B --> C["화면 표현 결과"]
    C --> D["최초: renderChildren"]
    C --> E["갱신: diff → 필요한 applyPatch"]
    D --> F["DOM commit"]
    E --> F
    F --> G["effect 실행<br/>deps는 Object.is"]
```

| 공통 기반 | 상태 |
|---|---|
| State·Hook은 최상위 Component에서만 | 요구사항 |
| 루트 `FunctionComponent` 하나가 `hooks`를 소유 | 세 설계안 일치, 세부는 설계 |
| Hook 호출 순서별 기록 | 통합 요구; cursor는 찬·도겸안의 구체안, 승수안에서는 미정 |
| `mount()`·`update()`를 내부에 둠 | 이번 병합 논의의 선택; 승수 문서에는 직접 mount 호출 예시가 있음 |
| 최초 화면은 `renderChildren()`로 반영 | 세 설계안 일치 |
| 이후 갱신은 이전 VDOM과 Diff, 필요한 부분 Patch | 세 설계안 일치 |
| 화면 반영 후 `useEffect` 실행 | 세 설계안 일치 |
| `useMemo`·`useEffect` deps는 `Object.is` | 통합 요구 |
| 자식은 State·Hook 없이 props만 사용 | 요구사항 |
| Phase 1 History·편집기는 Phase 2 흐름에서 제외 | 통합 요구 |

## 3. 개인안 비교와 이번 논의의 선택

이 절의 개인안·“미정”은 **개인안 작성 시점의 역사적 비교**다. 직접 호출을 선택했던 찬 원안도 현재 계약이 아니다. 현재 계약 상태는 §4–§7과 위 후속 변경 기록을 따른다.

### D1. 사용자 화면 작성 문법 — h() 우선으로 방향 수렴

| 설계안 | 작성 방식 | 결과 |
|---|---|---|
| 찬 | **1차 h(), HTML 번역기는 후속** | VNode·배열·빈 값을 구조 정규화; 원시 문자열·숫자 반환 오류 |
| 승수 | `h(tagName, props, ...children)` | 항상 `VNode[]` 반환 |
| 도겸 | `h(type, props, ...children)` | `RenderValue` 정규화 후 `VNode[]` |

`html`과 `h()`는 단순한 이름 차이가 아니다.

- **tagged template:** HTML → 임시 DOM → VDOM 경로를 사용하고, event 함수는 표식으로 다시 연결해야 한다.
- **`h()`:** VNode를 직접 만들기 때문에 HTML 파싱과 event 표식이 필요 없다.

처음부터 둘을 모두 구현하지 않는다. 찬안이 `h()` 우선으로 변경되어 1차 작성 방향은 가까워졌으며 HTML 번역기는 후속 목표다. 다만 `h()`의 props·children 및 Component 반환 규칙까지 합의된 것은 아니다.

### D2. 공개 시작 API

| 설계안 | 공개 시작 |
|---|---|
| 찬 | `startApp(App, container)` |
| 승수 | `new FunctionComponent(app, container)` + `mount()` |
| 도겸 | `createRoot(component).render(container)` |

내부에서 `FunctionComponent.mount()`를 호출한다는 점은 같다. 차이는 **사용자에게 보이는 진입점의 모양**이다. 세 방식 중 하나를 고르거나, 얇은 공개 wrapper 하나로 통일해야 한다.

**승인안의 결정:** 공개 시작 API는 `startApp(App, container)`로 정한다. 내부에서 루트 FunctionComponent를 준비하고 mount()를 호출한다. 생성과 표시를 별도로 제어할 필요가 현재 확인되지 않았으므로 createRoot/AppRoot 계층은 추가하지 않는다. 반환값은 `void`이고, container는 `Element`여야 하며, 같은 container의 두 번째 시작은 오류다.

### D3. State 갱신 scheduling

| 설계안 | State 기록 | 화면 갱신 |
|---|---|---|
| 찬 | setter에서 slot에 즉시 저장 | microtask 한 번 예약 |
| 승수 | setter → `requestUpdate()` 방향 | 동기·비동기 미정 |
| 도겸 | slot queue에 action 저장 | event handler 종료 시 flush, event 밖은 즉시 |

특히 다음이 다르다.

- **즉시 저장 vs queue:** 정상적인 최종 값은 둘 다 같을 수 있지만, render 실패 시 상태와 화면의 관계가 달라진다.
- **microtask vs event 종료 flush:** 갱신 시점과 테스트 방식이 달라진다.
- **같은 값 생략:** 도겸안은 `Object.is`로 생략을 확정했다. 다른 안은 미정이다.

### D4. Event 처리

| 설계안 | 사용자 표기 | 내부 연결 |
|---|---|---|
| 찬 | 1차는 h()의 event 입력, 이름·세부 분류 미정 | VNode 함수 참조 → `renderNode()` 직접 연결 방향; 기존 HTML 표식은 후속 |
| 승수 | `props.onClick` 방향 | 저장·연결 방식 미정 |
| 도겸 | `onClick` → `click` | adapter 뒤에서 직접 연결 또는 루트 위임, 팀 선택 |

공통으로 **함수 참조를 유지하고 실제 DOM에 연결·교체·해제해야 한다**는 점은 같다. 이번 논의에서 직접 연결과 update의 별도 event 갱신 책임을 선택했다. 사용자 표기는 `onClick`·`onInput`·`onChange` 3종으로 정했다.

**승인안의 결정:** event는 요소별 직접 연결만 사용한다. 위임·혼합 처리는 도입하지 않는다. 대상 탐색·위임 전파 처리 대신 연결과 검증을 단순화한다. 새 DOM의 handler 연결, 유지된 DOM의 handler 변경·제거를 프레임워크가 담당하며 update가 DOM 반영 후 effect 전에 이를 조율한다. 저장은 `VNode.events?`와 `WeakMap`으로 정했다.

### D5. Component 반환·자식 경계

| 설계안 | 반환·자식 |
|---|---|
| 찬(당시 원안) | 단일 VNode·배열·빈 값을 구조 정규화; children의 문자열·숫자 변환은 h()가 담당. 당시 자식 직접 호출 선택(현재는 대체됨) |
| 승수 | 컴포넌트는 항상 `VNode[]` |
| 도겸 | `RenderValue`를 정규화하고 `ComponentVNode` 경계를 resolve |

당시 도겸안의 `normalizeChildren`·resolve는 배열, `null`, 문자열을 다루는 가장 구체적인 비교안이었다. 당시의 직접 호출/ComponentVNode 비교를 현재 미결정으로 읽지 않는다. 현재는 기존 VNode 정규화를 재사용하는 함수 h 즉시 실행 경계를 선택했으며 ComponentVNode·resolve는 도입하지 않는다. HTML 번역기는 후속 목표다.

**찬안의 과거 자식 호출 결정 — 대체됨:** 당시에는 `Child(props)` 직접 호출을 선택하고 자식 Hook 오용 검출의 한계를 인정했다. 이 선택은 2026-11-11 사용자 승인 변경으로 대체됐다. 현재는 `h(Child, props)`에서 실행·반환 정규화 동안 Hook 소유자를 null로 두고 finally로 직전 소유자를 복원한다. 직접 `Child(props)` 호출을 자동 감지하는 기능과 정적 분석은 지원하지 않는다. 실행 요청 노드·resolve·Component 트리 보존은 현재도 추가하지 않는다.

**찬안의 추가 결정:** Component 반환과 h() children에서 VNode 유지·배열 재귀 펼치기·null/undefined/boolean 제외·잘못된 객체 등 오류 처리를 공통으로 적용한다. 정규화는 구조 정리만 담당하며 h()가 children의 문자열·숫자를 Text VNode로 변환한다. 배열 안의 문자열·숫자도 동일하게 변환하고 사용자가 별도 text 생성 함수를 호출하게 하지 않는다. 반면 Component의 원시 문자열·숫자 반환은 오류이며, 반환 배열에 원시 문자열·숫자가 남은 경우도 오류다. 도겸안은 이를 Text VNode로 변환하므로 이 차이는 팀 병합 시 결정해야 한다.

```mermaid
flowchart TD
    A["문자열 h() children"] --> B["구조 정규화"]
    B --> C["VNode 유지·배열 펼침·빈 값 제외"]
    B --> D["문자열·숫자 → Text VNode"]
    E["Component 반환"] --> F["VNode·배열·빈 값만 허용"]
    F --> G["원시 문자열·숫자 → 오류"]
```

### D6. 현재 VDOM과 변경 없음

세 설계안 모두 성공한 VDOM을 다음 비교 기준으로 보관하는 방향이다. 다만 Phase 1의 변경 없음 계약(FLOW-03)과 event-only 변경을 함께 만족하는 정책은 승인안에 포함되지 않았다.

## 4. 승인 구조

아래는 승인안의 구조다. 1차는 h(), 자식은 `h(Child, props)` 안에서 즉시 실행하며 resolve 계층은 추가하지 않는다. 자식 경계 변경 구현·검증을 완료했다.

```mermaid
flowchart TD
    D["FunctionComponent<br/>hooks + cursor"] --> A["1차: App 실행 → h()"]
    A --> B["기존 VNode와 event 정보"]
    T["후속: HTML 번역기"] -.-> B
    B --> C["구조 정규화 → VRoot로 연결"]
    C --> E["mount: renderChildren"]
    C --> F["update: diff → applyPatch"]
    E --> G["commit 후 effect"]
    F --> I["event 직접 연결 갱신"]
    I --> G
```

### 공통 계약

| 계층 | 승인안 | 근거 |
|---|---|---|
| 내부 화면 데이터 | 기존 VNode·VRoot + `VNode.events?` | h() 출력 및 구조 정규화; resolve 불필요 |
| 루트 | `FunctionComponent` 하나 | 세 설계안 일치 |
| 자식 | 함수 h에서 즉시 실행·반환 정규화 → 기존 VNode[] | ComponentVNode·resolve·자식 인스턴스·key 식별 없음 |
| Hook | 루트만 `hooks[]` + cursor 소유 | kind·개수 검사 유지; 자식 실행·정규화 동안 소유자 null, finally 복원 |
| 최초 반영 | `renderChildren()` | 세 설계안 일치 |
| 갱신 | `diff()` → `applyPatch()` | 세 설계안 일치 |
| Effect | commit 후 실행, deps `Object.is`, 이전 cleanup → 새 effect | 세 설계안 일치 |
| Event | `VNode.events?`에 함수 참조 보관, 요소별 직접 연결 | update가 DOM 반영 후 `syncEvents(root)`로 갱신 |

### 공개 시작 flow — 이번 논의에서 선택

공개 시작 함수 하나만 두고 내부 인스턴스와 method를 사용자에게 감춘다.

```text
startApp(App, container)
├─ 루트 FunctionComponent 준비        hooks []·cursor 0·currentVDOM null
└─ 내부 mount() 호출
```

내부의 `FunctionComponent`·`mount()`·`update()`는 직접 호출할 사용자 API로 노출하지 않는다. 별도 root handle은 현재 추가하지 않으며 startApp() 반환값 자체는 아직 결정하지 않았다.

## 5. function flow

선택한 주요 순서와 구현된 자식 경계 변경을 반영한다. `renderComponent`·`runEffects` 등의 helper 이름은 당시 후보였으며 현재 구현의 세부 흐름은 `docs/p2_function_flow.md`를 따른다. 자식 경계는 공개 h 오버로드와 내부 renderChild 1개로 구현했다. 함수 h는 자식을 즉시 실행하므로 ComponentVNode·resolve 단계는 포함하지 않는다.

### 자식 실행 경계 — 사용자 승인 변경, 구현·검증 완료

```text
공개 h(Child, props) → renderChild           src/component/index.ts
├─ 세 번째 이후 인자 → Child 실행 전에 오류
├─ 직전 activeHookOwner 보관 → null로 설정
├─ try: Child(props ?? {}) → 기존 normalizeComponentResult → VNode[]
└─ finally: 직전 activeHookOwner 복원
```

문자열 h는 `src/component/h.ts`의 기존 요소 h를 `createElementVNode` 별칭으로 재사용해 VNode 하나를 반환한다. 함수 props는 복제·속성/이벤트 분류·children 자동 병합 없이 원본 객체와 객체·콜백 참조를 그대로 전달한다. 생략·undefined·null은 빈 객체로 처리하되 필수 props의 타입 검증은 유지한다. 명시 props.children은 일반 props다. 손자 종료 후에는 직전의 null로 돌아가므로 자식 Hook이 여전히 차단되고, 자식 종료 후에만 부모 문맥으로 돌아간다. 부모 cursor·phase·슬롯은 건드리지 않으며 자식에 beginHooks/endHooks를 호출하지 않는다.

공개 제네릭 오버로드가 필수 props를 검사하고 함수 h는 VNode[]를 반환한다. 생략값을 받는 unknown props 함수 오버로드와 무인자 함수 오버로드도 있다. 내부 `(props: never) => unknown` 및 `as never`는 이질적인 함수 실행 처리를 내부에 한정하며 공개 필수 props를 선택형으로 바꾸지 않는다. 기존 requireHookOwner 오류 문구는 그대로다. 타입 계약은 실행하지 않는 `tests/unit/p2/h.types.ts`를 컴파일해 검증했다.

콜백 props 실행 자체를 금지하는 계약이 아니다. 예를 들어 `Child({ count, onIncrease })`의 본문은 `h("button", { onClick: onIncrease }, count)`를 반환하고, 부모는 `h(Child, { count, onIncrease })`로 호출한다. 버튼 이벤트가 부모 setter에 연결되는 사용을 허용하며 렌더 도중 setter 정책은 변경하지 않는다. 직접 `Child(props)` 자동 감지는 지원하지 않으므로 Hook 차단은 함수 h 경계를 통해 보장한다.

### 전체 생명주기

```mermaid
flowchart TD
    A["startApp(App, container)"] --> B["mount()"]
    B --> C["App 실행: Hook·자식·h()"]
    C --> D["구조 정규화 → VRoot"]
    D --> E["renderChildren → DOM·event 연결"]
    E --> F["필요한 effect 실행"]
    G["사용자 event"] --> H["handler → setter"]
    H --> I["현재 동기 처리 종료"]
    I --> J["update()"]
    J --> K["App 재실행 → 새 VRoot"]
    K --> L["diff"]
    L --> M{"DOM 변경?"}
    M -->|"있음"| N["applyPatch"]
    M -->|"없음"| O["DOM Patch 생략"]
    N --> P["event 연결 갱신"]
    O --> P
    P --> F
    F -->|"setter 호출 가능"| H
```

실선은 승인안의 주요 순서다. 갱신이 성공하면 항상 다음 VDOM으로 교체한다.

### 최초 표시

```text
startApp(App, container)
├─ 루트 FunctionComponent 준비
└─ mount()
   ├─ renderComponent()
   │  ├─ 실행 인스턴스·cursor 준비
   │  ├─ App() 실행 → 사용자 순서대로 Hook·자식·h() 호출
   │  ├─ 반환값 구조 정규화
   │  └─ 실행 종료·오류 시 현재 실행 인스턴스 연결 해제
   ├─ VRoot 연결
   ├─ renderChildren(root, container)
   │  └─ renderNode() → DOM 생성·event 연결
   ├─ currentVDOM = root
   └─ runEffects()
```

### State 변경과 갱신

```text
event → handler → setter(action)
├─ [State 변경 요청 반영]       저장 세부는 개인안 비교 기록 참조
└─ 현재 handler·effect의 동기 처리가 끝난 뒤 갱신으로 연결
   └─ update()                 예약 수단·flag는 구현 단계
      ├─ renderComponent()     기존 hooks 사용, App·자식 재실행·반환값 정규화·문맥 해제
      ├─ 다음 VRoot 연결
      ├─ diff(prev, next)
      ├─ DOM 변경 있음 → applyPatch(); 없으면 DOM Patch만 생략
      ├─ [event 연결 갱신]      요소별 직접 연결, 최신 함수로 맞춤
      ├─ currentVDOM = next    이벤트 동기화 성공 뒤 교체; DOM 변경이 없어도 수행
      └─ runEffects()
```

### Event → State → update 시퀀스

```mermaid
sequenceDiagram
    participant U as 사용자
    participant D as 실제 DOM
    participant H as handler
    participant S as setter
    participant F as 프레임워크
    participant A as App
    participant E as effect

    U->>D: click
    D->>H: 연결된 handler 실행
    H->>S: setter 호출
    S->>F: State 변경 요청
    Note over F: 현재 동기 처리가 끝날 때까지 기다림
    F->>A: update: App 재실행
    A-->>F: h() 결과 → 새 VRoot
    F->>F: diff
    F->>D: 변경이 있으면 applyPatch
    F->>D: event 연결 갱신
    F->>E: 필요한 effect 실행
    E->>S: effect 안에서 setter 호출 가능
    S->>F: 다음 갱신으로 연결
```

### Effect

```text
render 중 useEffect 등록
→ commit 성공
→ runEffects()
   ├─ 실행 대상 확인: hasRun / deps 변경
   ├─ 이전 cleanup
   ├─ 새 effect
   └─ 반환 cleanup 저장
```

effect가 setter를 호출해도 현재 동기 effect 처리 중 다음 update를 중첩 실행하지 않고, 처리가 끝난 뒤 후속 갱신으로 연결한다. 비동기 작업의 완료까지 기다리는 계약은 아니다.

```mermaid
flowchart TD
    A["event 또는 effect의 setter"] --> B["State 변경 요청 처리"]
    B --> C["현재 동기 처리 종료"]
    C --> D["update: App·자식 재실행"]
    D --> E["구조 정규화 → 다음 VRoot"]
    E --> F["Diff → 필요한 DOM Patch"]
    F --> G["event 연결 갱신"]
    G --> H["필요한 effect 실행"]
    H -->|"setter 호출 가능"| A
```

### Hook 기록과 호출 순서

```mermaid
flowchart LR
    A["render 시작<br/>cursor = 0"] --> B["1번째 Hook 호출<br/>hooks[0]"]
    B --> C["2번째 Hook 호출<br/>hooks[1]"]
    C --> D["3번째 Hook 호출<br/>hooks[2]"]
    D --> E["이후 호출..."]
```

- `mount`에서는 slot을 만들고, `update`에서는 기존 slot을 재사용한다.
- `useState`는 현재 값과 setter, `useMemo`는 의존성과 계산 결과, `useEffect`는 실행할 작업과 의존성을 기록한다.
- Hook 호출 순서가 render마다 안정적이어야 같은 slot을 찾을 수 있다.

## 6. 설계 영역별 준비도

| 영역 | 이번 논의의 결과 | 구현·팀 검토로 남기는 것 |
|---|---|---|
| 시작·최초 표시 | startApp → mount → renderChildren, `void` 반환·container 검증·반복 시작 오류 확정 | 정확한 타입 |
| 화면 표현 | 문자열 h→VNode, 함수 h→자식 즉시 실행·정규화된 VNode[] | h 실행 26개·별도 컴파일 타입 검사 통과 |
| Hook 실행 | 루트 소유·kind·개수 검사, 자식 실행·정규화 중 소유자 null과 finally 복원 | hooks 실행 50개 통과. 기존 오류 문구 유지 |
| State 갱신 | 현재 동기 처리 후 다음 update로 연결, 같은 값 생략 확정 | 구체 예약 도구 |
| memo·effect | render 중 계산/등록, commit 후 effect, deps 규칙·다중 effect 순서·오류 중단 확정 | 상세 기록 방식 |
| Event | 요소별 직접 연결, `VNode.events?`·`syncEvents(root)` 확정 | 내부 비교 코드 |
| 변경 없음 | DOM Patch만 생략, event·effect 판단 유지, 다음 VDOM으로 교체 | 세부 구현 |
| 실패 | 발생 단계별 처리 확정(전파·재구성·미실행) | 오류 문구·로그 |
| 데모·레이아웃 | 프레임워크 flow와 분리 | 구체 페이지 구성은 별도 제품 결정 |

### 주요 함수의 입출력과 책임

| 함수·책임 | 입력의 의미 | 결과·다음 단계 |
|---|---|---|
| startApp | 최상위 Component·표시 위치 | 내부 인스턴스 준비와 mount 호출 |
| mount | 준비된 Component·container | 최초 DOM 반영, 비교 기준 VDOM 보관, effect 처리 |
| Component 실행 | 현재 State·사용자 props | h()로 표현한 VNode·배열·빈 값 |
| h 문자열 분기 | 태그·props·children | 텍스트 변환과 자식 구조 정리를 거친 VNode |
| h 함수 분기 | Child·원본 props(생략/null은 빈 객체) | 소유자 null에서 즉시 실행·반환 정규화한 VNode[]; finally 직전 소유자 복원 |
| useState / setter | 초기값 / 새 값·함수형 updater | 호출별 State·setter / 변경 요청과 갱신 연결 |
| useMemo | 순수 계산·의존성 | 최초·변경 시 계산, 같으면 기록된 결과 |
| useEffect | 작업·의존성 | render 중 등록, 성공한 반영 후 실행·정리 |
| update | 이전 VDOM·변경된 State | 새 VDOM 계산 → DOM·event 반영 → effect |
| diff / applyPatch | 이전·다음 VDOM / 변경 명령 | DOM 변경 계산 / 필요한 실제 DOM 수정 |
| event 갱신 책임 | 다음 화면의 함수 참조·대상 DOM | 직접 연결을 최신 상태로 맞춤 |

### 분업용 함수 계약

`[제안]`은 이번 논의에서 이름·경계를 제안했지만 팀 확정 전인 항목이다. 기존 Phase 1 함수와 원문에 명시된 함수는 그대로 표시한다. 정확한 TypeScript 타입·내부 필드·오류 정책은 구현 단계에서 정한다.

#### 이번에 이름을 고정하는 함수

분업 경계에 반드시 필요한 이름만 고정한다. 나머지 helper는 소유 모듈 내부에서 자유롭게 정한다.

| 함수 | 입력 | 출력 | 해야 하는 일 |
|---|---|---|---|
| `startApp(app, container)` | 최상위 Component, 표시할 Element | `void` | 내부 `FunctionComponent` 준비 후 `mount()` 호출 |
| `FunctionComponent(component, container)` | 루트 Component, container | 인스턴스 | hooks·cursor·현재 VDOM·container 보관 |
| `mount()` | 인스턴스 상태 | void 후보 | 최초 실행·DOM 반영·현재 VDOM 보관·effect 처리 |
| `update()` | 인스턴스 상태 | void 후보 | 재실행·Diff·필요한 Patch·event 갱신·effect 처리 |
| `h(tagName, props, ...children)` | 태그, props, 자식 값 | 요소 `VNode` | props 분류, children 구조 정리, 문자열·숫자 → Text VNode |
| `h(Child, props)` | 자식 함수, 그 함수가 요구하는 props | `VNode[]` | 여분 인자 선거부, 소유자 null에서 즉시 실행·반환 정규화, finally 복원 |
| `useState(initialValue)` | 초기값 | `[현재 값, setter]` | State slot 조회·생성, 안정된 setter 제공 |
| `useMemo(calculate, deps)` | 계산 함수, 의존성 | 계산 결과 | `Object.is` 비교 후 재계산 또는 재사용 |
| `useEffect(effect, deps)` | 작업, 의존성 | 없음 | render 중 등록, commit 후 실행 후보 관리 |
| `diff(previousRoot, nextRoot)` | 이전·다음 `VRoot` | `DiffCommand[]` | DOM 데이터 변경 명령 계산 |
| `applyPatch(previousRoot, nextRoot, changes)` | 이전·다음 VRoot, 변경 명령 | 완료된 `nextRoot` | 필요한 실제 DOM 변경 적용 |
| `renderChildren(root, container)` | `VRoot`, container | 없음 | 최초 표시의 전체 DOM 생성 |
| `renderNode(vnode)` | `VNode` | 실제 `Node` | DOM 생성 및 새 DOM event 연결 |
| `syncEvents(root)` | 다음 `VRoot` | 없음 | next 트리를 순회하며 `VNode.events`와 `WeakMap` 기록을 비교해 handler를 추가·교체·제거 |

`syncEvents`는 이번에 새로 고정하는 유일한 내부 경계 이름이다. update가 DOM Patch와 effect 사이에서 event 갱신을 빠뜨리지 않도록 책임을 식별하기 위해 필요하다.

#### 이름을 고정하지 않는 내부 책임

아래는 구현 모듈 안에서 자유롭게 이름을 정할 수 있다. 분업 문서에서 이름을 고정하지 않는다.

- `renderComponent`, `createVRoot`
- `classifyProps`, `normalizeChildren`, `createTextVNode`, `toDomEventName`
- `beginHooks`, `endHooks`, `getHookSlot`, `areHookDepsEqual`
- `scheduleUpdate`, `runEffects`, `bindEvents`
- 오류 처리·복구 함수

이들은 고정된 함수의 내부에서 호출될 수 있지만, 모듈 간 계약 이름으로 사용하지 않는다.

#### h() 세부 계약 — 확정

`h()`에서 구현자가 다시 판단하지 않아야 하는 규칙이다.

| 구분 | 규칙 |
|---|---|
| 첫 인자 | 문자열은 기존 요소 분기다. trim 후 빈 문자열과 문자열/함수가 아닌 값은 오류다. 요소 저장은 `toUpperCase()`를 쓴다(Phase 1 표기). 함수는 아래 즉시 실행 분기다. |
| 함수 첫 인자 | `h(Child, props)`는 즉시 실행·기존 반환 정규화 후 `VNode[]` 반환. 실행·정규화 동안 소유자 null, finally 직전 소유자 복원. 세 번째 이후 인자는 실행 전에 오류다. |
| props 인자 | 두 분기 모두 생략·`null`·`undefined`의 런타임 값은 빈 객체. 함수 props는 원본 객체·내부 객체·콜백 참조 유지, 속성/이벤트 분류 없음. 필수 props 타입 검증 유지. 아래 속성·children 표는 문자열 분기에만 적용한다. |
| 함수 children 정책 | 여분 인자 불허, props.children 자동 병합 없음. 명시한 props.children은 일반 props로 그대로 전달한다. |
| attributes | `class`·`className`은 `class`로 정규화한다. `key`는 Phase 1 계약대로 attributes에 유지하고 실제 DOM에도 렌더링한다. 그 외 값은 `String(value)`로 넣되 boolean은 아래 속성 생략 규칙을 따른다. |
| 속성 생략 | attribute 값이 `null`·`undefined`·`false`면 넣지 않는다. boolean `true`는 `""`로 넣어 Phase 1 스냅샷의 빈 값 표기와 맞춘다. 이 규칙은 properties에는 적용하지 않는다. |
| properties | Phase 1 `propertySchema`를 그대로 쓴다: `INPUT`의 `value`·`checked`·`indeterminate`, `TEXTAREA`의 `value`, `SELECT`의 `value`, `OPTION`의 `selected`. |
| event | `onClick`·`onInput`·`onChange`만 지원하고 각각 `click`·`input`·`change`로 변환한다. 값이 `null`·`undefined`면 연결하지 않는다. 지원 목록 밖 `on*` prop과 함수가 아닌 값은 오류다. |
| children 허용값 | VNode, 배열, 문자열, 숫자, `null`, `undefined`, boolean |
| children 배열 | 재귀적으로 펼친다. 빈 배열은 빈 목록이며 오류가 아니다. |
| children 문자열·숫자 | Text VNode로 변환한다. `""`는 Text VNode를 만들지 않는다. |
| children 제외 | `null`·`undefined`·boolean은 목록에서 제외한다. |
| children 오류 | 허용값이 아닌 값(객체, 함수, DOM Node, Promise 등)은 오류다. |
| Text VNode | `nodeType: 3`, `tagName: null`, `nodeValue: String(value)`, `attributes: []`, `properties: {}`, `childNodes: []`, `dom: null` |
| Component 반환 | VNode, 배열, `null`·`undefined`·boolean, 빈 배열을 허용한다. 배열은 재귀적으로 펼친다. 원시 문자열·숫자는 배열 안에 있어도 오류다. |

문자열 `h()`의 children과 Component 반환은 **텍스트 처리만 다르다.** 문자열 분기는 문자열·숫자를 Text VNode로 바꾸고 Component 반환은 빈 문자열을 포함해 오류로 처리한다. 함수 h의 반환도 기존 Component 반환 규칙을 따른다. 객체·함수·DOM·Promise는 반환 배열 안에서도 오류다. 구조 정리(배열 펼침·빈 값 제외)는 두 경로가 같다.

문자열 분기의 `style`·`dataset` 객체 props와 그 밖의 객체·배열 속성값은 1차에서 지원하지 않고 오류다. 함수 props에는 이 분류를 적용하지 않으므로 객체·콜백을 전달할 수 있다. `disabled` 같은 요소 boolean attribute의 `false`는 속성을 생략한다.

`tagName` 대문자 표기는 **HTML 요소에만** 적용한다. SVG의 `linearGradient`·`clipPath`처럼 대소문자를 구분하는 요소는 1차 범위가 아니다. 지원하려면 tagName 정규화 규칙을 다시 정해야 하며, Phase 1도 같은 제약을 가진다.

#### VNode event 저장 — 확정

```ts
export type VNodeEventMap = Record<string, EventListener>;

interface VNode {
  // 기존 필드 유지
  events?: VNodeEventMap;
}
```

| 구분 | 규칙 |
|---|---|
| 필드 | `events?` 선택 필드. 없으면 event가 없는 노드다. Phase 1 fixture를 고치지 않기 위해 선택으로 둔다. |
| key | DOM 이벤트 이름(`click`). `addEventListener()`에 그대로 전달한다. |
| 값 | 사용자가 `h()`에 넘긴 **원본 함수 참조**. wrapper로 감싸지 않는다. 제거에 같은 참조가 필요하다. |
| 텍스트 VNode | `events`를 만들지 않는다. |
| Diff | `events`를 비교하지 않는다. `linkNode`·`collectNodeChanges` 계약을 바꾸지 않는다. |
| 최초 연결 | `renderNode()`가 새 요소에 연결하면서 `WeakMap<Node, VNodeEventMap>`에 기록한다. |
| 갱신 | `syncEvents(root)`가 next 트리를 순회하며 WeakMap 기록과 비교해 추가·교체·제거한다. |
| 중복 방지 | 새로 만든 노드는 이미 WeakMap에 기록되어 있어 비교 결과가 같음이 된다. |
| 정리 | 요소가 사라지면 WeakMap 항목은 GC 대상이 된다. |

#### 생명주기·State·Hook·실패 — 확정

| 구분 | 규칙 |
|---|---|
| `startApp` 반환 | `void`. 반환값으로 앱을 제어하지 않는다. |
| container 검증 | `Element`가 아니면 오류다. |
| 반복 시작 | 같은 container에 두 번째 `startApp`을 호출하면 오류다. container별 1회 시작을 전제한다. |
| `FunctionComponent` 생성자 | 내부 전용. `hooks: []`, `cursor: 0`, `currentVDOM: null`로 시작한다. 사용자 API로 노출하지 않는다. |
| 현재 VDOM | 갱신이 성공하면 **항상 다음 VDOM으로 교체**한다. DOM 객체는 유지한다. 변경 없음에서도 교체하므로 `events`가 최신으로 유지된다. |
| 같은 값 setter | `Object.is(현재 값, 다음 값)`이 참이면 slot을 쓰지 않고 갱신도 예약하지 않는다. 값 setter와 함수형 updater 모두 적용한다. |
| 갱신 횟수 | 한 번의 사용자 행동이 만드는 갱신 횟수를 보장하지 않는다. 최종 State와 최종 화면의 일치만 보장한다. |
| Hook 소유 | 루트 실행 중에만 Hook 허용. 함수 h의 자식 실행·반환 정규화 중에는 소유자를 null로 비워 세 Hook을 거부하고 finally로 직전 소유자를 복원한다. 부모 cursor·phase는 유지한다. 직접 Child(props) 자동 감지는 지원하지 않는다. |
| Hook 종류 | 같은 위치의 기록 종류가 호출한 Hook과 다르면 오류다. |
| Hook 개수 | `mount` 이후 Hook 개수가 늘거나 줄면 오류다. |
| deps | `useEffect`는 deps를 생략할 수 있고, 생략하면 매 render 실행한다. `useMemo`는 deps가 필수이며 생략·비배열은 오류다. |
| 다중 effect | 호출 순서대로 각각 `이전 cleanup → 새 effect`를 처리한다. |
| 오류 전파 | 오류를 잡지 않는다. `finally`로 Hook 실행 문맥만 해제한다. `mount`는 호출자에게 전파하고, 예약된 `update`는 도착 위치를 보장하지 않는다. |
| effect 오류 | DOM 반영 후 발생한 오류는 전파하고 남은 effect는 실행하지 않는다. |
| `applyPatch` 실패 | 오류를 전파한다. `renderChildren(마지막 성공 VDOM, container)`로 컨테이너를 다시 그려 이전 화면을 복원한다. `syncEvents`·effect는 실행하지 않는다. 현재 VDOM은 마지막 성공 VDOM을 유지한다. |
| 복구 실패 | 재구성 중 오류가 나면 원래 오류를 전파하고 이후 동작을 보장하지 않는다. |
| 최초 `renderChildren` 실패 | 복원할 이전 VDOM이 없으므로 오류만 전파한다. 컨테이너가 부분 상태로 남을 수 있다. |

`applyPatch` 복구는 전체 재생성이므로 포커스·스크롤·비제어 입력 상태를 보존하지 않는다. VDOM의 `properties` 값으로 복원되는 것까지만 보장한다.

#### 상세 후보 계약

아래 표는 구현 참고용이며, `[제안]` 이름을 팀 공통 API로 고정하지 않는다.

#### 진입·생명주기

| 함수 | 입력 | 출력 | 해야 하는 일 |
|---|---|---|---|
| `startApp(app, container)` | 최상위 Component 함수, 표시할 Element | `void` | container를 검증하고 `FunctionComponent`를 준비해 `mount()`를 호출한다. |
| `new FunctionComponent(component, container)` | 루트 Component 함수, 표시할 Element | FunctionComponent 인스턴스 | Component·container·`hooks`·cursor·현재 VDOM을 보관한다. 초기값은 `hooks: []`, `cursor: 0`, `currentVDOM: null`이다. |
| `mount()` | 인스턴스가 가진 Component·container | 없음(void) 후보 | Hook 기록 생성, 최초 Component 실행, VNode·VRoot 생성, `renderChildren()`, 현재 VDOM 보관, effect 처리를 수행한다. |
| `update()` | 인스턴스가 가진 Component·기존 Hook 기록·현재 VDOM | 없음(void) 후보 | Component 재실행, 새 VRoot 생성, `diff()`, 필요한 `applyPatch()`, event 갱신, 현재 VDOM 처리, effect 처리를 수행한다. |
| `[제안] renderComponent(instance)` | FunctionComponent 인스턴스 | 정규화된 `VNode[]` | Hook 실행 대상 연결·cursor 초기화, Component 호출, 반환값 검증·구조 정규화, `finally` 해제를 담당한다. |
| `[제안] createVRoot(nodes)` | `VNode[]` | `VRoot` | `childNodes`에 노드를 담고 `dom: null`인 새 비교 루트를 만든다. |

#### 화면 생성

| 함수 | 입력 | 출력 | 해야 하는 일 |
|---|---|---|---|
| `h(tagName, props, ...children)` | 태그 이름, props 객체, 자식 값들 | 요소 `VNode` 하나 | props를 attribute·property·event로 분류하고, children을 정규화하며 문자열·숫자를 Text VNode로 변환한다. |
| `h(Child, props)` | 자식 함수, 원본 props | `VNode[]` | index.ts에서 분기, 소유자 null에서 즉시 실행·기존 정규화, finally 복원. 문자열 분기의 기존 h.ts 구현은 import 별칭으로 재사용한다. |
| `renderChild(component, props, children)` | 자식 함수, 원본 props, 여분 인자 목록 | `VNode[]` | 현재 index.ts 내부 helper. 여분 인자 선거부·실행/정규화 중 소유자 null·finally 복원. 공개 API가 아니다. |
| `[제안] classifyProps(tagName, props)` | 태그 이름, props | attributes·properties·event 정보 | 기존 태그별 property 규칙, event prop, 일반 attribute, key를 구분한다. |
| `[제안] normalizeChildren(values)` | VNode·배열·빈 값 등 | `VNode[]` | 중첩 배열을 재귀적으로 펼치고 VNode를 유지하며 `null`·`undefined`·boolean을 제외한다. 문자열·숫자의 Text VNode 변환은 담당하지 않는다. |
| `[제안] createTextVNode(value)` | 문자열 또는 숫자 | Text `VNode` | `nodeType: 3`인 텍스트 VNode를 만든다. |
| `[제안] toDomEventName(propName)` | `onClick` 같은 event prop 이름 | `click` 같은 DOM 이벤트 이름 | event prop 이름을 실제 `addEventListener()` 이벤트 이름으로 정규화한다. |

#### Hook

| 함수 | 입력 | 출력 | 해야 하는 일 |
|---|---|---|---|
| `useState(initialValue)` | 초기값 | `[현재 값, setter]` | cursor 위치의 State slot을 mount에서 생성하고 update에서 재사용한다. setter는 자기 slot과 소유 인스턴스를 기억한다. |
| `setter(next)` | 새 값 또는 이전 값 기반 updater | 없음 | 값 또는 updater로 다음 State를 계산해 slot에 반영하고, 현재 동기 처리 후 갱신으로 연결한다. |
| `useMemo(calculate, deps)` | 순수 계산 함수, 의존성 배열 | 계산 결과 | 이전 deps와 `Object.is`로 비교해 재사용하거나 다시 계산하고 결과·deps를 기록한다. |
| `useEffect(effect, deps)` | 실행 작업, 의존성 배열(생략 가능) | 없음 | render 중 실행 후보와 deps를 등록한다. 실제 실행은 성공한 commit 뒤로 미룬다. |
| `[제안] beginHooks(instance)` | 루트 FunctionComponent 인스턴스 | 없음 | 루트 render 시작에만 소유자를 연결하고 cursor를 0으로 초기화한다. 자식에는 호출하지 않는다. |
| `[제안] endHooks(instance)` | 루트 FunctionComponent 인스턴스 | 없음 | 루트 정상 종료·오류 때 소유 연결을 해제한다. 자식은 별도의 finally에서 직전 소유자를 복원한다. |
| `[제안] getHookSlot(kind)` | `state`·`memo`·`effect` 등의 Hook 종류 | 해당 Hook slot | cursor 위치의 기존 slot을 찾거나 mount에서 생성한다. 종류 불일치·개수 변화는 오류다. |
| `[제안] areHookDepsEqual(previousDeps, nextDeps)` | 이전·다음 의존성 | boolean | 길이와 각 값을 `Object.is`로 비교한다. |
| `[제안] scheduleUpdate(instance)` | FunctionComponent 인스턴스 | 없음 | 현재 동기 처리 중 중첩 update를 만들지 않고, 처리가 끝난 뒤 update로 연결한다. 구체 예약 수단은 구현 단계. |
| `[제안] runEffects(instance)` | FunctionComponent 인스턴스 | 없음 | commit 후 실행 대상 effect를 찾아 이전 cleanup → 새 effect → 반환 cleanup 저장을 수행한다. |

#### DOM 반영·event

| 함수 | 입력 | 출력 | 해야 하는 일 |
|---|---|---|---|
| `diff(previousRoot, nextRoot)` | 이전·다음 `VRoot` | `DiffCommand[]` | 기존 Phase 1 계약대로 DOM 데이터 변경 명령을 계산한다. event 함수 변경은 이 명령에 넣지 않는다. |
| `applyPatch(previousRoot, nextRoot, changes)` | 이전·다음 `VRoot`, 정렬된 변경 명령 | 완료된 `nextRoot` | 기존 Phase 1 계약대로 필요한 실제 DOM 변경을 적용하고 참조를 검증한다. |
| `renderChildren(root, container)` | `VRoot`, 실제 컨테이너 | 없음 | 최초 표시에서 기존 자식을 교체하고 `renderNode()`로 DOM을 생성한다. |
| `renderNode(vnode)` | `VNode` | 실제 `Node` | 요소·텍스트 DOM을 만들고, 새 DOM에 event를 직접 연결한다. |
| `[제안] bindEvents(element, vnode)` | 실제 Element, `VNode` | 없음 | 새 DOM에 VNode의 event 함수를 `addEventListener()`로 직접 연결한다. |
| `syncEvents(root)` | 다음 `VRoot` | 없음 | next 트리를 순회하며 WeakMap에 기록된 실제 연결과 비교해 handler를 추가·교체·제거한다. 새 DOM은 `renderNode()`가 이미 연결·기록했으므로 비교 결과가 같음이 된다. DOM 변경이 없어도 수행한다. |

#### 후속 HTML 번역기에서 재사용할 기존 함수

| 함수 | 입력 | 출력 | 해야 하는 일 |
|---|---|---|---|
| `html(strings, ...values)` | tagged template 조각·값 | 후속 번역 결과 | HTML과 event 함수 참조를 보존하는 번역 결과를 만든다. 1차 범위 아님. |
| `parseHTML(html)` | HTML 문자열 | `DocumentFragment` | 기존 Phase 1 함수. 후속 번역 경로에서 임시 DOM을 만든다. |
| `createSnapshot(parsedRoot, eventTable?)` | 임시 DOM, 선택적 event 대응 정보 | `VRoot` | 기존 Phase 1 함수. 후속 번역에서 event 참조를 VNode에 연결하는 확장 후보. |
| `snapshotNode(node, eventTable?)` | DOM 노드, 선택적 event 대응 정보 | `VNode \| null` | 기존 내부 함수. 후속 번역에서 요소별 event 정보를 읽는 확장 후보. |

#### 분업 시 먼저 고정할 인터페이스

- `FunctionComponent`의 `hooks`·`currentVDOM`·`container` 보관 계약
- 오류 정책은 함수 이름보다 **발생 단계와 책임 위치**를 먼저 합의

`startApp` 계약, `FunctionComponent` 초기값, Hook 검사, deps, effect 순서, 오류 전파, `applyPatch` 실패 복구는 위 `생명주기·State·Hook·실패 — 확정`에서 정했다.

`VNode.events` 필드와 `syncEvents(root)` 비교 경계는 위 `VNode event 저장`에서 확정했다.

문자열 `h`의 props 분류·event prop 목록·지원하지 않는 값의 오류와 함수 h의 원본 props 전달·즉시 실행·반환·Hook 경계는 위 `h() 세부 계약`을 따르며 현재 구현·검증을 완료했다.

### 실패 책임 경계 — 확정

```mermaid
flowchart LR
    A["Component·h·Hook·정규화"] -->|"실패"| B["DOM 반영 전 중단"]
    C["Diff"] -->|"실패"| D["DOM 변경 없음<br/>이전 화면 유지"]
    E["최초 renderChildren"] -->|"실패"| F["부분 상태 가능<br/>복원 없음"]
    G["applyPatch"] -->|"실패"| H["마지막 성공 VDOM으로 재구성"]
    I["syncEvents"] -->|"실패"| J["DOM 반영됨<br/>effect 미실행"]
    K["effect·cleanup"] -->|"실패"| L["남은 effect 미실행"]
```

| 발생 위치 | 영향 | 처리 |
|---|---|---|
| Component·h·Hook·정규화 | DOM 반영 전 | 오류 전파. DOM·event·effect 변경 없음. `finally`로 Hook 문맥 해제. 예약 갱신의 렌더 실패는 State·Hook 기록을 복원하지 않으며 현재 VDOM은 마지막 성공 상태 유지(ERR-03 포함) |
| Diff | 실제 DOM 변경 없음 | 오류 전파. 이전 화면 유지 |
| 최초 `renderChildren` | 컨테이너가 부분 상태일 수 있음 | 오류 전파. 복원 없음 |
| `applyPatch` | 일부 DOM 변경 가능 | 오류 전파 후 마지막 성공 VDOM으로 재구성. `syncEvents`·effect 미실행 |
| `syncEvents` | DOM은 반영됨, handler 일부가 이전 상태 | 오류 전파. effect 미실행 |
| effect·cleanup | DOM 반영 후 | 오류 전파. 남은 effect 미실행 |

Phase 1 History 복구를 Phase 2에 그대로 가져오지 않는다. `applyPatch` 복구는 전체 재생성이므로 포커스·스크롤·비제어 입력 상태는 보존하지 않는다.

### 사용자 흐름 대조 결과

- 최초 실행은 사용자 시작 요청부터 DOM·event 연결과 effect까지 연결했다.
- 자식은 함수 h 안에서 즉시 실행·정규화하므로 중간 ComponentVNode·resolve가 필요하지 않다. 별도 자식 인스턴스·key 식별도 없다.
- 텍스트 생성은 h()가 담당하고 Component의 원시 문자열·숫자 반환은 오류다.
- Hook 기록은 render 사이에 유지하고 사용자 호출 순서를 따른다.
- State 변경은 현재 handler·effect의 동기 처리를 중첩 update로 끊지 않는다.
- DOM 변경 없음은 event 갱신·effect 판단 생략을 뜻하지 않는다.
- `FLOW-03`의 'DOM 객체 유지'는 지키고, VDOM 객체는 갱신 성공 시 다음 VDOM으로 교체한다. Phase 1의 VDOM 유지 조건은 History 맥락이므로 Phase 2에 그대로 적용하지 않는다.
- 실패 정책은 위 `실패 책임 경계 — 확정`을 따른다.

이는 문서상 호출 흐름 대조이며 구현·테스트 통과를 뜻하지 않는다.

## 7. 팀 회의 결정 목록

우선순위 순서다. 앞의 결정이 뒤의 구현에 영향을 준다.

**현재 승인안의 결정:** 1차 h(), HTML 번역기 후속, 구조 정규화와 문자열 h의 텍스트 변환, Component 원시 문자열·숫자 반환 오류, 함수 h의 자식 즉시 실행·반환 정규화와 소유자 null/finally 복원·원본 props 전달·여분 인자 선거부, startApp(App, container), event 요소별 직접 연결, 문자열 h의 props 분류·event 3종·children 허용값, startApp `void`·container 검증·반복 시작 오류, VDOM 교체, Hook 검사, deps, effect 순서, 오류 전파, `applyPatch` 실패 복구. 과거 자식 직접 호출(A) 선택은 대체됐다. 직접 호출 자동 감지와 props.children 자동 병합은 지원하지 않는다.

| 순서 | 이번 설계에 남은 일 | 완료 수준 |
|---|---|---|
| 1 | 갱신 흐름 연결 — 순서 확인 | 현재 동기 처리 종료 → update → 필요한 DOM Patch → event 갱신 → effect |
| 2 | event 갱신 연결 — 결정 | update가 필요한 DOM Patch → event 연결 갱신 → effect를 조율; 세부 구현 제외 |
| 3 | 전체 flow 대조·정리 — 수행 | 주요 책임·입출력·분기와 실패 발생 경계를 대조. 실패 정책 확정 |
| 4 | h()·event 저장 계약 — 확정 | 문자열 tagName 대문자·props 분류·children 허용값; 함수 자식 즉시 실행·소유자 차단·원본 props·VNode[]; 기존 이벤트 계약 유지 |
| 5 | 생명주기·State·Hook·실패 — 확정 | startApp 계약, VDOM 교체, Hook 검사, deps, effect 순서, 오류 전파, applyPatch 복구 |

정확한 타입·내부 필드·flag·helper 분리·구체 예약 도구·오류 문구는 이번 논의의 필수 완료 항목에서 제외한다. HTML 문맥·표식·파싱 검증은 후속 목표에 둔다.

입력 요소의 `value`·`checked` 상세, batching 횟수, Hook 오용 정적 분석은 이번 범위에서 다루지 않는다. 전체 흐름에 필요한 책임 경계만 표시하고 상세 계약은 후속으로 남긴다.

### event 갱신 책임의 위치 — 이번 병합 논의에서 결정

기존 Diff의 DOM 데이터 비교 계약을 유지하고, update가 필요한 DOM Patch와 event 함수의 최신 연결을 별도 책임으로 조율한다. DOM 구조·텍스트 변경이 없으면 DOM Patch만 생략하고 event 갱신 판단과 effect 처리는 이어간다. event 연결 갱신은 필요한 DOM 반영 후 effect 실행 전 완료한다. update가 listener 비교·교체를 직접 구현해야 한다는 뜻은 아니다. event 저장은 `VNode.events?`와 `WeakMap<Node, VNodeEventMap>`으로 확정했고, 변경 없음에서도 다음 VDOM으로 교체한다.

## 8. 주의 사항

- 최초 비교 때 승수 문서의 `docs/p2_function_flow.md` 참조 파일은 없었다. 이후 해당 경로의 함수 흐름 문서가 작성됐다. 최초 비교 기록을 현재 파일 부재로 읽지 않는다.
- 도겸 문서의 “확정”은 개인 설계안의 결정이며 팀 통합 합의가 아니다.
- 찬 문서의 결정 중 일부는 이번 논의에서 승인됐지만, 세 문서를 합친 팀 합의로 확대 해석하지 않는다.
- 최초 비교 당시의 미승인 경고를 현재 변경의 미승인으로 읽지 않는다. 현재 자식 경계는 사용자 승인 변경계약이며 계획→관련 문서 동기화→구현·검증 순서다. 문서 동기화 자체는 구현·테스트 통과를 뜻하지 않는다.

### 현재 실행·검토 결과 — 2026-11-11

- 명세·진행표 **41개 모두 통과**. Phase 2 런타임 **100개**(h 26·hooks 50·app 16·errors 8), Phase 1 **193개**로 전체 **26개 파일 293개** 통과다. 주 담당자와 문서 담당자가 `npm run check`를 재실행했고 타입 검사도 통과했다.
- 타입 전용 h.types.ts는 tsconfig의 tests 포함으로 컴파일하고 Vitest의 `tests/**/*.test.ts`에는 포함되지 않는다. 중간 h.types.test.ts의 자명한 함수 존재 확인 테스트는 삭제돼 최종 실행 수에 포함하지 않는다. 이전 77개·270개는 기준선이고 중간 101개·294개도 최종 수치가 아니다.
- 정상·중첩·일반 예외·반환 정규화·세 Hook 오류 뒤 복원과 각 시점 바깥 Hook 거부를 확인했다. ERR-03은 0→1 렌더 실패 때 State 1 유지·DOM 0 동일 참조·Patch/sync/effect 없음, 다음 2 정상 표시를 확인했다. 상세 입력·증거는 [진행표](../docs/p2_test_boards.md)를 따른다.
- 독립 검토 2건의 명세 입력·검증 시점 지적을 보완했다. 명세 검토자 최종 재검토에서 최초 지적 4건 해결·새 핵심 회귀 없음으로 확인됐다. 주 담당자 `npm run build`도 타입 검사+배포용 빌드 성공이다.
- 사용자 브라우저 실화면 검증은 하지 않았다. DOM 증거는 jsdom 자동 테스트다. 직접 Child(props) 자동 감지·Proxy/특수 반복자 전체·새 렌더 도중 setter 정책까지 검증한 것으로 확대하지 않는다. 실패 확인·최소 구현·변이 검사·테스트 결함 구분은 [계획 실행 기록](../docs/p2_component_boundary_plan.md#실행-기록)에 영구 보존했다.
