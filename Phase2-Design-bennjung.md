# Phase 2 설계안 — 승수 (bennjung)

> 상태: **초안**
> Phase 1 기준 담당: 초기화·HTML 파싱, VDOM Snapshot, 요구사항 문서
> 작성 기준: `docs/p2_function_flow.md` · [Phase 2 요구사항 분석 — 팀 통합](Phase2-Analysis-integration)

## 1. 설계 목표와 범위

원문 `resc/phase2.md`와 통합 분석을 바탕으로, 카운터의 최초 렌더링부터 상태 변경 후 화면 갱신까지 함수 호출 흐름으로 정리한다. 프레임워크 사용자와 과제 개발자의 책임을 구분하고, Phase 1 VDOM·Diff·Patch를 재사용하는 경계를 설명한다.

- 원문의 클래스·Hook 요구사항과 통합 분석의 합의 범위를 따른다.
- 사용자가 선택한 `h()` 기반 VDOM 반환과 카운터 역할 분담을 반영한다.
- `renderComponent()`, `commitVDOM()` 등 추가 함수명은 함수 분리·명명 초안이며 팀 전체의 확정 API가 아니다.
- 함수 인자는 전달 관계를 나타낸다. 개별 결정 기록에서 정한 계약 외의 정확한 타입·옵션과 세부 자료구조·스케줄링은 미정이다. `...`는 정하지 않은 인자를 뜻한다.
- 이벤트 저장 필드와 실제 DOM 연결 방식은 미정으로 유지한다.

### 현재 반영된 사용자 결정

아래는 `docs/p2_function_flow.md`에 반영된 사용자 결정의 요약이다. 통합 분석 전체의 팀 합의와 개인 설계 초안은 구분한다.

| 항목 | 반영 내용 |
| --- | --- |
| 컴포넌트 반환형 | 루트·자식 모두 항상 `VNode[]` 반환 |
| VNode 생성 | `h(tagName, props, ...children)`가 기존 형식의 VNode 하나 생성 |
| 비교 루트 생성 | `createNextVDOM(nodes)`가 `{ childNodes: nodes, dom: null }`인 새 `VRoot` 생성 |
| 최초 렌더링 | `mount()`에서 `renderChildren()`로 직접 반영 |
| 상태 변경 후 렌더링 | `update()`에서 기존 Diff·Patch 재사용 |
| 현재 VDOM | `currentVDOM: VRoot \| null`, 최초 null, 화면 반영 성공 후 저장 |
| 인스턴스·생성자 | 루트만 인스턴스를 가지며 `new FunctionComponent(rootComponent, container)`로 생성 |
| 컨테이너 | 앱의 최상위 실제 DOM 영역. 반환 노드에는 포함하지 않고 `VRoot.dom`이 가리킴 |

이벤트 문법·저장 필드·실제 DOM 연결 방식은 아직 제안 단계다. `VNode.events`나 이벤트 리스너 방식은 확정된 설계로 반영하지 않는다. Hook 기록·검사, 상태 갱신 스케줄링 등 나머지 미정 항목은 6절에 유지한다.

### 기준 UI와 역할

초기 화면에는 숫자 `0`과 증가 버튼을 표시한다. 버튼을 누르면 `1`, `2`, `3`처럼 숫자가 증가하며, 별도 적용 버튼 없이 화면에 반영된다.

| 구성 요소 | 카운터에서의 역할 |
| --- | --- |
| `CounterApp()` — 루트 함수형 컴포넌트 | `useState(0)`으로 현재 숫자를 사용하고 `handleIncrease()`를 정의한다. |
| `CounterView({ count, onIncrease })` — 자식 함수형 컴포넌트 | 숫자와 증가 동작을 props로 받아 화면을 구성한다. 자체 State나 Hook 없이 props만 사용하는 순수 함수다. |
| `FunctionComponent` | 루트 컴포넌트 함수를 감싸고 `hooks[]`, `mount()`, `update()`를 통해 상태 보관과 렌더링 실행을 관리한다. |
| `hooks[]` | 컴포넌트 함수 실행이 끝나도 현재 숫자를 보관한다. 재실행할 때 초기값으로 되돌리지 않고 저장된 값을 사용한다. |
| `mount()` | 컴포넌트를 처음 실행하고 초기 숫자와 버튼을 화면에 표시한다. |
| `update()` | 상태 변경 후 컴포넌트를 다시 실행하고 새 화면을 Phase 1의 VDOM·Diff·Patch로 반영한다. |

이 역할 분담은 사용자가 제시한 구현 방향이다. 통합 분석에서 미정으로 남긴 최종 데모 전체 구성까지 팀 합의로 확정하는 것은 아니다. 카운터는 State와 부모·자식 상호작용의 기준 예제이며, Effect·Memo의 구체적인 데모 용도는 추가하지 않는다.

## 2. 제안 구조

통합 분석에서 구분한 두 역할을 따른다. 과제 개발자는 프레임워크를 구현하고, 데모를 작성할 때는 프레임워크 사용자의 역할도 수행한다.

### 2.1 프레임워크 사용자: 컴포넌트 상태 -> 예상 화면 작성

사용자는 `useState`로 상태를 선언하고, 자식에 숫자와 증가 동작을 props로 전달한다. 자식은 **`h()`로 VDOM을 만들어 반환**한다. HTML 문자열 반환 대신 `h()`를 사용한다는 것은 이번 논의에서 사용자가 선택한 방향이다.

```text
CounterApp()
├─ [count, setCount] = useState(0)
├─ handleIncrease = () => setCount(previousCount => previousCount + 1)
└─ return CounterView({ count, onIncrease: handleIncrease })

CounterView({ count, onIncrease })
└─ return [...]                        숫자·버튼·이벤트 함수 참조로 VDOM 생성
```

`h()`는 `h(tagName, props, ...children)` 형식으로 호출하여 기존 VNode 계약에 맞는 요소 노드 하나를 반환한다. 흐름도의 `h(...)`는 이 호출을 줄인 표기다. 컴포넌트는 루트·자식 모두 항상 `VNode[]`를 반환한다. 노드가 하나여도 배열로 반환하며, 단일 `VNode` 직접 반환은 지원하지 않는다. `props`의 세부 분류·변환 규칙, 자식 배열 처리와 DOM 이벤트 prop 이름은 미정이다. `onIncrease`는 자식 컴포넌트에 전달하는 콜백 prop 이름이며 DOM 이벤트 이름을 확정한 것이 아니다.

**반환형 결정 기록:** 사용자가 컴포넌트는 항상 `VNode[]`를 반환하도록 선택했다. 모든 컴포넌트의 반환 형태를 배열로 통일하며, 영향 범위는 루트·자식의 반환값, `renderComponent()`의 결과, Phase 1 비교 입력 연결이다. 위 `return [...]`는 `h()`로 생성한 노드들의 배열을 뜻한다. 이 결정은 중첩 배열 처리 규칙까지 확정하지 않는다. `h()`는 VNode 하나를 만들고 컴포넌트는 그 노드들을 배열로 반환한다.

**`h()` 호출 계약 — 사용자 선택**

```js
// h() 호출 하나는 VNode 하나를 생성한다.
// 컴포넌트는 생성된 노드를 항상 배열로 반환한다.
return [
  h("p", {}, count),
  h("button", { onClick: onIncrease }, "+1"),
];
```

| 인자 | 역할 |
| --- | --- |
| `tagName` | 생성할 HTML 요소의 태그 이름 |
| `props` | 요소의 속성·프로퍼티·이벤트 등에 사용할 값 |
| `...children` | 순서대로 배치할 텍스트·숫자·자식 VNode. 가변 인자이며 정확히 세 인자만 받는다는 뜻은 아님 |

예제의 `onClick`은 이벤트 입력의 설명용 표기이며 이름을 확정한 것은 아니다. 함수 참조는 문자열 속성으로 바꾸지 않는다. 이벤트의 VDOM 저장 필드와 실제 DOM 연결·갱신·해제 방식은 계속 미정이다.

**기존 Patch와의 호환 조건:** `h()`는 `src/vdom/types.ts`의 `VNode` 구조를 따른다. 요소는 `nodeType: 1`, 대문자 `tagName`, `nodeValue: null`, `attributes`, `properties`, `childNodes`, `dom: null`로 생성한다. 텍스트·숫자 자식은 문자열 `nodeValue`를 가진 텍스트 VNode(`nodeType: 3`)로 표현하여 기존 `renderNode()`가 처리할 수 있게 한다. HTML 문자열을 다시 파싱하지 않는다.

`props`를 기존 `attributes`·`properties`와 이벤트 정보에 분류하는 세부 규칙은 후속 설계 대상이다. 기존 Diff·Patch는 VDOM의 노드 대응·텍스트·속성·프로퍼티 반영을 재사용할 수 있지만, 이벤트 함수의 등록·교체·해제는 별도 보완이 필요하다. 또한 `applyPatch()`의 입력은 `VNode[]` 자체가 아니라 이전·다음 `VRoot`와 변경 명령이므로, `createNextVDOM(nodes)`로 반환 배열을 담은 새 `VRoot`를 만들어 전달한다.

**결정 이유와 영향:** 사용자는 기존 Patch에서 사용할 수 있는 VNode를 만드는 조건으로 `h(tagName, props, ...children)`을 채택했다. 영향 범위는 사용자 컴포넌트 작성 문법, VNode 생성, Phase 1 코어 연결이다. 이 기록은 설계 계약이며 `h()` 구현이나 실행 검증을 완료했다는 뜻은 아니다.

사용자는 상태에 따른 UI와 사용자 이벤트의 동작을 작성한다. VDOM 비교, 실제 DOM 생성·갱신, 이벤트 함수의 실제 DOM 연결은 프레임워크가 담당한다.

### 2.2 프레임워크 개발자: 실행·보관·화면 반영 구현

```text
mount()
├─ nodes = renderComponent()
├─ nextVDOM = createNextVDOM(nodes)
├─ renderChildren(nextVDOM, container)   최초 DOM 생성·참조 연결
├─ this.currentVDOM = nextVDOM          최초 렌더링 성공 후 저장
└─ flushEffects()
// call stack이 끝났다?
update()
├─ nodes = renderComponent()
├─ nextVDOM = createNextVDOM(nodes)
├─ commitVDOM(this.currentVDOM, nextVDOM)        Diff·Patch와 이벤트 갱신 처리
└─ flushEffects()
```

`FunctionComponent`는 `hooks[]`의 상태와 이전 화면에 대응하는 현재 VDOM을 유지한다. 재실행으로 얻은 다음 VDOM을 이전 VDOM과 비교하고, 반영에 성공한 결과를 다음 비교 기준으로 사용한다. 현재 VDOM은 `currentVDOM: VRoot | null` 필드에 보관한다. 초기값은 `null`이며, `mount()` 성공 후 렌더링한 `VRoot`를 저장한다. `update()`는 이 값을 이전 VDOM으로 사용하고, 변경 반영 성공 후 새 `VRoot`로 교체한다.

**현재 VDOM 결정 기록:** 사용자가 `FunctionComponent`의 필드명을 `currentVDOM`으로 선택했다. 타입은 `VRoot | null`, 최초 값은 `null`이다. 실제 화면 반영에 성공한 루트를 다음 비교 기준으로 유지하기 위한 필드이며 State를 담는 `hooks[]`와 구분한다. 변경 명령이 없을 때 이전·다음 루트 중 어느 객체를 유지할지와 실패 복구 정책은 별도 미정이다.

### 2.3 State 보관·이벤트 함수 보관·실제 DOM 연결의 구분

| 대상 | 보관·처리 위치와 책임 |
| --- | --- |
| State | 루트를 감싼 `FunctionComponent`의 `hooks[]`에 보관한다. 재실행해도 숫자를 유지한다. |
| 현재 VDOM | `FunctionComponent.currentVDOM: VRoot \| null`에 보관한다. 초기값은 null이며, 다음 비교 기준으로 사용한다. State를 보관하는 Hook 기록과 구분한다. |
| 이벤트 함수 참조 | `h()`가 만드는 해당 요소의 VDOM에 포함한다. 구체적인 저장 필드와 자료구조는 **미정**이다. |
| 실제 DOM의 이벤트 연결 | 프레임워크가 대상 DOM에 함수를 연결·갱신·해제한다. DOM 프로퍼티 대입, 이벤트 리스너 등 구체적인 연결 방식은 **미정**이다. |

루트가 State를 소유해도 이벤트를 발생시키는 요소는 자식의 UI에 있을 수 있다. 루트에서 정의한 함수를 props로 자식에게 전달하고, 자식은 해당 버튼의 VDOM에 함수 참조를 포함한다. 모든 이벤트 함수를 State처럼 `hooks[]`에 저장한다는 뜻은 아니다.

### 2.4 전체 함수 흐름

```text
initCounterApp()
├─ app = new FunctionComponent(CounterApp, container)
└─ mount()
   ├─ nodes = renderComponent()
   │  └─ CounterApp()
   │     ├─ [count, setCount] = useState(0)
   │     └─ CounterView({ count, onIncrease: handleIncrease })
   │        └─ return [...]             숫자·버튼·이벤트 함수 참조 포함
   ├─ nextVDOM = createNextVDOM(nodes)
   ├─ renderChildren(nextVDOM, container)
   │  └─ renderNode(vnode)               각 자식의 실제 DOM 생성·참조 연결
   ├─ this.currentVDOM = nextVDOM        최초 렌더링 성공 후 저장
   └─ flushEffects()

button click → onIncrease()
└─ handleIncrease()
   └─ setCount(previousCount => previousCount + 1)
      └─ requestUpdate()
         └─ update() // updat component objects
            ├─ nodes = renderComponent() → CounterApp() → CounterView(props)
            ├─ createNextVDOM(nodes)
            ├─ commitVDOM(this.currentVDOM, nextVDOM)
            └─ flushEffects()
```

루트 안의 Hook과 자식 호출은 프레임워크 사용자가 작성한 컴포넌트의 호출 순서를 따른다. `useMemo`와 `useEffect`를 함께 사용할 때의 공통 동작은 3절에 정리한다. 카운터에 두 Hook의 사용을 강제하거나, Hook 종류별 호출 순서를 지정하지 않는다.

`requestUpdate()`는 상태 변경을 `update()`로 연결하는 함수명이다. 직접 실행할지 예약할지는 미정이며, 흐름도의 연결이 동기 호출을 보장하지 않는다. `setCount`는 `useState`가 반환하는 setter를 카운터에서 부르는 이름이다.

### 2.5 mount() -> 최초 렌더링

```text
mount()
├─ nodes = renderComponent()
│  └─ CounterApp()
│     ├─ [count, setCount] = useState(0)   최초 숫자 0
│     └─ CounterView({ count, onIncrease: handleIncrease })
│        └─ return [...]                숫자 0·버튼·이벤트 함수 참조 포함
├─ nextVDOM = createNextVDOM(nodes)
├─ renderChildren(nextVDOM, container)   숫자 0과 버튼 생성·DOM 참조 연결
├─ this.currentVDOM = nextVDOM          최초 렌더링 성공 후 저장
└─ flushEffects()                        등록한 Effect가 없으면 실행 대상 없음
```

함수형 컴포넌트를 감싸는 `FunctionComponent`는 원문에 지정된 클래스다. 이 카운터에서는 루트 함수를 감싸 상태 보관과 렌더링을 관리한다. State와 Hook의 소유자는 앱 전체의 루트 컴포넌트 하나이며, 자식은 State·Hook을 갖지 않는다. 앱의 루트 함수만 `FunctionComponent` 인스턴스를 가진다. 자식 함수형 컴포넌트는 별도 인스턴스를 만들지 않는다. 생성자는 `new FunctionComponent(rootComponent, container)`로 루트 함수와 화면을 반영할 실제 DOM 요소를 받는다.

**인스턴스·생성자 결정 기록:** 사용자가 루트만 인스턴스를 가지며 생성자로 루트 함수와 컨테이너를 전달하도록 선택했다. 인스턴스는 두 값을 보관해 `mount()`와 `update()`에서 사용한다. 컨테이너는 앱 화면 전체를 담는 실제 DOM 요소이며, 컴포넌트의 반환 노드에 포함하지 않는다. `VRoot.dom`은 이 컨테이너를 가리키고, 반환한 노드들은 컨테이너의 자식으로 반영된다. 영향 범위는 앱 진입·인스턴스 생성·화면 반영 대상이다.

```js
// 호출 예시. 실제 요소 ID와 컨테이너 누락 처리는 별도 결정한다.
const container = document.querySelector("#app");
const app = new FunctionComponent(CounterApp, container);
app.mount();
```

**최초 렌더링 결정 기록:** 사용자는 `mount()`에서 기존 `renderChildren(nextVDOM, container)`로 직접 렌더링하도록 선택했다. 최초에는 비교할 화면이 없으므로 빈 VDOM 생성과 Diff·Patch를 생략한다. 영향 범위는 `mount()`의 화면 반영 경로이며, 이후 `update()`에서는 현재 VDOM과 새 VDOM을 Diff·Patch로 반영한다.

기존 `renderChildren()`는 컨테이너의 자식을 교체하고, `VRoot.dom`을 컨테이너에 연결하며, `renderNode()`로 하위 DOM을 생성·연결한다. 성공한 `nextVDOM`은 이후 `update()`의 비교 기준으로 보관한다. 따라서 `createNextVDOM()`에서 null이었던 DOM 참조는 최초 렌더링 후 실제 DOM을 가리킨다.

이벤트 함수의 최초 연결도 이 생성 흐름에서 처리할 필요가 있지만, 기존 `renderChildren()`에 이벤트 처리가 모두 구현되어 있다는 뜻은 아니다. 저장 필드·연결 방식은 미정이다. 컨테이너는 호출자가 조회한 실제 DOM 요소를 생성자로 전달한다. 컨테이너가 없을 때의 오류 처리와 반복 `mount()` 호출 정책은 아직 정하지 않는다. Phase 1의 `initializeDOM()`에 포함된 HTML 편집기·History 준비는 호출하지 않는다.

### 2.6 State 변경 -> update()

```text
onIncrease()
└─ handleIncrease()
   └─ setCount(previousCount => previousCount + 1) // 0 → 1
      ├─ updater(previousState)
      └─ requestUpdate()
         └─ update()
            ├─ nodes = renderComponent()
            │  └─ CounterApp()
            │     ├─ useState(0)          hooks[]에 저장된 숫자 1 읽기
            │     └─ CounterView({ count: 1, onIncrease: handleIncrease })
            │        └─ return [...]    숫자 1과 이벤트 함수 참조를 포함한 VDOM
            ├─ nextVDOM = createNextVDOM(nodes)
            ├─ commitVDOM(this.currentVDOM, nextVDOM)
            └─ flushEffects()
```

자식은 props로 받은 `onIncrease()`를 호출하며, 이는 루트가 정의한 `handleIncrease()`다. 자식이 직접 State를 소유하거나 Hook을 호출하는 흐름은 지원하지 않는다. `onIncrease`는 이 카운터의 콜백 prop 이름이며, 프레임워크의 DOM 이벤트 prop 규칙과 실제 DOM 이벤트 연결 방식은 미정이다.

setter는 다음 렌더링에 사용할 상태를 바꾸고, 별도 적용 버튼 없이 화면 갱신으로 이어져야 한다. 같은 실행에서 setter 호출 직후 새 상태를 읽는 것은 필수 계약이 아니다. 여러 변경이 이어져도 최종 상태와 최종 화면은 일치해야 한다.

이후 클릭에서도 저장된 현재 숫자를 기준으로 1씩 증가한다. 카운터 예제는 이전 상태에서 1을 더한다는 의도를 나타내기 위해 함수형 updater로 표기한다. 프레임워크는 통합 분석에 따라 값 setter와 함수형 updater를 모두 지원해야 한다. `updater`는 사용자가 setter에 전달한 함수이며 별도 프레임워크 함수가 아니다.

## 3. 공통 제약 — Hook slot

여기서 slot은 Hook 호출별로 유지되는 독립적인 기록을 뜻한다. slot의 필드, cursor, 업데이트 queue 등 구체적인 내부 구조는 확정하지 않는다.

### 3.1 Hook 호출 기록과 역할

`hooks[]` 배열은 Hook 함수 목록이 아니라 호출 기록을 호출 순서대로 보관한다. 컴포넌트를 다시 실행해도 각 Hook의 기록은 독립적으로 유지되어야 한다.

| Hook | 최초 렌더링 | 이후 렌더링 |
| --- | --- | --- |
| `useState` | 초기값으로 상태 준비·현재 상태와 setter 제공 | 저장된 현재 상태와 setter 제공. 다른 상태와 섞이거나 초기화되지 않음 |
| `useMemo` | 계산 함수를 실행하여 결과 준비 | 의존성이 같으면 결과 재사용, 바뀌면 재계산 |
| `useEffect` | 화면 반영 후 실행할 작업 등록 | 의존성 조건에 따라 화면 반영 후 실행할 작업 등록 |

Hook은 루트에서만 사용하고, 렌더링마다 호출 순서를 안정적으로 유지한다. 조건문·반복문·early return으로 순서가 달라지는 사용은 지원하지 않는다. 기록의 형태, 호출 위치 관리, 잘못된 사용의 검사·오류 정책은 미정이다.

`useMemo` 계산 함수는 순수해야 하며, 계산 결과의 정확성이 캐시 유지에 의존해서는 안 된다. Effect의 실행 정보와 Memo의 계산 결과는 State로 취급하지 않는다.

```text
useState(initialValue)
└─ [state, setState]                     hooks[]의 해당 호출 기록 사용

useMemo(calculate, deps)
├─ areHookDepsEqual(previousDeps, deps)  최초 호출은 비교 없이 계산
└─ calculate()                          최초 또는 의존성 변경 시 실행

useEffect(effect, deps)
├─ areHookDepsEqual(previousDeps, deps)  최초·생략·빈 배열 조건 구분
└─ registerEffect(effect, deps)          실행 대상 작업 등록, 즉시 실행 X
```

`areHookDepsEqual()`은 의존성 배열 길이와 각 항목을 비교하며, 각 값의 비교 기준은 `Object.is`다. `registerEffect()`는 해당 Hook의 작업과 의존성을 기록하고 재실행 여부를 반영하는 역할명이다. 저장 구조와 호출 기록에 접근하는 내부 함수는 이 초안에서 추가로 나누지 않는다.

### 3.2 화면 반영 후 Effect 실행

| 의존성 인자 | 실행 흐름 |
| --- | --- |
| 생략 | 최초 및 이후 화면 반영마다 실행 |
| 빈 배열 | 최초 화면 반영 후 한 번 실행 |
| 값 배열 | 최초 화면 반영 후 실행. 이후 의존성이 바뀌면 이전 cleanup을 실행한 뒤 새 작업 실행 |

`useEffect`와 `useMemo`의 의존성 비교는 통합본에서 합의한 `Object.is`를 기준으로 한다. 비교의 내부 구현과 cleanup 저장 방법은 정하지 않는다.

```text
flushEffects()
└─ runEffect(...)                       실행 대상인 각 작업에 대해 수행
   ├─ cleanup()                         이전 정리 함수가 있으면 먼저 호출
   └─ effect()                          반환된 정리 함수는 다음 실행에 사용
      └─ setState(...)                  Effect가 상태 변경을 요청하는 경우
         └─ requestUpdate() → update()
```

Effect 안에서도 상태 변경을 요청할 수 있어야 한다. 그 요청의 처리 순서와 재진입 방지 방식은 미정이다. 화면 반영 후의 세부 실행 시점도 이 초안에서 확정하지 않는다. unmount와 그때의 cleanup은 통합본에서 선택 범위로 두고 있으므로 필수 흐름에는 추가하지 않는다.

## 4. 공통 제약 — Hook 배열 크기 검사

통합 분석에서 정한 것은 **Hook 호출 순서가 렌더링마다 안정적이어야 한다**는 사용 조건이다. 조건문·반복문·early return으로 순서가 바뀌는 사용은 지원하지 않는다.

기존 초안에 있던 cursor, kind 검사, Hook 배열 크기 검사와 오류 정책은 통합 분석과 함수 흐름 문서에서 설계 미정으로 남긴 항목이다. 따라서 아래 내용을 확정된 구현 계약으로 취급하지 않는다.

| 검사 대상 | 후속 설계에서 정할 사항 |
| --- | --- |
| Hook 호출 위치 | 호출 기록에 접근하는 방법과 렌더링 시작 시 준비 방법 |
| Hook 개수 증가·감소 | 검사 여부·검사 시점·오류 처리 |
| 같은 위치의 Hook 종류 변경 | 종류 기록과 검사 여부·오류 처리 |
| 잘못된 호출 순서 | 지원하지 않는 사용을 감지하는 범위와 진단 방식 |

여러 상태는 서로 섞이거나 재렌더링 시 초기화되지 않아야 한다. 이 요구를 만족시키는 저장 구조와 검사 구현은 별도 설계가 필요하다.

## 5. 다른 모듈과의 연결

### 5.1 컴포넌트 결과 → VDOM → 최초 렌더링·갱신

```text
update()
nodes = renderComponent()
nextVDOM = createNextVDOM(nodes)        반환된 VDOM을 Phase 1 비교 입력으로 연결
prevVDOM = this.currentVDOM
commitVDOM(prevVDOM, nextVDOM)
├─ changes = diff(prevVDOM, nextVDOM)
└─ changes.length > 0
   └─ completed = applyPatch(prevVDOM, nextVDOM, changes)
flushEffects()                          변경 명령이 없어도 실행 조건 판단
```

재사용 대상은 Phase 1의 `VNode`, `VRoot`, Diff, Patch의 DOM 반영, key 기반 자식 매칭, `renderNode`, `renderChildren`이다. `h()`로 만든 노드들을 항상 `VNode[]`로 반환한다. 이 배열은 `createNextVDOM(nodes)`로 새 `VRoot`에 담아 Phase 1의 비교 입력에 연결한다. 위 목록은 재사용 경계를 뜻하며 모든 함수를 매 렌더링마다 호출한다는 뜻은 아니다.

`createNextVDOM(nodes)`는 컴포넌트가 반환한 `VNode[]`를 받아 새 `VRoot` 객체를 만든다. `VRoot`는 클래스가 아니라 객체 형태를 정의한 TypeScript 인터페이스다. 기존 루트 객체를 수정하지 않으며, 전달받은 배열을 새 루트의 `childNodes`로 사용한다.

```ts
function createNextVDOM(nodes: VNode[]): VRoot {
  return {
    childNodes: nodes,
    dom: null,
  };
}
```

최초에는 `renderChildren()`가 새 루트와 하위 노드의 실제 DOM 참조를 연결한다. 이후 갱신에서는 Diff가 이전 루트의 실제 DOM 참조를 다음 루트에 연결하고, Patch가 변경을 반영한다. 추가 부모 DOM 요소는 생성하지 않으며 HTML 파싱도 수행하지 않는다. 위 코드는 함수 계약을 설명하는 설계 예시다.

**결정 기록:** 사용자가 `createNextVDOM(nodes)`로 새 `VRoot`를 생성하도록 선택했다. 기존 Diff·Patch의 `VRoot` 입력 계약을 재사용하기 위한 연결이며, 이전·다음 루트를 분리해 비교한다. 영향 범위는 컴포넌트 반환 배열에서 Diff 입력으로 넘어가는 단계다.

Phase 1은 HTML 문자열을 파싱해 스냅샷을 만들지만, Phase 2는 컴포넌트 반환값을 UI의 원천으로 사용한다. HTML 편집기와 History는 이 흐름에 포함하지 않는다.

State가 바뀌어도 결과 화면이 같을 수 있다. 이때 Phase 1의 변경 없음 처리를 유지하되, 실제 DOM 변경이 없다는 이유로 실행 대상 Effect까지 생략하지 않는다. State·Hook의 갱신과 실제 DOM의 변경 여부는 구분한다. 변경 없는 경우의 현재 VDOM 보관 방식과 Patch 실패 처리는 미정이다.

### 5.2 이벤트 함수 참조 → 실제 DOM 연결·갱신

기존 Diff·Patch의 VDOM과 실제 DOM 대응 관계를 재사용한다. 이벤트 처리에서는 그 대응 관계로 찾은 실제 DOM에 어떤 함수를 연결할지 추가로 다뤄야 한다. 다음은 필요한 동작이며, 이벤트용 함수명·변경 명령·저장 필드를 확정한 것은 아니다.

| 상황 | 필요한 이벤트 처리 |
| --- | --- |
| 최초 생성·삽입 | 새 DOM에 VDOM의 이벤트 함수 연결 |
| 같은 DOM에서 함수 참조 변경 | 이전 연결을 새 함수로 갱신 |
| 이벤트 지정 제거 | 기존 연결 해제 |
| 기존 DOM 이동 | 이동하는 DOM의 연결 유지. 함수 참조 변경이 있으면 함께 갱신 |
| DOM 교체 | 새 DOM에 새 VDOM의 이벤트 함수 연결 |

컴포넌트 재실행 시 새 함수 참조가 만들어질 수 있다. 화면의 텍스트·속성이 같아도 이벤트 함수 참조가 달라졌다면 최신 함수가 실행되도록 연결을 갱신해야 한다. 따라서 이벤트 변경이 있는데도 기존 텍스트·속성만 비교해 '변경 없음'으로 종료해서는 안 된다.

Phase 1의 DOM 대응·변경 적용 구조는 재사용하되 이벤트의 등록·교체·해제까지 기존 구현만으로 완료된 것으로 간주하지 않는다. 이벤트 변경을 Diff 명령에 포함할지 별도 단계에서 처리할지, VDOM의 어느 필드에 저장할지, 실제 DOM에 어떻게 연결할지는 모두 **미정**이다.

### 5.3 함수별 책임과 명명 기록

| 함수·메서드 | 책임 | 출처 |
| --- | --- | --- |
| `mount()`, `update()` | 최초 렌더링과 상태 변경 후 재렌더링 | 원문 명시 |
| `useState()`, `useEffect()`, `useMemo()` | 상태·Effect·계산 결과 관리 | 원문 명시, 지원 범위는 통합 분석 |
| `renderChildren(root, container)`, `renderNode(vnode)` | mount에서 실제 DOM 생성·VDOM 참조 연결 | Phase 1 기존 함수, 최초 렌더링 경로는 사용자 합의 |
| `diff()`, `applyPatch()` | update에서 VDOM 비교와 실제 DOM 변경 | Phase 1 기존 함수 |
| `initCounterApp()` | 카운터 앱 준비와 `mount()` 호출 | 이 문서의 명명 초안 |
| `CounterApp()`, `CounterView(props)` | 루트의 상태·동작 정의와 자식 UI 구성 | 사용자 역할 분담에 붙인 이름 |
| `h(tagName, props, ...children)` | 기존 VNode 형식의 요소 노드 하나 생성 | 사용자 선택, props 분류·이벤트 처리는 미정 |
| `handleIncrease()` | `setCount()`로 숫자 증가 요청 | 이 문서의 명명 초안 |
| `renderComponent()` | 루트 함수를 실행해 컴포넌트의 VDOM 반환값 확보 | 이 문서의 명명 초안 |
| `createNextVDOM(nodes)` | `VNode[]`를 childNodes로 담고 dom이 null인 새 `VRoot` 생성 | 사용자 합의 |
| `commitVDOM(prevVDOM, nextVDOM)` | Diff·Patch를 조율하고 성공한 화면 반영 결과 관리 | 이 문서의 명명 초안 |
| `requestUpdate()` | setter의 갱신 요청을 `update()`에 연결 | 이 문서의 명명 초안 |
| `areHookDepsEqual(previousDeps, deps)` | 의존성 비교 | 이 문서의 명명 초안 |
| `registerEffect(effect, deps)` | Effect 기록과 실행 대상 등록 | 이 문서의 명명 초안 |
| `flushEffects()`, `runEffect(...)` | 화면 반영 후 대상 순회, 이전 cleanup과 새 작업 실행 | 이 문서의 명명 초안 |

명명 선택 이유는 컴포넌트 실행, VDOM 연결, DOM 반영, Effect 실행의 책임을 호출 흐름에서 식별하기 위해서다. 이 문서는 `docs/p2_function_flow.md`의 함수명과 책임 구분을 옮겨 정리한 것이며, 새로운 내부 함수·인터페이스를 추가하지 않는다. 새 함수의 클래스 메서드·모듈 함수 여부, 파일 위치, 정확한 타입은 미정이다. `handleIncrease()`는 `CounterApp()`에서 정의하지만 컴포넌트 실행 중 호출하지 않고 클릭 시 호출한다.

### 5.4 관련 설계안

- [Phase 2 설계안 — 찬](Phase2-Design-chan): Diff 입력 VDOM과 컴포넌트 반환값의 연결 경계를 함께 확인한다.
- [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc): Patch·State 갱신과 이벤트 처리의 연결 경계를 함께 확인한다.
- [Phase 2 설계안 — 레이아웃](Phase2-Design-layout): 화면 반영 대상과 카운터 UI 배치를 연결할 때 참고한다.
- [Phase 2 설계안 — 메인 페이지](Phase2-Design-main-page): 최종 데모 구성과 진입 흐름을 정할 때 참고한다.

다른 개인 설계안을 합의된 계약으로 채택하는 것은 아니다. 이 문서는 Phase 1의 편집기·History 경로 대신 VDOM·Diff·Patch 코어를 재사용하며, 기존 명세를 변경하지 않는다.

## 6. 열린 질문

| 영역 | 미정 사항 |
| --- | --- |
| 앱 시작 | 컨테이너 누락 시 오류 처리, 반복 mount 정책 |
| 컴포넌트 조합 | `props` 분류·변환, 자식 배열 처리, 자식 호출 문법, `props.children` |
| Hook 기록 | 저장 형태, 호출 위치 관리, 순서 검사·오류 정책 |
| 상태 갱신 | 호출 구조, 동기·비동기, 같은 값 생략, 선택 과제인 Batching의 경계 |
| 화면 반영 | 변경 없을 때의 currentVDOM 보관 정책, 컴포넌트 identity·key, controlled input, 실패 처리 |
| 이벤트 | VDOM 저장 필드, DOM 이벤트 prop 이름, 등록·교체·해제의 연결 방식, Diff·Patch에 통합하는 위치·함수 계약 |
| Effect·Memo | Effect의 세부 실행 시점·cleanup 저장, Effect 중 상태 변경 처리, Memo 캐시 정책 |
| 데모 | 기준 카운터 외 Effect·Memo의 사용 예와 최종 페이지 구성, Phase 1 페이지의 별도 유지 여부 |

특히 다음 질문은 구현에 앞서 별도 합의가 필요하다.

- `h(tagName, props, ...children)`의 `props`를 속성·프로퍼티·이벤트로 분류하는 규칙과 자식 배열 처리는 어떻게 정할 것인가?
- 컨테이너는 생성자로 전달한다. 컨테이너 누락 시 오류 처리와 반복 mount 정책은 어떻게 정할 것인가?
- 이벤트 함수 참조를 VDOM의 어느 필드에 보관하며, 실제 DOM에는 어떤 방식으로 등록·교체·해제할 것인가?
- 이벤트 변경을 Diff 명령에 포함할 것인가, 별도 단계로 처리할 것인가?
- Hook 기록·개수·종류의 검사와 오류 정책을 어떻게 정할 것인가?
- 입력 요소를 State로 제어할 경우 `properties`와 이벤트의 관계를 어떻게 정할 것인가?

## 7. 체크리스트

아래 체크는 설계 문서에 정리한 범위이며 구현·테스트 통과를 뜻하지 않는다.

- [x] 프레임워크 사용자와 과제 개발자의 시나리오를 구분했다.
- [x] 카운터의 mount → State 읽기 → VDOM 반환 → 실제 화면 반영 흐름을 정리했다.
- [x] 클릭 → setter → update → Diff·Patch 흐름을 정리했다.
- [x] `h()` 기반 반환과 Phase 1 Snapshot 경로의 차이를 정리했다.
- [x] State·현재 VDOM·이벤트 함수 참조·실제 DOM 연결의 책임을 구분했다.
- [x] 현재 VDOM 필드를 `currentVDOM: VRoot | null`로 정하고 성공 후 저장하도록 정했다.
- [x] Hook별 필수 동작과 화면 반영 후 Effect 흐름을 정리했다.
- [x] 다른 모듈과의 경계와 열린 질문을 정리했다.
- [x] 루트·자식 컴포넌트의 반환형을 항상 `VNode[]`로 정했다.
- [x] `h(tagName, props, ...children)`로 VNode 하나를 생성하도록 정했다.
- [x] `createNextVDOM(nodes)`로 새 `VRoot`를 생성하도록 정했다.
- [ ] `props` 분류와 자식 배열 처리를 정했다.
- [x] 최초 mount는 `renderChildren()`로 직접 렌더링하도록 정했다.
- [x] 루트만 인스턴스를 가지며 `new FunctionComponent(rootComponent, container)`로 생성하도록 정했다.
- [ ] 컨테이너 누락 시 오류 처리와 반복 mount 정책을 정했다.
- [ ] Hook 기록 구조와 검사 시점·오류 정책을 정했다.
- [ ] 이벤트 저장 필드와 실제 DOM 연결·갱신·해제 방식을 정했다.
- [ ] 상태 갱신 스케줄링과 Effect 중 상태 변경 처리 방식을 정했다.

Phase 2 테스트 ID·정확한 입력·검증 시점은 별도 명세에서 정해야 한다. Phase 1 테스트 ID를 Phase 2의 검증 완료 근거로 사용하지 않는다.
