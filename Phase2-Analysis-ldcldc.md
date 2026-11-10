# Phase 2 요구사항 분석 — 엘디 (ldcldc)

> 요구사항 원문: `resc/phase2.md`
> 팀 통합본: [Phase 2 요구사항 분석 — 팀 통합](Phase2-Analysis-integration)
> 이 문서는 **요구사항 해석까지만** 다룹니다. 설계 결정과 구현 순서는 [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)에서 정리합니다.

## 용어

Phase 2 문서에서 사용하는 용어를 먼저 정리합니다.

| 용어 | 쉬운 의미 |
|---|---|
| Component | 화면 일부를 만드는 함수. 입력(props)을 받아 UI(VDOM)를 반환 |
| Props | 부모가 자식에게 넘기는 읽기 전용 입력 |
| State | 컴포넌트가 기억하는 값. 바뀌면 다시 그려져야 함 |
| Render | 컴포넌트 함수를 다시 호출해 새로운 VDOM을 만드는 것 |
| mount | 컴포넌트를 처음 화면에 붙이는 것 |
| update | 상태 변경 후 다시 렌더링하는 것 |
| Hook | 컴포넌트 함수가 매번 새로 실행돼도 상태·효과·캐시를 기억하게 해주는 슬롯 |
| `useState` | 기억할 값 + 값을 바꾸는 함수 |
| `useEffect` | 화면이 그려진 뒤 실행할 일(구독, 타이머, DOM 조작 등) |
| `useMemo` | 계산 결과를 저장해 두고, 필요할 때만 다시 계산 |

## 1. 요구사항 요약

### 요구사항

- 화면을 재사용 가능한 함수 조각으로 나눌 수 있어야 한다.
- 한 곳의 데이터가 바뀌면 사람이 다시 그리라고 누르지 않아도 화면이 갱신되어야 한다.
- 전체 페이지를 새로 그리지 않고 바뀐 DOM만 갱신하는 것이 목표다.
- 함수가 매번 다시 실행되어도 기억해야 하는 값, 화면 갱신 후 실행할 작업, 계산 결과 캐시를 선언할 수 있어야 한다.
- 개발자는 DOM을 직접 조작하지 않고, 데이터와 함수로 UI를 표현하고 싶어 한다.

### 요구사항에서 정하지 않은 것 — 컴포넌트의 입력과 출력

아래 컴포넌트 입력·출력·children·이벤트 전달·호출 문법은 `resc/phase2.md`에 구체적으로 명시되어 있지 않습니다. 요구사항 분석에서는 확정하지 않고 설계에서 정합니다. → [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)

| 항목 | 정해야 할 내용 |
|---|---|
| 입력 | 컴포넌트는 `props` 객체를 입력받는가? |
| 출력 | VDOM 노드 하나를 반환하는가, VDOM 배열도 허용하는가, 둘 다인가? |
| 자식 전달 | 자식 컴포넌트는 `props.children`으로 전달하는가? |
| 이벤트 전달 | `props.onClick`처럼 callback props로 전달하는가? |
| 호출 문법 | JSX가 없다면 컴포넌트를 함수 호출로 사용하는가, 별도 `h()` 도우미를 두는가? |

이 계약이 정해져야 컴포넌트 API, 자식 구성 방식, key/identity 규칙, 테스트 fixture를 일관되게 정할 수 있습니다.

### Phase 1 → Phase 2에서 바뀌는 것

| 관점 | Phase 1 | Phase 2 | 왜 바뀌는가 |
|---|---|---|---|
| UI의 원천 | HTML 문자열 → 실제 DOM → Snapshot VDOM | 컴포넌트 함수의 반환값 → VDOM | Phase 2는 HTML 편집 도구가 아니라, 코드가 UI를 정의하는 앱 |
| 렌더링 시점 | Patch 버튼을 누를 때 | mount 시, 상태가 바뀔 때 | 상태 변경이 자동 갱신을 일으켜야 함 |
| 상태 | 없음 | 루트 컴포넌트의 State | 화면 사이에 유지되고, 바뀌면 다시 그려야 하는 값 |
| 데이터 흐름 | DOM/입력 요소에서 읽음 | 부모 → 자식 props, 자식 → 부모 callback | 컴포넌트가 데이터를 소유하고 전달 |
| 컴포넌트 | 없음 | 함수형 컴포넌트 | UI를 작은 단위로 나누고 재사용 |
| Hook | 없음 | `hooks` 배열 + 호출 순서 | 함수가 매번 새로 실행되어도 상태·효과·캐시를 기억 |
| 생명주기 | 초기 렌더링, 수동 Patch | mount / update / effect | “처음 그려짐”과 “다시 그려짐” 이후 해야 할 일이 생김 |
| VDOM 갱신 | Snapshot vs 다음 Snapshot Diff | 이전 Render VDOM vs 새 Render VDOM Diff → Patch | Phase 1의 Diff/Patch를 그대로 재사용 |
| 이벤트 | 거의 없음 | 클릭·입력 등 이벤트 props | “동작하는 웹 페이지”가 되려면 사용자 입력이 상태를 바꿔야 함 |
| History/편집기 | HTML 원문과 VDOM 스냅샷 저장 | Phase 2 범위에서 제외 (코어만 재사용) | Phase 1 History는 HTML 편집기 기준이라 Phase 2 요구사항과 별개 |
| 테스트 초점 | DOM Snapshot·Diff·Patch | mount/update, Hook 순서, 상태 전파, effect, 이벤트 | 검증 대상이 “화면 조작”에서 “컴포넌트 생명주기”로 확장 |

### 재사용 경계

#### 그대로 재사용할 수 있는 것

- `VNode`, `VRoot`
- Diff 알고리즘
- Patch의 DOM 반영
- key 기반 자식 매칭
- `renderNode` / `renderChildren`

#### 그대로 재사용하기 어려운 것

- **HTML 편집기 중심 흐름**: Phase 1은 “사람이 HTML을 고치고 Patch”가 중심입니다. Phase 2는 “컴포넌트 함수가 UI를 만들고 상태가 바뀌면 자동 갱신”이 중심입니다.
- **Phase 1 History**: Phase 2의 필수 요구사항이 아닙니다. History 통합은 Phase 2 범위에서 제외합니다. Phase 1 페이지를 별도 데모로 유지할지는 설계·제품 결정입니다.
- **Phase 1 Snapshot**: 실제 DOM을 읽어 VDOM을 만드는 경로는 Phase 2 앱 UI의 주 경로가 아닙니다. 테스트·초기 샘플용으로만 남을 수 있습니다.

> 한 줄 요약: Phase 1은 “HTML을 VDOM으로 바꿔 Diff/Patch하는 도구”였고, Phase 2는 “함수와 상태로 VDOM을 만들고, 상태 변화가 자동으로 Diff/Patch를 일으키는 앱”으로 넘어가는 단계입니다.

## 2. 핵심 개념 해석

- **FunctionComponent**
  - 함수형 컴포넌트를 감싸고 component, `hooks` 배열, `mount()`, `update()`를 제공하는 클래스입니다.

    ```text
    FunctionComponent
    ├─ component: 화면을 구성하는 컴포넌트 함수
    ├─ hooks: []
    ├─ mount()
    └─ update()
    ```

    `component`는 `App`, `Counter`, `TodoList`처럼 화면 일부를 구성하는 함수 중 하나를 가리킵니다.

  - `mount()`는 첫 렌더링을 수행합니다. 컴포넌트 함수를 실행하고, 반환된 VDOM을 실제 화면에 반영합니다.
  - `update()`는 상태 변경 후 재렌더링을 수행합니다. 기존 `hooks` 배열을 유지한 채 컴포넌트 함수를 다시 실행하고, 새 VDOM을 이전 VDOM과 Diff/Patch합니다.
  - `FunctionComponent` 인스턴스를 몇 개 만들지, `mount()` / `update()`를 누가 호출하는지는 요구사항이 아니라 설계에서 정합니다. → [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)
  - 컴포넌트의 출력 형태(VNode 하나 또는 배열)도 요구사항에 명시되어 있지 않습니다. 배열 반환은 5절의 선택지로 남기고, 최종 결정은 설계에서 합니다.
    - 예: `TodoItems`가 `li` 여러 개, `FormField`가 `label`+`input`, `TableRows`가 `tr` 여러 개를 반환
    - 배열을 허용하지 않으면 불필요한 wrapper 태그가 생길 수 있습니다.

- **State**
  - 한 문장으로: **State = 화면이 기억해야 하는 값 + 그 값을 바꾸는 setter + 바뀌면 다시 그리는 규칙**입니다.
  - `useState` 예시:

    ```ts
    const [count, setCount] = useState(0);
    ```

    | 조각 | 의미 |
    |---|---|
    | `count` | 현재 State 값 |
    | `setCount` | State 값을 바꾸는 setter |
    | `0` | 첫 렌더링에서만 사용하는 초기값 |

  - 값이 바뀌면 화면이 갱신되는 흐름:

    ```text
    count = 0
       │
       │ setCount(1) 호출
       ▼
    State 변경 + 재렌더링 예약
       │
       ▼
    컴포넌트 함수 다시 실행 (Render)
       │
       ▼
    새 VDOM vs 이전 VDOM Diff
       │
       ▼
    바뀐 DOM만 Patch
    ```

  - `setCount(1)`은 화면을 즉시 바꾸는 명령이 아니라, 다음 렌더링에 새 State를 반영하고 자동 갱신을 예약하는 요청입니다. 실제 화면 반영은 Render → Diff → Patch 뒤에 일어납니다.
  - queue·scheduler, 동기·비동기, 같은 값 생략 여부는 설계에서 정합니다.

  - `useMemo`와 `useEffect`도 값을 저장하지만 State는 아닙니다.
    - `useMemo` → 계산 결과 캐시
    - `useEffect` → 화면 갱신 후 실행할 일과 cleanup 정보

  - Phase 2에서는 루트 컴포넌트의 `useState` 값들이 앱 State가 되고, 자식 컴포넌트는 그 값을 props로 받습니다.

- **Hooks (useState/useEffect/useMemo)**
  - Hook은 컴포넌트 함수가 매 렌더링마다 새로 실행되어도 상태·효과·캐시를 기억하게 해주는 API입니다.
  - 왜 필요한가: 함수는 호출될 때마다 새 실행 컨텍스트를 가지므로, 이전 렌더링의 값을 어딘가에 저장해야 합니다.
  - Hook은 호출 순서로 구분되므로 렌더링마다 같은 순서로 호출되어야 합니다.
  - Hook은 `useState`·`useEffect`·`useMemo` 함수의 배열이 아닙니다. 컴포넌트가 호출한 Hook 기록이 순서대로 쌓이는 목록입니다.
  - Hook 호출 하나가 저장 칸 하나를 차지합니다. 다음 렌더링에서도 같은 순서로 호출해야 같은 칸을 다시 찾을 수 있습니다.
  - `useState`: 기억할 값과 그 값을 바꾸는 setter를 제공합니다.
  - `useEffect`: 화면이 그려진 뒤 실행할 일과 cleanup을 제공합니다.
  - `useMemo`: 의존성이 바뀌지 않으면 이전 계산 결과를 재사용합니다.

Hook 호출 기록은 호출 순서대로 한 칸씩 쌓입니다.

| 호출 순서 | Hook | 기억하는 것 |
|---|---|---|
| 0 | `useState` | 현재 값, setter |
| 1 | `useEffect` | 의존성, cleanup, 실행 정보 |
| 2 | `useMemo` | 의존성, 이전 계산 결과 |

> 위 표는 이해를 돕기 위한 **예시**입니다. `hooks` 배열의 길이나 인덱스별 Hook 종류는 고정되어 있지 않습니다. 인덱스 0, 1, 2에 항상 `useState`, `useEffect`, `useMemo`가 들어간다는 뜻이 아닙니다.

- Hook을 호출한 순서대로 칸이 하나씩 생깁니다.
- `useState`를 두 번 호출하면 0번과 1번이 모두 state 칸이 됩니다.
- `useMemo`를 호출하지 않으면 memo 칸은 생기지 않습니다.
- Hook을 하나도 호출하지 않으면 `hooks` 배열은 비어 있습니다.

예를 들어:

```text
useState → useState → useEffect
```

를 호출하면:

```text
hooks = [state, state, effect]
```

가 됩니다.

다음 렌더링에서 호출 순서가 달라지면 같은 칸을 찾지 못합니다. 그래서 Hook은 항상 같은 순서로 호출되어야 합니다.

### `useEffect` / `useMemo` 요약

| Hook | 실행 시점 | 목적 | 의존성 |
|---|---|---|---|
| `useEffect` | Render/Commit 이후 | 타이머·구독·DOM 조작 같은 부수효과 | deps가 바뀌면 cleanup 후 재실행, `[]`이면 mount 1회, 없으면 매 렌더 |
| `useMemo` | Render 중 | 계산 결과 캐시 | deps가 같으면 이전 값 재사용, 다르면 재계산 |

> `useEffect`와 `useMemo`의 의존성 비교는 `Object.is`를 기본으로 합니다.

#### `useEffect`

```ts
useEffect(() => {
  const id = setInterval(() => {
    console.log('1초');
  }, 1000);

  return () => clearInterval(id);
}, []);
```

- 렌더링 결과를 계산하는 Hook이 아니라, **화면 갱신 후 실행할 일**을 등록하는 Hook입니다.
- 렌더링 중에는 콜백을 등록만 하고, DOM Commit 이후 실행합니다.
- cleanup 함수는 다음 effect 전에 실행합니다.
- unmount cleanup은 원문에 `unmount()`가 없으므로 Phase 2 필수가 아닙니다. 필요하면 설계에서 제거 경로와 함께 정합니다.
- effect 안에서 `setState`를 호출하면 새 렌더링을 예약할 수 있습니다.

#### `useMemo`

```ts
const visibleItems = useMemo(() => {
  return items.filter(item => item.includes(keyword));
}, [items, keyword]);
```

- 의존성이 같으면 이전 계산 결과를 재사용합니다.
- 의존성이 바뀌면 Render 중 다시 계산합니다.
- State가 아니며, 스스로 렌더링을 일으키지 않습니다.
- 비싼 계산이나 참조 identity 유지가 필요할 때 사용합니다.
- 콜백은 순수해야 하며, `setState`나 API 호출 같은 side effect를 넣지 않습니다.

## 3. 제약조건 해석

- **"Hook은 최상위 컴포넌트에서만"**
  - 원문의 “최상위 컴포넌트”를 State 줄의 “(루트 컴포넌트)”와 같은 의미로 해석합니다.
  - Hook은 루트 컴포넌트에서만 사용하고, 자식 컴포넌트는 Hook 없이 props만 사용합니다.
  - 컴포넌트 함수는 App, Header, TodoList, TodoItem, Footer처럼 여러 개일 수 있지만, State와 Hook을 소유하는 루트는 App 하나입니다.
  - `FunctionComponent` 인스턴스를 몇 개 만들지는 요구사항이 아니라 설계 선택입니다. 우리 설계는 루트 하나를 선택합니다. → [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)

    ```text
    App (루트 컴포넌트, State/Hook 소유)
    ├─ Header(props)
    ├─ TodoList(props)
    │  ├─ TodoItem(props)
    │  └─ TodoItem(props)
    └─ Footer(props)
    ```

- **"State는 루트에서만 관리, 자식은 순수 함수(Lifting State Up)"**
  - State의 소유와 변경은 루트 컴포넌트인 App 하나에서만 담당합니다.
  - 자식 컴포넌트는 props만 읽고, 자식에서 발생한 이벤트는 부모가 내려준 callback props를 통해 루트 State 변경을 요청합니다.
  - State 변경 → 루트 update → App과 자식 컴포넌트 함수 재실행 → 새 VDOM → Diff/Patch 순서로 반영합니다.
  - 자식은 State를 가지지 않으므로 같은 props에 대해 같은 VDOM을 반환하는 순수 함수로 작성합니다.
  - 컴포넌트 함수는 여러 개이고, State를 소유하는 루트는 App 하나입니다.

- **Hook 저장 구조와 검사**
  - 요구사항 경계: `hooks` 배열은 Hook 호출 기록을 호출 순서대로 저장하고, 각 Hook 호출은 독립된 저장 공간을 가집니다.
  - Hook 호출 순서는 렌더링마다 안정적이어야 하며, 조건문·반복문·early return으로 순서가 바뀌는 사용은 지원하지 않습니다.
  - slot 구조, cursor, kind 검사, 배열 크기 검사, 오류 정책은 설계에서 정합니다. → [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)

## 4. 설계로 넘긴 항목

아래 항목은 요구사항 분석에서 확정하지 않고 [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)에서 정합니다.

- `FunctionComponent` 인스턴스 수와 `mount()` / `update()` 호출 주체
- Hook slot의 구체적 형태, cursor, kind·배열 크기 검사, 오류 정책
- `setState` 호출 구조, 동기·비동기, 같은 값 생략, Batching 경계
- 컴포넌트 반환 형태(단일 VNode·배열), children flatten, key, `h()`/JSX
- 컴포넌트 identity/key, 이벤트 prop·위임, controlled input
- `useEffect`/`useMemo` 실행 시점, cleanup 저장, 의존성 비교 구현
- 최종 데모 페이지 선택
- Phase 1 페이지를 별도 데모로 유지할지

> Phase 1 History 통합은 Phase 2 요구사항 범위에서 제외합니다.

## 5. 의문점 / 토론 거리

아래 항목은 아직 확정되지 않은 설계 질문입니다. Phase 2 구현 전에 팀 또는 클라이언트와 확인이 필요합니다.

### 컴포넌트 계약

- 컴포넌트는 VNode 하나를 반환하는가, VNode 배열도 허용하는가?
- VNode 배열을 허용하면 부모의 `childNodes`에 어떻게 평탄화해 넣는가?
- 컴포넌트 호출은 직접 함수 호출인가, `h()` 도우미인가?
- JSX 문법을 쓰기 위한 빌드 변환 설정을 도입할 것인가, JSX 없이 `h()` 호출로 작성할 것인가?
- `h()`를 쓴다면 첫 인자 구분, children flatten, `null`/`false`/문자열 처리, key 위치를 어떻게 정하는가?
- 자식은 `props.children`으로 전달하는가?
- 이벤트 콜백은 `props.onClick`처럼 전달하는가?

> 컴포넌트 반환 형태는 설계안에서 VNode 배열 허용(B안)으로 제안했습니다. → [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc)

### 컴포넌트 정체성

- 다시 렌더링할 때 이전 VDOM과 새 VDOM을 무엇으로 대응시키는가?
  위치, key, 컴포넌트 함수 identity 중 무엇을 기준으로 하는가?
- 목록 순서가 바뀌어도 같은 컴포넌트의 DOM을 재사용해야 하는가?
- key는 VDOM 노드에 두는가, 컴포넌트 호출부에 두는가?

### State와 Hook의 범위

- State와 Hook은 루트 컴포넌트에서만 사용하는 것으로 확정했습니다. (3절 참고)
- 남은 질문: Hook 호출 순서가 바뀌거나 조건문 안에서 호출되면 오류·경고·무시 중 무엇으로 처리하는가?

### 상태 변경

- `setState`가 다음 렌더링에 상태를 반영하고 자동 갱신을 일으키는 것은 요구사항입니다.
- queue·scheduler, 동기·비동기 방식은 설계에서 정합니다.
- 한 이벤트에서 `setState`를 여러 번 호출하면 Batching하는가?
- 같은 값을 설정하면 렌더링을 생략하는가?
- `setState(prev => next)` 같은 함수형 업데이터를 지원하는가?
- 상태 객체는 불변으로 다루는가? 얕은 비교인가, 참조 비교인가?

### 이벤트

- 클릭·입력 이벤트를 VDOM의 props로 표현하는가?
- 실제 DOM에 `addEventListener`를 붙이는가, 루트에서 이벤트 위임을 하는가?
- 이벤트 핸들러가 바뀔 때 이전 핸들러를 제거하는가?
- controlled input에서 입력 커서·포커스를 어떻게 유지하는가?
- 이벤트 발생 → 상태 변경 → 재렌더링 순서를 어떻게 보장하는가?

### `useEffect`

- mount 후 언제 실행하는가?
- update 후 DOM Patch가 끝난 뒤 실행하는가?
- 의존성 배열이 없을 때와 빈 배열일 때의 의미는 무엇인가?
- cleanup은 다음 effect 전에 실행한다. unmount cleanup을 범위에 포함하는가? (원문에 `unmount()` 없음)
- effect 안에서 `setState`를 호출하면 다시 렌더링을 예약하는가?
- effect 실행 중 오류가 나면 어떻게 처리하는가?

### `useMemo`

- 의존성이 같으면 이전 계산 결과를 재사용하는가?
- 의존성 비교는 `Object.is`를 기본으로 한다. 구현 방식만 설계에서 정한다.
- `useMemo`는 성능 최적화일 뿐 값의 정확성을 보장하지 않는다는 점을 문서화할 것인가?

### Phase 1 UI·History와의 관계

- Phase 1의 HTML 편집기와 History는 Phase 2 필수 요구사항이 아닙니다.
- Phase 2 앱은 Phase 1 편집기와 별개의 사용자 흐름으로 봅니다.
- History 통합은 Phase 2 범위에서 제외합니다.
- Phase 1 페이지를 별도 데모로 유지할지는 설계·제품 결정입니다.

### 최종 데모

- “동작하는 웹 페이지”를 무엇으로 증명하는가?
  카운터, Todo 목록, 폼, 타이머 중 무엇인가?
- 어떤 사용자 입력과 상태 변화를 필수 수용 기준으로 삼는가?

## 6. 예상 엣지 케이스

- 여러 상태: 한 상태를 변경해도 다른 상태는 섞이거나 초기화되지 않고 기존 값을 유지한다.
- 같은 값으로 변경: 표시되는 상태는 유지된다. 갱신 생략을 필수로 보장할지는 정하지 않는다.
- 연속 변경: 상태 변경이 이어질 때 최종 상태와 화면이 일치해야 한다.
- 자식 `props`: 최상위 상태가 변경될 때 그 값을 사용하는 자식 화면도 갱신된다.
- Hook 의존성: `useEffect`와 `useMemo`에서 의존하는 값이 바뀌지 않거나 바뀌는 경우를 각각 다룬다.
- 화면 변경이 없는 경우: 상태는 변경됐지만 결과 화면이 같을 때 Phase 1의 변경 없음 처리를 유지한다.
- Hook 순서: 조건문·반복문·early return으로 Hook 순서가 바뀌면 올바른 상태를 보장하지 않는다.
