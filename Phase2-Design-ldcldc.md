# Phase 2 설계안 — 도겸 (ldcldc)

> 상태: **초안**
> 요구사항 분석: [Phase 2 요구사항 분석 — 도겸](Phase2-Analysis-ldcldc)
> 요구사항 원문: `resc/phase2.md`
> 팀 선택 / 선택 구현 / 미정 항목: 14장

## 부록 A. Function flow를 위한 인터페이스

> 함수 시그니처와 타입은 구현 전 계약을 설명하기 위한 초안이다. 실제 파일명·이름은 구현에서 조정할 수 있다.
> Diff/Patch에는 component VNode를 확장한 뒤의 순수 host/text VNode 트리만 전달한다.
> 이 부록은 나중에 별도 문서로 분리할 수 있다.

### A.0 인터페이스 역할 요약

| 영역 | 인터페이스 | 역할 |
|---|---|---|
| A.1 | `RenderValue` | 컴포넌트 반환/h() children으로 들어올 수 있는 raw 값 |
| A.1 | `RenderOutput` | 정규화 후 `RenderNode[]` |
| A.1 | `ResolvedOutput` | resolve 후 순수 `VNode[]`. Diff/Patch 입력 |
| A.1 | `ComponentVNode` | 컴포넌트 경계를 나타내는 render 노드 |
| A.1 | `RenderNode` | `VNode` 또는 `ComponentVNode` |
| A.2 | `FunctionComponent` | 루트 인스턴스. hooks/currentRoot/container 관리 |
| A.3 | `StateSlot` | State 값, 업데이트 queue, setter |
| A.3 | `EffectSlot` | commit된 effect deps/cleanup/hasRun |
| A.3 | `PendingEffect` | 현재 렌더에서 등록한 effect/deps |
| A.3 | `MemoSlot` | memo deps/cache |
| A.4 | `scheduleUpdate` | update 필요 표시 |
| A.4 | `flushUpdate` | 예약된 update 실행 |
| A.4 | `runBatched` | 이벤트 핸들러 batching |
| A.5 | `renderComponent` | 컴포넌트 실행 + children 정규화 |
| A.5 | `resolveComponents` | `ComponentVNode`를 `VNode`로 확장 |
| A.5 | `createRoot` / `AppRoot` | 공개 진입점과 root handle |
| A.5 | `mount` / `update` (internal) | 렌더 파이프라인 실행 |
| A.6 | event adapter | 이벤트 연결/교체/해제 경계 |
| A.7 | `syncInputValue` | controlled input 값/커서/IME 동기화 |
| A.8 | `runEffects` / `cleanupEffect` | effect 실행/cleanup |
| A.8 | `handleRuntimeError` | 런타임 오류 정책 |
| A.8 | `invariant` | 불변식 위반 시 항상 throw |
| A.9~A.10 | function flow | 최소/상세 호출 흐름 |

> 상세 동작 설명은 각 항목과 설계 본문을 참고한다.

### A.1 Render 타입

```ts
type Props = Record<string, unknown>;

type RenderNode = VNode | ComponentVNode;

type RenderValue =
  | RenderNode
  | string
  | number
  | boolean
  | null
  | undefined
  | RenderValue[];

type RenderOutput = RenderNode[];
type ResolvedOutput = VNode[];

type ComponentFunction = (props: Props) => RenderValue;

type ComponentVNode = {
  kind: 'component';
  component: ComponentFunction;
  props: Props;
  key?: string;
  rendered: ResolvedOutput | null;
  instance: FunctionComponent | null;
};

function normalizeChildren(values: RenderValue[]): RenderOutput;
```

- `VNode`는 Phase 1의 host/text VNode를 그대로 사용한다.
- `RenderNode`는 `VNode` 또는 `ComponentVNode`다.
- `ComponentVNode`는 “이 subtree는 이 컴포넌트가 만들었다”는 경계다.
- `RenderValue`는 컴포넌트가 반환하거나 `h()` children으로 들어올 수 있는 **raw 값**이다.
  - `VNode`, `ComponentVNode`, `string`, `number`, `boolean`, `null`, `undefined`, 중첩 배열 포함
- `RenderOutput`은 `normalizeChildren()` 이후의 **`RenderNode[]`**다.
- `ResolvedOutput`은 `resolveComponents()` 이후의 **순수 `VNode[]`**이며, Diff/Patch에 전달한다.
- `rendered`는 resolve 단계에서 `ResolvedOutput`으로 채운다.
- `instance`는 지금은 `null`이고, 나중에 자식 Hook을 허용할 때 사용한다.
- host VNode의 `childNodes`에 component VNode가 들어갈 수 있는 render 단계와, 순수 VNode만 받는 Diff/Patch 단계를 구분한다.

### A.2 FunctionComponent

```ts
class FunctionComponent {
  component: ComponentFunction;
  hooks: HookSlot[];
  currentRoot: VRoot | null;
  container: Element | null;

  mount(container: Element): void;
  update(): void;
}
```

- 공개 진입점은 `createRoot(component).render(container)`다.
- `FunctionComponent.mount()` / `update()`는 내부 메서드다.
- 지금은 루트 인스턴스 하나만 만든다.
- `currentRoot`는 resolve가 끝난 host/text VRoot를 가리킨다.
- 자식 component VNode는 `instance: null`로 두고, 향후 확장 지점으로 남긴다.

### A.3 Hook slot

```ts
type HookSlot = StateSlot | EffectSlot | MemoSlot;

type StateAction =
  | unknown
  | ((prev: unknown) => unknown);

type StateSlot = {
  kind: 'state';
  value: unknown;
  queue: StateAction[];
  setter: (action: StateAction) => void;
};

type EffectSlot = {
  kind: 'effect';
  deps: unknown[] | null;
  cleanup: (() => void) | null;
  hasRun: boolean;
};

type PendingEffect = {
  slot: EffectSlot;
  effect: () => void | (() => void);
  deps: unknown[] | null;
};

type MemoSlot = {
  kind: 'memo';
  deps: unknown[] | null;
  value: unknown;
  hasValue: boolean;
};
```

- `hookCursor`와 `currentInstance`는 렌더링 중인 인스턴스를 가리키는 모듈 상태로 둔다.
- `useState` setter는 자신의 `StateSlot`에 귀속된다.
- `EffectSlot` / `PendingEffect`의 상세 동작은 10.1을 참고한다.

### A.4 Scheduler

```ts
function scheduleUpdate(): void;
function flushUpdate(): void;
function runBatched(
  handler: (event: Event) => void,
  event: Event
): void;
```

- `batchDepth`와 `pendingUpdate`로 이벤트 단위 Batching을 관리한다.
- 이벤트 핸들러 종료 시 `flushUpdate()`를 호출한다.
- 이벤트 밖 setState는 즉시 flush한다.

### A.5 Render pipeline

```ts
function renderComponent(instance: FunctionComponent): RenderOutput;
function resolveNode(node: RenderNode): ResolvedOutput;
function resolveComponents(nodes: RenderOutput): ResolvedOutput;

function createRoot(component: ComponentFunction): AppRoot;

type AppRoot = {
  render(container: Element): void;
  unmount?(): void; // 선택 구현(C)
};
```

- `renderComponent()`: 컴포넌트 함수 실행 + children 정규화
- `resolveNode()`: component VNode를 확장하고 host/text VNode로 변환
- `resolveComponents()`: 배열을 재귀적으로 resolve
- `createRoot()`: 공개 진입점. `AppRoot`를 만들고 루트 인스턴스를 소유한다.
- `AppRoot.render()`: `FunctionComponent`를 생성하고 내부 `mount()`를 호출한다.
- `AppRoot.render()`는 1회만 허용하고, 두 번째 호출은 invariant 오류로 처리한다.
- `FunctionComponent.mount()`: render → resolve → DOM 반영 → effect
- `FunctionComponent.update()`: render → resolve → Diff → Patch → effect
- `mount()` / `update()`는 외부에 노출하지 않는 내부 메서드다.

### A.6 Event adapter

```ts
type EventMap = Record<string, EventListener>;

function attachEvents(dom: Element, events: EventMap): void;
function updateEvents(
  dom: Element,
  prev: EventMap,
  next: EventMap
): void;
function detachEvents(dom: Element, events: EventMap): void;
```

- Patch는 이 인터페이스만 호출한다.
- 내부 구현은 팀 선택에 따라 직접 listener 또는 루트 위임으로 둔다.
- `onClick` → `click` 매핑은 이 adapter에서 처리한다.

### A.7 Controlled input

```ts
function syncInputValue(
  element: HTMLInputElement | HTMLTextAreaElement | HTMLSelectElement,
  nextValue: string
): void;

function mapSelection(
  oldValue: string,
  newValue: string,
  start: number,
  end: number
): [number, number];
```

- `syncInputValue()`는 같은 값 skip, IME 보류, selection 저장·복원을 담당한다.
- composition 상태와 pending 값은 element별로 보관한다.
- selection을 지원하지 않는 input type과 `select`는 커서 복원을 건너뛴다.

### A.8 Effect / 오류

```ts
function runEffects(pending: PendingEffect[]): void;
function runEffect(pending: PendingEffect): void;
function cleanupEffect(slot: EffectSlot): void;
function handleRuntimeError(
  error: unknown,
  isDev?: boolean
): void;
function invariant(
  condition: boolean,
  message: string
): asserts condition;
```

- `runEffects()`는 Commit 이후 `PendingEffect[]`를 순서대로 처리한다.
- 실행 여부는 `!slot.hasRun || slot.deps === null || depsChanged(slot.deps, pending.deps)`로 정한다.
- `depsChanged()`는 deps를 `Object.is`로 요소별 비교한다.
- `runEffect()`는 pending effect를 실행하고, cleanup과 deps/hasRun을 slot에 반영한다.
- `cleanupEffect()`는 이전 cleanup을 실행하고 `slot.cleanup = null`로 만든다.

- `invariant()`는 프레임워크 불변식 위반에 사용하고 항상 throw한다.
- `handleRuntimeError()`는 effect/cleanup/이벤트 핸들러 오류에 사용한다.
- 개발 모드에서는 throw, 배포 모드에서는 `console.error`.

### A.9 최소 function flow

> 이 흐름은 최소 골격이다. 전체 function flow는 이벤트/오류/effect/controlled input 분기를 추가해 별도 문서로 작성한다.

```text
const root = createRoot(component)

root.render(container)
├─ rootInstance = new FunctionComponent(component)
├─ rootInstance.mount(container)
│  ├─ renderComponent(rootInstance)
│  ├─ resolveComponents(...)
│  ├─ renderChildren(VRoot, container)
│  └─ runEffects(pendingEffects)
└─ return root

setState(action)
├─ slot.queue.push(action)
├─ scheduleUpdate()
└─ 이벤트 핸들러 종료
   └─ flushUpdate()
      └─ rootInstance.update()
         ├─ renderComponent(rootInstance)
         ├─ resolveComponents(...)
         ├─ diff(prevRoot, nextRoot)
         ├─ applyPatch(...)
         └─ runEffects(pendingEffects)
```

### A.10 상세 function flow

> A.9가 최소 happy path라면, A.10은 주요 분기와 내부 단계를 붙인 상세 흐름이다.

#### 1. createRoot / render

```text
const root = createRoot(component)

root.render(container)
├─ rootInstance = new FunctionComponent(component)
├─ rootInstance.container = container
├─ rootInstance.mount(container)
│  ├─ renderComponent(rootInstance)
│  │  ├─ currentInstance = rootInstance
│  │  ├─ hookCursor = 0
│  │  ├─ output = rootInstance.component({})
│  │  └─ return normalizeChildren([output])
│  ├─ resolved = resolveComponents(renderNodes)
│  ├─ nextRoot = { childNodes: resolved, dom: container }
│  ├─ renderChildren(nextRoot, container)
│  ├─ rootInstance.currentRoot = nextRoot
│  └─ runEffects(pendingEffects)
└─ return root
```

#### 2. setState / Batching

```text
setState(action)
├─ slot.queue.push(action)
├─ scheduleUpdate()
│  ├─ pendingUpdate = true
│  └─ batchDepth === 0 ? flushUpdate() : return
└─ runBatched finally
   ├─ batchDepth--
   └─ batchDepth === 0 && pendingUpdate ? flushUpdate()
```

```text
flushUpdate()
├─ if (!pendingUpdate) return
├─ pendingUpdate = false
└─ rootInstance.update()
   ├─ prevRoot = rootInstance.currentRoot
   ├─ renderComponent(rootInstance)
   ├─ resolved = resolveComponents(...)
   ├─ nextRoot = { childNodes: resolved, dom: prevRoot.dom }
   ├─ changes = diff(prevRoot, nextRoot)
   ├─ applyPatch(prevRoot, nextRoot, changes)
   ├─ rootInstance.currentRoot = nextRoot
   └─ runEffects(pendingEffects)
```

```text
queue 처리
→ finalState 계산
→ Object.is(prevState, finalState)
   ├─ true  → Render 생략
   └─ false → Render
```

#### 3. Component resolve

```text
resolveNode(node)
├─ node.kind === 'component'
│  ├─ output = node.component(node.props)
│  ├─ children = normalizeChildren([output])
│  ├─ rendered = resolveComponents(children)
│  ├─ node.rendered = rendered
│  └─ return rendered
└─ node is VNode
   ├─ text → return [node]
   └─ host → childNodes를 재귀 resolve → return [resolved host]
```

```text
resolveComponents(nodes)
└─ nodes.flatMap(resolveNode)
```

#### 4. Hook 흐름

```text
renderComponent(instance)
├─ currentInstance = instance
├─ hookCursor = 0
├─ instance.component()
│  ├─ useState  → StateSlot 조회/생성
│  ├─ useEffect → EffectSlot 조회/생성 + pendingEffects.push
│  └─ useMemo   → MemoSlot 조회/생성
└─ Hook 검사
   ├─ cursor > hooks.length → throw
   ├─ kind 불일치 → throw
   └─ cursor !== hooks.length → throw
```

#### 5. Diff / Patch

```text
diff(prevRoot, nextRoot)
├─ collectChildChanges
│  ├─ findChildMatches
│  ├─ collectNodeChanges
│  └─ collectMoveChanges
└─ orderChanges
```

```text
applyPatch(prevRoot, nextRoot, changes)
├─ for change of changes
│  ├─ replace → 새 DOM 생성 + replaceChild
│  ├─ update  → text/attributes/properties 갱신
│  ├─ insert  → 새 DOM 생성 + insertBefore
│  ├─ remove  → removeChild
│  └─ move    → insertBefore
└─ assertAllLinked
```

#### 6. Effect

```text
runEffects(pendingEffects)
├─ for pending of pendingEffects
│  ├─ slot = pending.slot
│  ├─ shouldRun = !slot.hasRun
│  │               || slot.deps === null
│  │               || depsChanged(slot.deps, pending.deps)
│  ├─ if (!shouldRun) continue
│  ├─ cleanupEffect(slot)
│  ├─ runEffect(pending)
│  └─ slot.deps = pending.deps
│     slot.hasRun = true
└─ clear pendingEffects
```

#### 7. Controlled input

```text
input 이벤트
→ runBatched
→ onInput handler
→ setState(event.target.value)
→ flushUpdate
→ update
→ diff에서 value property 변경 감지
→ applyPatch → updateProperties
→ syncInputValue(element, nextValue)
   ├─ 같은 값 → return
   ├─ IME 조합 중 → pending 저장
   ├─ selection 저장
   ├─ value 대입
   └─ selection 복원
```

#### 8. 오류

```text
invariant(condition, message)
├─ false → throw
└─ true  → continue

runtime error (effect / cleanup / event handler)
├─ 개발 모드 → throw
└─ 배포 모드 → console.error
```

## 1. 설계 목표와 범위

- 요구사항 분석에서 넘어온 설계 항목을 구현 가능한 계약으로 구체화한다.
- Phase 1의 VNode/Diff/Patch를 재사용하고, 컴포넌트 Render 결과를 그 위에 연결한다.
- Hook slot, `setState` queue/scheduling, `useEffect`/`useMemo` 실행 시점을 정한다.
- 이 문서는 확정 설계가 아니라 팀 비교·머지를 위한 제안이다.

## 2. 요구사항 분석에서 넘어온 항목

| 항목 | 이 설계에서 다루는 곳 | 상태 |
|---|---|---|
| `FunctionComponent` 인스턴스 수 | 3절 | 확정: 루트 하나 |
| 공개 진입점 / root handle | 6·A.5 | `createRoot(component).render(container)` 확정 |
| Hook slot/cursor/kind·배열 크기 검사/오류 | 7절 | 확정 |
| `setState` queue/scheduler/동기·비동기/Batching | 8절 | 이벤트 단위 Batching, `Object.is` 생략, 불변 상태 규칙 확정 |
| 컴포넌트 반환 형태·children·key·`h()`/JSX | 4절 | VNode 배열 반환 확정 |
| 컴포넌트 API/identity/이벤트/controlled input | 5·9절 | 컴포넌트 경계 호출 모델 확정, 이벤트 연결 방식은 팀 선택, controlled input 표준 확정 |
| `useEffect`/`useMemo` 실행 시점·비교 구현 | 10절 | 확정 |
| 오류 정책 | 11절 | 확정 |
| Phase 1 History 통합 | 12절 | 범위 제외 |
| 최종 데모·Phase 1 페이지 유지 | 12절 | 미정 |

## 3. FunctionComponent와 인스턴스

### 3.1 결정

- 요구사항: State와 Hook은 최상위(루트) 컴포넌트에서만 사용·관리한다. 자식은 State/Hook 없이 `props`만 쓰는 순수 함수다.
- 설계 선택: `FunctionComponent` 인스턴스는 앱 전체에 **루트 하나**만 만든다. `hooks` 배열도 하나다.
- `mount()` / `update()`는 프레임워크 내부에서 호출한다. 사용자 코드는 직접 호출하지 않는다.
- 공개 진입점은 `createRoot(component).render(container)`이며, `AppRoot`가 루트 인스턴스 생성을 담당한다.
- 이 선택은 요구사항이 아니라 설계 선택이다. 다른 설계안이 인스턴스를 여러 개 두어도 요구사항 위반은 아니다.
- 구분할 것: “Hook은 루트 컴포넌트 함수에서만 호출한다”는 **호출 위치 제약**이고, “`FunctionComponent` 객체를 몇 개 만드는가”는 **구현 구조**다. 우리는 전자를 지키면서 후자를 루트 하나로 단순화한다.
- `h(Component, props)`는 component VNode 경계를 만들지만, 지금은 자식마다 `FunctionComponent` 인스턴스를 만들지 않는다. 나중에 자식 Hook을 허용할 때 이 경계에 인스턴스를 붙인다.

### 3.2 인스턴스를 미리 만들지 않는 이유

- Hook과 State를 쓰는 컴포넌트가 루트 하나뿐이다.
- 자식은 순수 함수라 `hooks` 배열이 필요 없다.
- 자식용 `FunctionComponent` 인스턴스를 미리 만들어도 `hooks: []`만 들어 있는 빈 껍데기다.
- 미리 만들면 아래 문제가 생긴다.
  - 어느 인스턴스가 State를 소유하는지 불명확해진다.
  - `update()`를 누가, 언제 호출할지 정해야 한다.
  - 자식 인스턴스의 mount/update/unmount 생명주기를 관리해야 한다.
  - Diff/Patch가 자식 인스턴스와 DOM을 어떻게 대응할지 정해야 한다.
  - effect cleanup, 오류 처리, key/identity까지 같이 복잡해진다.
- 즉, 빈 인스턴스만 늘려놓는다고 확장이 되는 게 아니라, 그때 필요한 구조를 다시 설계해야 한다.

### 3.3 확장성을 확보하는 방법

인스턴스를 미리 만드는 대신, 클래스와 경계를 확장 가능하게 둔다.

- `FunctionComponent`는 특정 컴포넌트에 하드코딩하지 않는다.
- `hooks` 배열은 인스턴스마다 가진다. 지금은 루트 인스턴스 하나만 실제로 만든다.
- `mount()` / `update()`는 인스턴스 메서드로 둔다.
- “Hook은 루트에서만” 규칙은 클래스 내부가 아니라 **정책 검사**로 분리한다.
- 나중에 자식 Hook을 허용하면, 그때 인스턴스 관리자와 스케줄러를 추가한다.

이번 설계는 이 방향을 따른다. 지금은 루트 하나만 만들지만, 클래스 구조는 나중에 여러 인스턴스를 받을 수 있게 둔다.

```text
FunctionComponent (루트 하나)
└─ App (State/Hook 소유)
   ├─ Header(props)
   ├─ TodoList(props)
   │  ├─ TodoItem(props)
   │  └─ TodoItem(props)
   └─ Footer(props)
```

## 4. 컴포넌트 출력 계약 — 단일 노드 또는 배열 반환

### 4.1 결정

```ts
type RenderNode = VNode | ComponentVNode;

type RenderValue =
  | RenderNode
  | string
  | number
  | boolean
  | null
  | undefined
  | RenderValue[];

type RenderOutput = RenderNode[];
type ResolvedOutput = VNode[];
```

> 타입의 전체 정의는 부록 A.1과 같다.

컴포넌트는 단일 값, VNode, ComponentVNode, 중첩 배열을 반환할 수 있다. 이 타입은 resolve 전 **raw 값**이다.

```text
RenderValue (raw)
→ normalizeChildren()
→ RenderOutput (RenderNode[])
→ resolveComponents()
→ ResolvedOutput (VNode[])
```

배열을 반환하면 wrapper DOM 없이 형제 여러 개로 펼치고, `ComponentVNode`는 resolve 단계에서 host/text VNode로 확장한다. 최종적으로 Diff/Patch에는 `ResolvedOutput`(`VNode[]`)만 전달한다.

### 4.2 배열 반환을 고르는 이유

- wrapper 없이 형제 여러 개를 반환할 수 있다.
- 리스트·표·`label`+`input` 조합에서 불필요한 DOM을 만들지 않는다.
- Phase 1의 `VRoot.childNodes`가 이미 `VNode[]`라서 flatten해서 연결하기 쉽다.
- Fragment VNode를 새로 도입하지 않아도 된다.

### 4.3 정규화 규칙

| 결정 | 이유 |
|---|---|
| 컴포넌트 반환값을 재귀적으로 flatten | 중첩 배열이 `childNodes`에 들어가면 Diff가 VNode로 처리할 수 없음 |
| `null` / `undefined` / `false` / `true` 제외 | 조건부 렌더링에서 자연스럽게 나오는 값이라 오류로 보지 않음 |
| `string` / `number` → Text VNode | `childNodes`는 VNode 배열이어야 하고, 문자열/숫자는 화면에 그대로 보여야 함 |
| 빈 배열 → 자식 없음 | `items.map(...)` 결과가 빈 배열일 때 오류 없이 처리 |
| root 배열 → `VRoot.childNodes`로 flatten | wrapper DOM 없이 형제 여러 개를 실제 영역에 붙이기 위함 |
| key 없음 → position fallback | 정적 배열은 key 없이도 동작하고, 동적 목록은 경고로 위험을 알림 |
| key 경고는 Element만, Text 제외 | Text는 key를 가질 수 없고 identity가 필요 없어 경고가 소음이 됨 |
| 중복 key → 오류 | Diff 매칭이 모호해져 DOM 재사용이 꼬임 |
| key는 VNode attributes에 유지 | Phase 1 Diff가 attributes의 key를 읽어 매칭하므로 별도 필드가 필요 없음 |
| 인접 Text VNode 병합 안 함 | 입력 구조를 보존하고 Phase 1 Diff/Patch가 텍스트 노드를 개별 처리함 |
| VNode 아닌 객체·함수·Symbol → 오류 | Diff/Patch가 VNode로 착각하면 깨지므로 조용히 무시하지 않음 |
| `h()` children도 같은 규칙 | 컴포넌트 반환값과 규칙이 다르면 Diff/테스트가 이중 규칙을 가져야 함 |

```ts
function App({ items, isLoggedIn }) {
  return [
    h('header', null, '헤더'),
    isLoggedIn && h('p', null, '환영'),
    items.map(item => h('li', { key: item.id }, item.text)),
    null
  ];
}
```

#### `h()` children과 VNode 생성 흐름

`h()`는 HTML 요소 하나를 VNode로 만들고, 그 children을 정규화한다.

```ts
h('div', null,
  h('span', null, 'A'),
  [h('p', null, 'B'), null]
);
```

실행 순서:

1. 안쪽 `h('span', ...)`, `h('p', ...)`가 먼저 실행되어 각자의 VNode를 만든다.
2. 바깥 `h('div', ...)`는 그 VNode들을 children으로 받는다.
3. `normalizeChildren()`이 중첩 배열을 펼치고, `null` / `false`를 제거하고, 문자열/숫자를 Text VNode로 바꾼다.
4. 이미 VNode인 값은 다시 만들지 않고 그대로 넣는다.

결과:

```text
VNode(div)
├─ VNode(span)
│  └─ VNode(text('A'))
└─ VNode(p)
   └─ VNode(text('B'))
```

`childNodes`에는 최종적으로 VNode만 들어간다.

| 구분 | 재귀 여부 | 설명 |
|---|---|---|
| 중첩 `h()` 호출 | JavaScript 함수 호출 순서 | 안쪽 `h()`가 먼저 VNode를 만들고, 바깥 `h()`가 그 VNode를 받음 |
| 중첩 배열 | `normalizeChildren()`이 재귀 flatten | `[[h('span')], [h('p')]]` → `[VNode(span), VNode(p)]` |
| 완성된 VNode | 재귀하지 않음 | VNode의 `childNodes`는 그 VNode를 만든 `h()`에서 이미 정리됨 |

> `normalizeChildren()`은 배열과 원시값을 VNode 배열로 통일하는 함수다. 완성된 VNode의 내부를 다시 순회하지 않는다. 컴포넌트 반환값도 같은 `normalizeChildren()`을 통과한다.

### 4.4 주의사항

- key 누락 경고는 **배열 flatten 중 만난 Element VNode**에만 적용한다. Text VNode는 경고하지 않는다.
- key 없는 혼합 자식(text + element)의 순서가 바뀌면 `replace`가 발생할 수 있다. 최종 DOM은 정상이지만 DOM을 재사용하지 않으므로, 동적 목록에서는 Element에 key를 붙인다.

### 4.5 인접 텍스트 테스트

- 인접 텍스트 업데이트
- 인접 텍스트 사이에 삽입·제거
- text + keyless element 순서 변경
- text + keyed element 순서 변경
- root 레벨 인접 텍스트

## 5. 컴포넌트 API와 identity

### 5.1 호출 모델 — 컴포넌트 경계를 남기는 `h()` 호출

`h(type, props, ...children)`의 첫 인자에 따라 VNode 종류를 나눈다.

| 첫 인자 | `h()`가 만드는 것 |
|---|---|
| 문자열 `'div'` | host element VNode |
| 함수 `Header` | component VNode |

**짧은 설명:** 이 방식은 `h(Header)`가 Header의 결과만 바로 뱉지 않고, “이 subtree는 Header가 만든 것”이라는 **컴포넌트 경계**를 남긴다. 지금은 이 경계를 resolve 단계에서 host/text VNode로 펼쳐 Phase 1 Diff/Patch에 넘기고, 나중에 자식 Hook을 허용할 때 이 경계에 instance/hooks를 붙인다.

component VNode 개념:

```ts
{
  kind: 'component',
  component: Header,
  props: { title: 'Todo' },
  key: 'header',     // optional
  rendered: null     // resolve 단계에서 채움
}
```

- 기본 작성 문법은 `h(type, props, ...children)`이다.
- JSX는 빌드 변환을 추가할 경우 사용할 수 있는 선택적 확장이다.
- `h(Component, props)`는 component VNode를 만든다.
- render 단계에서 component 함수를 호출하고 반환값을 `normalizeChildren()`으로 정리한다.
- resolve 단계에서 component VNode를 host/text VNode로 확장한다.
- 확장된 host/text VNode만 Phase 1 Diff/Patch에 전달한다.
- component 경계는 컴포넌트 트리/메타데이터로 유지한다.

### 5.2 props와 children — 확정

| 결정 | 이유 |
|---|---|
| `props`는 객체로 전달 | 컴포넌트 입력을 하나의 객체로 통일 |
| `h(Component, props, ...children)`의 children은 `props.children`으로 합침 | 컴포넌트가 children을 props로 받는 규칙을 하나로 유지 |
| host element children은 `h()`의 나머지 인자로 전달 | host는 `childNodes`로 바로 정규화하면 됨 |
| 이벤트 콜백은 `props.onClick` 같은 callback prop | VDOM 속성과 이벤트 핸들러를 같은 props 경로로 전달 |

이벤트 prop 이름은 9.1에서 확정한다.

### 5.3 identity와 key — 확정

| 대상 | identity 기준 | 이유 |
|---|---|---|
| host element | `tagName + key + position` | 같은 태그/key/위치면 기존 DOM을 재사용 |
| component | `component function + key + position` | 나중에 자식 Hook을 붙일 경계를 안정적으로 찾기 위함 |

- key가 없으면 position fallback. (4.3과 같은 규칙)
- host key는 VNode attributes에 유지한다.
- component key는 component VNode의 key 메타데이터로 둔다.
- 컴포넌트 함수가 다르면 다른 컴포넌트로 보고 replace한다. 기존 Hook 상태를 잘못 재사용하지 않기 위해서다.
- 컴포넌트 함수를 렌더링 중 인라인으로 새로 만들면 identity가 매번 바뀌므로, 컴포넌트는 바깥에 정의하고 참조를 유지한다.

### 5.4 작성 문법

- `h()`를 기본으로 사용한다.
- JSX는 빌드 변환을 추가할 경우 선택적으로 지원한다.

## 6. Render pipeline

```text
createRoot(component)
  → AppRoot

root.render(container)
  → new FunctionComponent(component)
  → instance.mount(container)
     → 컴포넌트 함수 실행
     → VDOM 생성
     → resolve
     → 실제 DOM 반영
     → effect

setState → flushUpdate
  → instance.update()
     → 기존 hooks 유지
     → 컴포넌트 재실행
     → resolve
     → Diff
     → Patch
     → effect
```

- 공개 진입점은 `createRoot(component).render(container)`다.
- `mount()` / `update()`는 `FunctionComponent`의 내부 메서드이며 사용자 코드가 직접 호출하지 않는다.
- `AppRoot`는 루트 인스턴스를 소유한다.
- `FunctionComponent`는 `hooks`, `currentRoot`, `container`를 보관한다.
- component VNode는 resolve 단계에서 host/text VNode로 확장한다.
- Phase 1 Diff/Patch는 확장된 host/text VNode만 본다.
- Hook cursor는 각 렌더링 시작 시 0으로 돌린다.
- `useEffect`는 DOM Commit 이후 실행한다.

### 6.1 공개 API를 `createRoot().render()`로 정한 이유

- React처럼 “루트를 만들고 렌더한다”는 경계가 명확하다.
- `AppRoot`가 루트 인스턴스와 향후 unmount 확장 지점을 소유한다.
- `FunctionComponent.mount()` / `update()`는 내부 메서드로 숨겨, 사용자가 Batching·Hook 검사를 우회하지 못하게 한다.
- 공개 API를 하나로 줄여 `mount(component)`, `mount(instance)`, `instance.mount()`가 섞이는 문제를 막는다.
- `render()`는 1회만 허용해 root 상태 전이를 단순하게 유지한다.
- 비용: root handle과 render 상태가 추가되지만, 현재 구조에서 구현량은 크지 않다.

## 7. Hook slot과 검사

### 7.1 slot 저장 구조

- 루트 `FunctionComponent`의 `hooks` 배열은 Hook 호출 순서별 slot 저장소다.
- `useState`, `useEffect`, `useMemo` 호출 하나가 slot 하나를 차지한다.
- 렌더링을 시작할 때 cursor는 0부터 시작하고, Hook 호출 순서대로 slot을 읽는다.
- 첫 렌더링에서 slot이 없으면 초기값으로 생성한다.
- 이후 렌더링에서는 기존 slot을 재사용하며, 같은 순서를 유지해야 한다.
- `useState` slot은 현재 값, setter, 업데이트 queue를 가진다.
- `useEffect` slot은 의존성, cleanup, 실행 정보를 가진다.
- `useMemo` slot은 의존성, 이전 계산 결과를 가진다.
- setter는 특정 Hook slot에 귀속되며 다른 slot이나 다른 컴포넌트 인스턴스와 공유하지 않는다.

### 7.2 배열 크기·종류 검사 — 즉시 오류

- 첫 렌더링에서 slot이 없으면 새로 만든다.
- 업데이트 렌더링에서 slot이 없으면 즉시 오류를 낸다.
- 컴포넌트 렌더링이 끝난 뒤 `cursor !== hooks.length`이면 즉시 오류를 낸다.
- 같은 위치의 Hook 종류(kind)가 다르면 즉시 오류를 낸다.
- 조건문·반복문·early return으로 Hook 개수나 순서가 바뀌면 허용하지 않는다.

| 상황 | 오류 |
|---|---|
| 이전 렌더보다 Hook이 많음 | `Rendered more hooks than during the previous render.` |
| Hook이 줄어듦 | `Rendered fewer hooks than expected.` |
| kind 변경 | `Hook order changed at slot N: expected useState, got useEffect.` |

- 정책: 경고 후 계속하지 않고 `throw new Error(...)`로 즉시 중단한다.
- 이유: 순서나 개수가 바뀌면 slot과 State의 대응이 신뢰할 수 없어져, 계속 실행하면 State가 뒤섞인다.

## 8. State 갱신과 scheduling

### 8.1 기본 흐름

- setter는 Hook slot의 queue에 action을 넣고 `update()`를 예약한다.
- 다음 렌더링에서 queue를 비우고 최종 상태를 계산한다.
- `setState(prev => next)` 함수형 updater를 지원한다.
- setter 호출 직후 같은 실행에서 새 상태를 즉시 읽는 것은 보장하지 않는다.

```text
setState(action)
  → slot.queue.push(action)
  → update 예약
  → flush
  → Render
  → queue 비우기 + 상태 계산
  → Diff / Patch
```

### 8.2 Batching — 이벤트 단위

| 항목 | 결정 |
|---|---|
| Batching 단위 | 이벤트 핸들러 1회 호출 |
| flush 시점 | 핸들러 종료 직후, 브라우저 paint 전 |
| 중첩 이벤트 | `batchDepth`로 관리 |
| 이벤트 밖 setState | 즉시 flush |
| 예외 발생 | `finally`에서 pending update flush |
| input 이벤트 | 다른 이벤트와 동일하게 핸들러 종료 시 flush |

- 같은 이벤트에서 여러 `setState`를 호출해도 Render는 한 번이다.
- input은 별도 예외 없이 같은 규칙을 따른다.
- 중간 상태는 화면에 보이지 않는다.

이유:

- 같은 이벤트의 여러 상태 변경을 한 번에 반영해 불필요한 렌더를 줄인다.
- controlled input은 핸들러 종료 시 flush되어 DOM/State가 paint 전에 맞춰진다.
- 이벤트 밖 setState까지 microtask로 미루지 않아 타이밍이 단순하다.

### 8.3 같은 값 생략 — `Object.is` 확정

- Batching queue를 모두 처리해 최종 상태를 계산한 뒤, 이전 상태와 `Object.is`로 비교한다.
- 같으면 Render를 생략한다.
- 다르면 Render → Diff → Patch로 진행한다.
- 상태 비교는 `Object.is`를 기준으로 한다.

이유:

- `NaN`, `+0` / `-0`까지 일관되게 비교할 수 있다.
- `useEffect` / `useMemo`의 의존성 비교와 같은 규칙을 사용한다.
- 객체/배열은 참조가 바뀌어야 변경으로 본다.

### 8.4 불변 상태 규칙

- State는 직접 mutate하지 않는다.
- 객체는 `{ ...prev, ... }`, 배열은 `[...prev]`처럼 새 값을 만든다.
- 중첩 객체는 변경하는 깊이만큼 새 객체를 만든다.
- `setState(prev => next)` 함수형 updater를 사용해 이전 상태를 기준으로 계산한다.
- 선택: 개발 모드에서 `Object.freeze`로 mutate를 조기에 감지한다.

```ts
setUser(prev => ({ ...prev, age: 21 }));
setItems(prev => [...prev, newItem]);
```

이유: `Object.is`는 객체의 내용이 아니라 참조를 비교하므로, 같은 참조를 유지한 mutation은 변경으로 감지되지 않는다.

## 9. Event system

### 9.1 이벤트 prop 이름 — 확정

| prop | DOM 이벤트 |
|---|---|
| `onClick` | `click` |
| `onInput` | `input` |
| `onChange` | `change` |
| `onSubmit` | `submit` |

- 기본 규칙: `on` 접두사를 떼고 첫 글자를 소문자로 바꾼 DOM 이벤트 이름을 사용한다.
- DOM 이벤트 이름과 다른 예외는 alias map으로 처리한다. 예: `onDoubleClick` → `dblclick`.
- 이벤트 prop은 일반 attribute/property와 구분해 이벤트 맵으로 보관한다.

### 9.2 연결 방식 — 팀 선택

- **우리 설계 제안:** 루트 이벤트 위임(최소 범위)
- **수용 가능한 대안:** 요소별 직접 연결

#### 제안: 루트 이벤트 위임 (최소 범위)

- `click`, `input`, `change`, `submit`처럼 bubbling되는 이벤트만 위임한다.
- 실제 영역 루트에 이벤트 타입별 listener 하나를 붙인다.
- `event.target`에서 위로 올라가며 handler가 있는 VNode를 찾는다.
- DOM 노드 → VNode 매핑은 `WeakMap` 또는 VNode 참조로 해결한다.
- `stopPropagation` / `preventDefault`는 MVP에서 단순 지원하거나 제외한다.
- `focus` / `blur`처럼 bubbling되지 않는 이벤트는 직접 listener 또는 capture로 처리한다.
- controlled input은 별도 규칙으로 분리한다.
- 장점: listener 수가 이벤트 타입 수로 고정되고, 큰 동적 리스트에 유리하다.
- 비용: target → VNode 탐색, bubbling, non-bubbling 이벤트, controlled input 등 결정과 테스트가 늘어난다.

#### 대안: 요소별 직접 연결

- 이벤트가 있는 VNode의 실제 DOM에 `addEventListener`를 직접 붙인다.
- handler가 바뀌면 이전 listener를 제거하고 새로 연결한다.
- 노드가 제거/교체되면 listener도 정리한다.
- 장점: 구현이 단순하고 Phase 1 Patch의 노드 단위 처리와 잘 맞는다.
- 비용: 이벤트가 있는 노드 수만큼 listener가 생긴다. 지금 규모에서는 문제될 가능성이 낮다.

#### 공통 인터페이스

- 두 방식 모두 `attachEvents()` / `updateEvents()` / `detachEvents()` 같은 경계 뒤에 둔다.
- Patch는 이 인터페이스만 호출하고, 내부가 직접 연결인지 위임인지 모르게 한다.
- 그래서 팀에서 직접 연결과 위임 중 무엇을 선택하거나 나중에 바꿔도 Patch 코드를 크게 고치지 않는다.

#### 팀 선택 기준

| 우선순위 | 추천 |
|---|---|
| 핵심 Component/State/Hooks에 집중, 구현 단순 | 요소별 직접 연결 |
| React식 이벤트 위임 경험, 큰 동적 리스트 | 루트 이벤트 위임(최소 범위) |

- 이벤트 발생 → setter → update 예약 → Render → Diff → Patch 순서는 두 방식 모두 동일하다.

### 9.3 controlled input — 표준

#### 기본 규칙

- `value` prop이 있으면 controlled로 본다.
- DOM 값과 State 값이 다를 때만 `value`를 대입한다.
- 텍스트 실시간 입력은 `onInput`을 사용한다.
- checkbox/select는 `checked` / `value` + `onChange`를 사용한다.

#### 값 동기화

Patch가 `value`를 쓸 때 `syncInputValue()`를 거친다.

1. `element.value === nextValue`이면 아무것도 하지 않는다.
2. IME 조합 중이면 pending에 저장하고 보류한다.
3. `oldValue`, `selectionStart`, `selectionEnd`를 저장한다.
4. `element.value = nextValue`로 대입한다.
5. 활성 요소이고 selection을 지원하면 `mapSelection()`으로 커서를 복원한다.

`input type="number"`처럼 selection을 지원하지 않는 타입은 커서 복원을 건너뛴다.

#### 커서 매핑

- 공통 prefix/suffix를 기준으로 위치를 보정한다.
- 같은 길이 변환은 기존 위치를 유지한다.
- 길이 변환은 prefix/suffix 밖의 위치를 변경 구간 기준으로 보정한다.

#### IME

- `compositionstart`: composing 상태로 표시한다.
- composition 중에는 `value` write를 보류한다.
- `compositionend`: pending 값이 있으면 동기화하고 해제한다.

#### 업데이트 타이밍

- input 이벤트에서 발생한 setState는 동기 flush해서 DOM과 State의 race를 줄인다.
- Batching 범위는 8절에서 정한다.

#### 테스트

- 대문자 변환
- 공백 제거
- 전화번호 하이픈
- 숫자만 허용
- 최대 길이
- 한글 composition (`compositionstart` / `compositionupdate` / `compositionend`)
- selection을 지원하지 않는 input type

## 10. `useEffect` / `useMemo`

### 10.1 `useEffect`

- 렌더링 중에는 콜백과 의존성을 등록만 한다.
- DOM Commit 이후 실행한다.
- 의존성 배열을 생략하면 매 렌더링마다 실행한다.
- 빈 배열 `[]`이면 최초 반영 후 한 번 실행한다.
- 값 배열이면 `Object.is`로 비교하고, 바뀔 때 이전 cleanup을 실행한 뒤 다시 실행한다.
- cleanup은 다음 effect 전에 실행한다.
- unmount cleanup은 원문에 `unmount()`가 없으므로 **선택 구현(C)** 으로 둔다.
  - 기본 구현은 deps 변경 시 cleanup만 수행한다.
  - 여유가 있으면 `unmount()` 경로를 추가해 제거 시 cleanup을 실행한다.
  - 채택 시 테스트: root unmount, cleanup 실행 순서.
- effect 안에서 `setState`를 호출하면 새 렌더링을 예약할 수 있다.
- effect/cleanup 오류는 개발 throw / 배포 `console.error`로 처리한다. (11.2)

#### cleanup이란

`useEffect` 콜백이 return하는 함수다. 이전 effect가 만든 타이머·구독·이벤트를 되돌린다.

```ts
useEffect(() => {
  const id = setInterval(() => {
    console.log('1초');
  }, 1000);

  return () => clearInterval(id); // cleanup
}, []);
```

- effect가 타이머를 만들었으면 cleanup은 타이머를 지운다.
- effect가 구독을 만들었으면 cleanup은 구독을 해지한다.
- effect가 이벤트를 붙였으면 cleanup은 이벤트를 제거한다.

#### 의존성과 cleanup

의존성 배열은 “이 effect가 어떤 값에 의존하는가”를 적는 목록이다.

```ts
const [roomId, setRoomId] = useState('A');

useEffect(() => {
  const socket = connect(roomId);

  return () => socket.disconnect();
}, [roomId]);
```

- 첫 렌더링: `roomId = 'A'` → A에 연결
- `roomId`가 `'B'`로 바뀜 → 의존성이 바뀜
- 이전 cleanup 실행 → A 연결 해제
- 새 effect 실행 → B에 연결
- `roomId`가 그대로면 effect를 다시 실행하지 않고 cleanup도 하지 않는다.

이전 의존성과 새 의존성은 `Object.is`로 비교한다.

```text
이전 deps: ['A'] → 새 deps: ['B'] → 다름 → cleanup 후 재실행
이전 deps: ['A'] → 새 deps: ['A'] → 같음 → 재실행 안 함
```

| 의존성 배열 | effect 실행 시점 | cleanup 시점 |
|---|---|---|
| 없음 | 매 렌더링 후 | 다음 effect 실행 직전 |
| `[]` | 최초 mount 후 1회 | unmount 시 (우리 범위에서는 선택) |
| `[x]` | mount 후 + `x`가 바뀔 때 | `x`가 바뀌어 재실행하기 직전 |

정리하면, **매 렌더링마다 cleanup하는 게 아니라 의존성이 실제로 바뀌었을 때만** 이전 cleanup 후 새 effect를 실행한다. cleanup을 먼저 하는 이유는 타이머 중복, 구독 중복, 이벤트 리스너 누적, stale callback을 막기 위해서다.

#### `EffectSlot`과 `PendingEffect`

- `EffectSlot`은 **Commit이 끝난 뒤 확정된 상태**만 저장한다.
  - `deps`: 마지막으로 실행된 effect의 의존성 배열
  - `cleanup`: 마지막 effect가 반환한 cleanup
  - `hasRun`: effect가 한 번이라도 실행됐는지
- `PendingEffect`는 **현재 렌더에서 등록한 effect와 deps**를 임시로 담는다.
  - 렌더 중에는 `EffectSlot.deps`를 덮어쓰지 않는다.
  - 그래야 Commit 시점에 이전 deps와 새 deps를 비교할 수 있다.
- `hasRun`이 필요한 이유:
  - 첫 렌더링에서는 이전 deps가 없으므로 effect를 무조건 실행해야 한다.
  - `deps: null`은 “의존성 배열을 생략한 effect”를 뜻하므로, “아직 실행 전”과 구분해야 한다.
- `useEffect` 호출 시에는 `PendingEffect`만 쌓고, Commit 후 `runEffects()`가 순서대로 처리한다.

```text
render 1
useEffect(effectA, [A])
→ pending: { effectA, deps: [A] }
→ slot: { deps: null, cleanup: null, hasRun: false }

commit 1
→ effectA 실행
→ cleanupA 저장
→ slot.deps = [A]
→ slot.hasRun = true
```

```text
render 2
useEffect(effectA2, [A])
→ pending: { effectA2, deps: [A] }
→ slot.deps [A]와 비교 → 같음 → 실행 안 함
```

```text
render 3
useEffect(effectB, [B])
→ pending: { effectB, deps: [B] }
→ slot.deps [A]와 비교 → 다름
→ cleanupA 실행
→ effectB 실행
→ slot.deps = [B]
```

### 10.2 `useMemo`

- 렌더링 중 계산 함수를 실행한다.
- 의존성 배열을 `Object.is`로 비교한다.
- 의존성이 같으면 이전 계산 결과를 재사용하고, 다르면 다시 계산한다.
- 계산 함수는 순수해야 한다.
- `useMemo`는 성능 최적화이며, 계산 결과의 정확성이 캐시 유지에 의존해서는 안 된다.
- 의존성 배열이 없으면 매 렌더링마다 다시 계산한다.
- 캐시는 deps가 바뀔 때만 교체하고, Phase 2에서는 별도 eviction 정책을 두지 않는다.

## 11. 오류 정책

### 11.1 프레임워크 불변식 — 항상 throw

- Hook 개수·순서·kind 위반
- 중복 key, 잘못된 VNode 값
- Diff/Patch 내부 불변식 위반
- DOM 연결 누락
- `mount()` / `update()` 잘못된 호출
- 컴포넌트 render 중 예외 (Phase 2, error boundary 없음)

이유: 계속 실행하면 Hook slot, VDOM, DOM 대응이 깨져 상태가 오염된다.

### 11.2 사용자 런타임 오류 — 개발 throw / 배포 console.error

- `useEffect` 콜백
- cleanup
- 이벤트 핸들러

```ts
function handleRuntimeError(error: unknown, isDev = import.meta.env.DEV) {
  if (isDev) throw error;
  console.error('[runtime error]', error);
}
```

- 개발: 바로 발견
- 배포: 앱 전체 중단 방지
- effect/cleanup은 Hook slot을 직접 깨뜨리지 않으므로 계속 실행할 수 있다
- 이벤트 핸들러도 같은 정책을 적용한다

### 11.3 프레임워크가 잡을 수 없는 오류

- `setTimeout`, Promise, async callback 안에서 발생한 오류
- 앱 코드 또는 전역 오류 핸들러에서 처리한다

### 11.4 테스트

- 불변식 오류는 항상 throw하는지 검증
- 런타임 오류는 `isDev = true` / `false` 두 경우를 검증

## 12. Phase 1 통합과 History

### 12.1 재사용

- `VNode`, `VRoot`
- Diff 알고리즘
- Patch의 DOM 반영
- key 기반 자식 매칭
- `renderNode` / `renderChildren`

### 12.2 Phase 2에서 달라지는 것

- UI의 원천: HTML 문자열·스냅샷 → 컴포넌트 함수의 반환값
- 렌더링 시점: Patch 버튼 → mount 시, 상태 변경 시
- 상태: 없음 → 루트 컴포넌트의 State
- 데이터 흐름: DOM에서 읽기 → 부모에서 자식으로 `props`, 자식에서 부모로 callback
- Hook: 없음 → `hooks` 배열 + 호출 순서
- 생명주기: 초기 렌더링·수동 Patch → mount·update·effect

### 12.3 History

- Phase 1의 HTML 편집기와 History는 Phase 2 필수 요구사항이 아니다.
- Phase 2 앱은 Phase 1 편집기와 별개의 사용자 흐름으로 본다.
- History 통합은 Phase 2 범위에서 제외한다.
- Phase 1 페이지를 별도 데모로 유지할지는 제품·설계 결정이다.

### 12.4 최종 데모

- 주제는 팀 회의에서 결정한다. 후보: 카운터, Todo, 폼, 타이머. (14.3 참고)
- 수용 기준: 사용자의 입력·클릭 → 상태 변경 → 별도 적용 버튼 없이 화면 자동 갱신.
- 화면 갱신에 Phase 1의 VDOM·Diff·Patch가 사용되어야 한다.

## 13. 구현 순서

1. **VNode 생성과 출력 계약**
   - `h(type, props, ...children)`를 기본 작성 문법으로 구현한다.
   - `normalizeChildren()`으로 재귀 flatten, `null` / `undefined` / `false` / `true` 제외, `string` / `number` → Text VNode를 구현한다.
   - 빈 배열은 자식 없음으로, root 배열은 `VRoot.childNodes`로 flatten한다.
   - key는 VNode attributes에 유지하고, key 누락 경고와 중복 key 오류를 구현한다.
   - 인접 Text VNode는 병합하지 않는다.
   - VNode가 아닌 객체·함수·Symbol은 오류로 처리한다.

2. **컴포넌트 API와 identity**
   - props, `props.children`, `onClick` 계열 event prop 전달을 구현한다.
   - `h(Component, props)`는 component VNode 경계를 만들고, resolve 단계에서 host/text VNode로 확장한다.
   - host identity는 `tagName + key + position`, component identity는 `component function + key + position`으로 구현한다.
   - `FunctionComponent` 인스턴스는 루트 하나만 만들고, component 경계는 향후 자식 인스턴스 확장용으로 유지한다.

3. **Render pipeline / 공개 API**
   - `createRoot(component)` → `AppRoot` 공개 API를 구현한다.
   - `AppRoot.render(container)`가 `FunctionComponent`를 만들고 내부 `mount()`를 호출한다.
   - `mount()`: component VNode 확장 → VDOM 생성 → 실제 DOM 반영
   - `update()`: 기존 hooks 유지 → 컴포넌트 재실행 → component VNode 확장 → Diff → Patch
   - `mount()` / `update()`는 외부에 노출하지 않는 내부 메서드로 구현한다.
   - `AppRoot`는 루트 인스턴스를, `FunctionComponent`는 hooks/currentRoot/container를 보관한다.

4. **Hook 저장 구조**
   - 루트 `FunctionComponent`의 `hooks` 배열을 slot + cursor로 구현한다.
   - `useState` / `useEffect` / `useMemo` slot 구조를 구현한다.
   - kind·배열 크기 검사와 즉시 오류(`throw`)를 구현한다.

5. **State 갱신**
   - setter → slot queue → `update()` 예약 흐름을 구현한다.
   - 이벤트 단위 Batching: 핸들러 종료 시 flush, `batchDepth` 관리를 구현한다.
   - `Object.is` 같은 값 생략, 함수형 updater, 불변 상태 규칙을 적용한다.

6. **Event system**
   - 이벤트 prop 이름(`onClick` → `click`)과 이벤트 맵을 구현한다.
   - `attachEvents()` / `updateEvents()` / `detachEvents()` 공통 인터페이스를 만든다.
   - 팀 선택에 따라 직접 listener 또는 루트 위임을 구현한다.
   - controlled input의 `syncInputValue()`, 커서 복원, IME composition 처리를 구현한다.

7. **`useEffect` / `useMemo`**
   - `useEffect`: Commit 이후 실행, `Object.is` deps 비교, 다음 effect 전 cleanup, effect 오류 정책(개발 throw / 배포 log)을 구현한다.
   - `useMemo`: `Object.is` deps 비교, deps 변경 시 재계산, deps 없으면 매 렌더링 재계산, 캐시 교체를 구현한다.
   - unmount cleanup은 선택 구현(C)으로 둔다.

8. **Phase 1 통합과 검증**
   - 컴포넌트 VDOM을 기존 Diff/Patch와 연결하고 DOM 참조 연결 시점을 확인한다.
   - Hook 규칙 위반, 오류 정책, Batching, controlled input, 인접 텍스트 테스트를 정리한다.
   - Phase 1 History는 범위에서 제외한다.
   - 최종 데모와 Phase 1 페이지 유지 여부는 팀 회의에서 결정한다. (14.3)

## 14. 팀 선택 / 선택 구현 / 미정

> 아래 항목은 팀 설계 확정 회의에서 결정한다.

### 14.1 팀 선택

| 항목 | 우리 설계 | 수용 가능한 대안 | 결정 |
|---|---|---|---|
| 이벤트 연결 방식 | 루트 이벤트 위임(최소 범위) | 요소별 직접 listener | 팀 비교 후 선택 |

### 14.2 선택 구현 / 향후 확장

| 항목 | 기본 | 선택 |
|---|---|---|
| unmount cleanup | deps 변경 시 cleanup만 | `unmount()` 경로 추가, 제거 시 cleanup |
| JSX 작성 | `h()` 직접 호출 | 빌드 변환 추가 후 JSX 지원 |

- 기본 설계는 unmount cleanup 없이 동작한다.
- 시간과 팀 판단에 따라 선택 구현한다.

### 14.3 미정

- 최종 데모 주제 (팀 회의에서 결정)
- Phase 1 페이지를 별도 데모로 유지할지: 팀 회의에서 결정

## 15. 체크리스트

- [x] VNode 배열 반환과 정규화 규칙을 확정했다.
- [x] 컴포넌트 경계를 남기는 `h()` 호출 모델을 확정했다.
- [x] props/children과 host/component identity 기준을 확정했다.
- [x] FunctionComponent 인스턴스 수(루트 하나), `createRoot().render()` 공개 API, mount/update 내부 호출을 확정했다.
- [x] Hook slot 구조와 kind·배열 크기 검사, 즉시 오류 정책을 확정했다.
- [x] setState queue와 이벤트 단위 Batching을 확정했다.
- [x] 같은 값 생략(`Object.is`)과 불변 상태 규칙을 확정했다.
- [x] 이벤트 prop 이름을 확정했다.
- [ ] 이벤트 연결 방식을 팀에서 선택한다. (직접 listener / 루트 위임)
- [x] controlled input 표준(커서/IME 포함)을 확정했다.
- [x] useEffect/useMemo 실행 시점과 의존성 비교를 확정했다.
- [x] 오류 정책(불변식 throw, 런타임 dev throw / prod log)을 확정했다.
- [x] useMemo 캐시 교체와 의존성 없는 호출 정책을 확정했다.
- [ ] unmount cleanup 선택 구현 여부를 팀에서 정한다.
- [x] 작성 문법은 `h()`로 확정하고, JSX는 선택적 확장으로 정리했다.
- [ ] 최종 데모와 Phase 1 페이지 유지 여부를 확정한다.
