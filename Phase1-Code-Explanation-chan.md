# Phase 1 코드 설명 — 찬 (chan95821)

> 📌 **이 페이지는 예시로 완성된 문서입니다.** 나머지 멤버 페이지는 이 구성을 참고해 채워주세요.
> 범위: **Diff 모듈** — `src/vdom/diff/`, `src/vdom/link.ts`, Diff 명령 타입
> 앱 흐름(history/patch) 통합은 이 페이지에서 다루지 않고, Diff가 Patch에 넘기는 경계까지만 설명합니다.

## 목차

- [0. 한눈에 보는 Diff](#0-한눈에-보는-diff)
- [1. 담당 범위와 협업 경계](#1-담당-범위와-협업-경계)
- [2. 입력과 출력 계약](#2-입력과-출력-계약)
- [3. 단계별 설명](#3-단계별-설명)
  - [3.1. diff — 진입점](#31-diff--진입점)
  - [3.2. collectChildChanges — 자식 목록 비교의 조립자](#32-collectchildchanges--자식-목록-비교의-조립자)
  - [3.3. findChildMatches — 누구와 누구를 비교할 것인가](#33-findchildmatches--누구와-누구를-비교할-것인가)
  - [3.4. collectNodeChanges — 대응 쌍 하나를 비교](#34-collectnodechanges--대응-쌍-하나를-비교)
  - [3.5. collectMoveChanges — 이동만 따로 판정](#35-collectmovechanges--이동만-따로-판정)
  - [3.6. orderChanges — 실행 가능한 순서로 정렬](#36-orderchanges--실행-가능한-순서로-정렬)
  - [3.7. 내부 헬퍼 함수 — 트리에만 나오던 함수들](#37-내부-헬퍼-함수--트리에만-나오던-함수들)
- [4. 함수별 계약 표](#4-함수별-계약-표)
- [5. 설계 결정과 이유](#5-설계-결정과-이유)
- [6. 실패 모드와 엣지 케이스](#6-실패-모드와-엣지-케이스)
- [7. 테스트 근거](#7-테스트-근거)
- [8. 어려웠던 점 / 배운 점](#8-어려웠던-점--배운-점)
- [9. 읽는 사람을 위한 확인 질문](#9-읽는-사람을-위한-확인-질문)

## 0. 한눈에 보는 Diff

Diff는 **이전 VDOM(Virtual DOM)**과 **다음 VDOM**을 비교해, Patch가 순서대로 실행할 수 있는 **변경 명령 배열**을 만드는 모듈입니다.
이 단계에서 실제 DOM은 바뀌지 않습니다. Diff가 하는 일은 "무엇이 달라졌는가"를 찾고, 그 변경을 **실행 가능한 순서**로 정리하는 것입니다.

한 문장으로 줄이면 다음과 같습니다.

> **매칭 → 노드 비교 → 이동 판정 → 명령 정렬**

```mermaid
flowchart TD
    A["diff()<br/>루트 DOM 연결"] --> B["collectChildChanges()<br/>한 부모의 자식 목록"]
    B --> C["findChildMatches()<br/>짝·삽입·제거 결정"]
    C -->|"matched"| D["collectNodeChanges()<br/>대응 쌍 비교"]
    C -->|"inserted / removed"| F["insert / remove"]
    D -.->|"자식 재귀"| B
    D --> E["replace / update"]
    B --> G["collectMoveChanges()<br/>이동만 별도 판정"]
    G --> H["move"]
    E --> I["orderChanges()<br/>의존성 정렬"]
    F --> I
    H --> I
    I --> J["DiffCommand[]<br/>Patch가 순서대로 실행"]
```

> `collectNodeChanges → collectChildChanges`로 이어지는 **점선 화살표**는 자식에 대해 같은 과정을 반복한다는 뜻입니다.

읽는 순서를 추천합니다.

- 처음 읽는 분: **0 → 2 → 3.1~3.6 → 9** (전체 흐름과 확인 질문까지)
- 코드를 열어두고 읽는 분: **1(파일) → 3.7(헬퍼) → 4(계약 표) → 6(실패 모드)**
- 설계 배경이 궁금한 분: **5(설계 결정) → 8(회고)**

> 0장의 그림은 함수 호출과 데이터 흐름을 단순화한 것입니다. 최종 명령 실행 순서는 `orderChanges`가 정합니다. 함수 이름이 낯설어도 괜찮습니다. 2장에서 용어를 설명합니다.

---

## 1. 담당 범위와 협업 경계

### 설명하는 파일

| 파일 | 역할 |
|---|---|
| `src/vdom/diff/diff.ts` | 진입점. 루트 DOM 연결, 자식 비교 시작, 최종 명령 정렬 |
| `src/vdom/diff/collectChildChanges.ts` | 자식 목록 비교의 조립자. 매칭 결과를 명령으로 번역하고 하위 변경·이동을 취합 |
| `src/vdom/diff/findChildMatches.ts` | 형제 목록의 짝·삽입·제거 결정 (key 우선, 없으면 순서) |
| `src/vdom/diff/collectNodeChanges.ts` | 대응 쌍 하나의 replace/update 판정과 자식 재귀 |
| `src/vdom/link.ts` | 유지 가능한 노드 쌍에 실제 DOM 참조 연결 |
| `src/vdom/diff/findAttributeUpdates.ts` | HTML 속성의 추가·변경·제거 계산 |
| `src/vdom/diff/findPropertyUpdates.ts` | DOM 프로퍼티의 추가·변경·제거 계산 |
| `src/vdom/diff/collectMoveChanges.ts` | 대응된 자식만 골라 순서 이동 판정 |
| `src/vdom/diff/orderChanges.ts` | 명령 간 의존성을 정리해 실행 순서 보장 |
| `src/vdom/diff/types.ts` | Diff 내부의 매칭 결과·속성 변경 타입 |


### 경계

| 모듈 | Diff와의 접점 |
|---|---|
| Snapshot (`createSnapshot`) | Diff의 입력이 되는 다음 VDOM을 만든다. 이 시점의 `dom`은 모두 `null`이다. |
| Patch (`applyPatch`) | Diff가 만든 `DiffCommand[]`를 받아 실제 DOM을 바꾼다. |
| History·핸들러 | Diff 결과를 저장·복원 흐름에 연결한다. 이 페이지에서는 다루지 않는다. |

Diff는 **비교와 참조 연결**까지 담당하고, **실제 DOM 생성·변경**은 Patch에 넘깁니다. 이 경계가 이 모듈을 읽는 핵심입니다.

---

## 2. 입력과 출력 계약

### 먼저 알아둘 용어

| 용어 | 이 페이지에서의 의미 |
|---|---|
| VDOM / VNode / VRoot | VDOM은 `VNode`로 구성된 가상 트리다. `VNode`는 요소(`nodeType: 1`) 또는 텍스트(`nodeType: 3`) 하나이고, `VRoot`는 실제 영역 컨테이너에 대응하는 논리적 루트다. |
| `dom` | VNode·VRoot에 연결된 실제 DOM 참조. 아직 연결되지 않았으면 `null`. |
| key / keyless | 요소의 `attributes`에 있는 `key` 속성 값 / 그런 속성이 없는 상태. |
| attribute / property | HTML에 기록된 속성(`attributes`) / 실제 DOM 객체가 가진 현재 값(`properties`). |
| 매칭 결과 | `matched`·`inserted`·`removed`. 아직 `DiffCommand`가 아니다. |
| 연결 가능 | 대응된 두 노드가 같은 종류·태그라서 실제 DOM을 재사용할 수 있는 상태. `matched`와 다르다. |

명령 표의 `node`, `target`, `parent`, `before`는 모두 **VDOM의 노드 참조**이며 실제 DOM 노드가 아닙니다.

### 입력

- `prevRoot: VRoot` — 이전 VDOM. 유지되는 노드는 실제 DOM 참조(`dom`)를 가지고 있어야 합니다.
- `nextRoot: VRoot` — 다음 VDOM. Snapshot 직후이므로 모든 `dom`이 `null`입니다.

`VRoot`는 실제 영역 컨테이너에 대응하는 논리적 루트입니다. 컨테이너 자체의 태그·속성은 비교하지 않고, `childNodes`만 비교합니다.

### 출력: `DiffCommand[]`

| 명령 | 데이터 | 의미 |
|---|---|---|
| `insert` | `node`, `parent`, `before` | `parent`의 `before` 앞에 새 `node`를 삽입한다. `before`가 `null`이면 맨 뒤다. |
| `remove` | `target` | `target`을 제거한다. |
| `replace` | `target`, `node` | `target` 자리를 새 `node`로 교체한다. |
| `update` | `target`, `data` | `target`의 텍스트·속성·프로퍼티를 갱신한다. |
| `move` | `target`, `parent`, `before` | `target`을 `parent`의 `before` 앞으로 이동한다. |

`update`의 `data`는 다음 필드를 선택적으로 가집니다.

- `nodeValue` — 텍스트 노드의 새 값
- `setAttributes` / `removeAttributes` — HTML 속성의 설정·제거
- `setProperties` / `removeProperties` — DOM 프로퍼티의 설정·제거

### Diff가 지키는 불변식

1. **실제 DOM을 바꾸지 않는다.** Diff는 명령만 만든다.
2. **이전 VDOM의 데이터를 바꾸지 않는다.** `prev`는 읽기만 한다.
3. **다음 VDOM은 `dom`만 바뀐다.** 유지·이동·수정 노드의 `dom`이 이전 실제 DOM 참조로 연결된다.
4. **삽입·교체 노드와 그 하위 트리는 `null`로 남는다.** 그 노드의 실제 DOM은 Patch가 새로 만든다.
5. **반환된 순서대로 실행하면 목표 트리가 된다.** 이 순서 보장이 `orderChanges`의 역할이다.
6. **변경이 없으면 빈 배열이다.** 변경 없는 노드에 명령을 만들지 않는다.
7. **속성의 나열 순서는 변경으로 보지 않는다.** 이름과 값만 비교한다.

> 3번과 4번은 "Diff가 어디까지 책임지는가"를 보여주는 경계입니다. 유지되는 노드는 Diff가 연결하고, 새로 만들어질 노드는 Patch가 연결합니다.

---

## 3. 단계별 설명

0장의 그림이 개념 흐름이라면, 여기서는 실제 함수 호출 관계를 트리로 보여줍니다. 전체 트리를 먼저 보고, 각 절에서 해당 함수의 하위 호출을 더 자세히 확장합니다. 트리에만 나오는 내부 헬퍼는 3.7에 모았습니다.

```text
diff (3.1)
├─ collectChildChanges (3.2)
│  ├─ findChildMatches (3.3)
│  ├─ collectNodeChanges (3.4)
│  │  ├─ linkNode
│  │  │  └─ isLinkablePair
│  │  ├─ findAttributeUpdates
│  │  ├─ findPropertyUpdates
│  │  └─ collectChildChanges (3.2, 재귀)
│  └─ collectMoveChanges (3.5)
│     ├─ collectMatchedChildren
│     ├─ findMovedChildren
│     └─ createMoveCommands
└─ orderChanges (3.6)
   ├─ buildDependencyGraph
   │  ├─ indexCommandMetadata
   │  ├─ addCreatedDependency
   │  └─ addDependency
   └─ stableTopologicalSort
      └─ insertSorted
```

각 절의 트리에서는 해당 함수가 호출하는 내부 헬퍼(`readKey`, `isLinkablePair`, `findMovedChildren` 등)까지 더 자세히 확장합니다.

### 3.1. `diff()` — 진입점

```text
diff(prevRoot, nextRoot)
├─ nextRoot.dom = prevRoot.dom
├─ collectChildChanges(prevRoot, nextRoot)   (3.2)
└─ orderChanges(changes)                      (3.6)
   → DiffCommand[]
```

하는 일은 세 가지입니다.

1. 다음 루트에 이전 루트의 실제 DOM 참조를 물려준다.
2. 루트의 자식부터 비교를 시작한다.
3. 수집된 명령의 실행 순서를 정리한다.

**왜 루트를 먼저 연결할까?** 루트 자체는 태그·속성이 없는 논리적 컨테이너입니다. 실제 영역은 그대로 유지되므로, 다음 VDOM의 루트도 같은 실제 DOM을 가리켜야 합니다. 그래야 이후 Patch가 "이 루트 아래"에서 작업할 수 있습니다.

**하지 않는 일:** 실제 DOM 변경, 매칭 규칙 결정, 명령의 의미적 유효성 검증.

**전제:** 유지되는 이전 노드의 `dom`이 `null`이면 `linkNode`가 오류를 던집니다. Diff를 호출하기 전에 이전 VDOM이 실제 화면과 연결되어 있어야 한다는 뜻입니다.

### 3.2. `collectChildChanges()` — 자식 목록 비교의 조립자

```text
collectChildChanges(prevParent, nextParent)
├─ 양쪽 childNodes가 모두 비면 → [] (조기 반환)
├─ findChildMatches(prevChildren, nextChildren)          (3.3)
├─ for each match
│  ├─ inserted → insert 명령
│  ├─ removed  → remove 명령
│  └─ matched  → collectNodeChanges(prev, next)          (3.4)
├─ collectMoveChanges(prevChildren, nextParent, matches) (3.5)
└─ → DiffCommand[] (실행 순서는 아직 보장하지 않음)
```

`diff()`가 루트에서 가장 먼저 호출하는 함수입니다. 한 부모의 자식 목록을 받아, `findChildMatches`로 짝을 정하고(3.3), 그 결과를 `insert`·`remove` 명령으로 바꿉니다. `matched`는 `collectNodeChanges`로 넘기고(3.4), 마지막에 `collectMoveChanges`가 만든 `move`를 붙입니다(3.5).

여기서 `matched`·`inserted`·`removed`는 **매칭 결과**이지 `DiffCommand`가 아닙니다. 이 함수가 `insert`·`remove` 명령으로 번역합니다.

삽입 기준(`before`)을 정할 때는 **다음 VDOM의 바로 오른쪽 형제**를 사용합니다. 결과 배열에서 다음 명령의 노드를 쓰지 않습니다.

**왜 그럴까?** 기존 트리가 `A B C`, 목표 트리가 `X Y A B C`라고 합시다.

- 다음 VDOM 기준으로 `X`의 오른쪽 형제는 `Y`입니다.
- `Y`의 오른쪽 형제는 `A`입니다.

명령은 다음 자식 순서대로 **`X`를 `Y` 앞에**, **`Y`를 `A` 앞에** 넣는 형태로 수집됩니다. `X`의 기준인 `Y`는 아직 만들어지지 않은 노드이므로, `orderChanges`가 `Y`의 삽입을 먼저 실행하도록 의존성을 추가합니다. 실행 순서는 `Y → X`가 되고, 결과는 `X Y A`입니다.

만약 기준을 "이미 처리한 명령의 다음 노드"나 결과 배열 순서로 잡으면, 목표 트리와 무관한 이웃을 기준으로 삼거나 새 기준 노드의 생성 의존성을 표현하지 못합니다. 기준은 항상 **목표 트리**에서 찾고, 기준이 새 노드라면 `orderChanges`가 그 생성 명령을 먼저 배치합니다.

**하지 않는 일:** 전역 실행 순서 정렬, 실제 DOM 변경.

### 3.3. `findChildMatches()` — 누구와 누구를 비교할 것인가

```text
findChildMatches(prevChildren, nextChildren)
├─ findDuplicateKeys(prevChildren, nextChildren)
├─ indexPreviousChildren(prevChildren, duplicateKeys)
├─ matchNextChildren(nextChildren, duplicateKeys, keyedChildren, unkeyedChildren)
├─ findRemovedMatches(prevChildren, usedPrevious)
└─ readKey (공통 헬퍼: findDuplicateKeys·indexPreviousChildren·matchNextChildren가 사용)
   → ChildMatch[] (matched / inserted / removed)
```

3.2에서 호출되는 매칭 단계입니다. 이 함수는 **짝만 정합니다.** 내용이 같은지, 자식이 어떻게 달라졌는지는 보지 않습니다.

| 상황 | 매칭 결과 |
|---|---|
| 같은 `key` + 같은 태그 | `matched` (이후 `update` 또는 재귀) |
| 같은 `key` + 다른 태그 | `matched` (이후 `replace`) |
| 다음에만 있는 고유 `key` | `inserted` (순서 대응으로 fallback하지 않음) |
| 이전에만 있는 `key` | `removed` |
| 한쪽 목록이라도 `key`가 중복 | 그 `key`는 식별자에서 제외하고, keyless 순서 대응 |
| `key`가 없음 | 같은 부모 안의 출현 순서로 `matched` |


핵심 규칙을 조금 더 풀어보겠습니다.

- **고유 key의 매칭 실패는 순서 대응으로 넘어가지 않습니다.** key는 "이 노드는 저 노드다"라는 정체성 선언입니다. key가 있는데 이전에 같은 key가 없다면, 그 노드는 새 노드로 보는 것이 맞습니다. 여기서 순서 대응을 하면 서로 무관한 노드를 비교해 엉뚱한 `update`를 만들 수 있습니다.
- **중복 key는 key 식별자로 쓰지 않습니다.** 편집기에서 같은 key를 두 번 입력할 수 있기 때문에, 중복 key를 그대로 믿으면 "어느 쪽이 같은 노드인가"를 결정할 수 없습니다. 그래서 중복된 key는 keyless 노드와 함께 **출현 순서**로 대응시킵니다. 이때도 원본 `key` 속성은 삭제하지 않습니다.
- **빈 문자열 key도 key로 봅니다.** `key=""`는 keyless가 아니라 고유 key `''`입니다. `key` 속성 자체가 없을 때만 keyless입니다.
- **key는 식별에만 쓰고, 속성에서 제거하지 않습니다.** `key`도 HTML 속성이므로 실제 DOM에 렌더링됩니다.

반환 순서도 중요합니다. **다음 자식 순서대로 `matched`/`inserted`를 만들고, 마지막에 이전 순서대로 `removed`를 붙입니다.** 이 순서가 뒤에서 삽입 기준과 명령 안정성의 바탕이 됩니다.

**하지 않는 일:** 내용 비교, 자식 재귀, 이동 판정.

내부 헬퍼(`readKey`, `findDuplicateKeys`, `indexPreviousChildren`, `matchNextChildren`, `findRemovedMatches`)의 역할은 3.7.1에 정리했습니다.

### 3.4. `collectNodeChanges()` — 대응 쌍 하나를 비교

```text
collectNodeChanges(prev, next)
├─ linkNode(prev, next)
│  ├─ isLinkablePair(prev, next)로 연결 가능 여부 확인
│  └─ 결과
│     ├─ false → replace 하나 반환 (하위 순회 없음)
│     └─ true  → prev.dom이 null이면 예외, 아니면 next.dom = prev.dom
├─ 텍스트 노드
│  ├─ nodeValue 같음 → []
│  └─ 다름 → [update]
└─ 요소 노드
   ├─ findAttributeUpdates(prev.attributes, next.attributes)
   ├─ findPropertyUpdates(prev.properties, next.properties)
   ├─ 변경 있으면 → update
   └─ collectChildChanges(prev, next)   (3.2, 재귀)
```

`findAttributeUpdates`와 `findPropertyUpdates`는 더 내려갈 하위 호출이 없는 함수입니다. 속성은 `Map`, 프로퍼티는 객체 비교로 끝납니다.

대응이 정해진 `prev`와 `next` 한 쌍을 받아 다음 순서로 처리합니다.

1. **`linkNode`** — 실제 DOM을 재사용할 수 없으면(노드 종류·태그가 다르면) 여기서 `replace`로 끝냅니다. 하위 트리는 비교하지 않습니다. 재사용할 수 있으면 `next.dom = prev.dom`으로 참조를 연결합니다.
2. **텍스트** — 텍스트 노드는 속성·프로퍼티·자식이 없으므로 `nodeValue` 하나만 비교하고 끝냅니다.
3. **요소** — 요소는 `attributes`·`properties`라는 자기 상태를 비교해 필요하면 `update`를 만듭니다.
4. **자식** — 요소가 살아남았을 때만 `collectChildChanges`로 자식 목록을 비교합니다. 양쪽이 모두 비면 그 함수가 빈 배열을 반환하므로, 호출 전에 자식 유무를 따로 검사하지 않습니다.

이 순서는 **전체 교체 → 현재 노드 수정 → 자식 재귀**의 결정 트리입니다. 앞 단계에서 끝나면 뒤 단계는 할 필요가 없습니다.

#### `linkable`이란 무엇인가

`isLinkablePair(prev, next)`는 **두 VNode가 같은 실제 DOM 노드를 재사용할 수 있는가**만 판정합니다.

- `nodeType`이 다르면 `false` — 텍스트를 요소로, 요소를 텍스트로 재사용할 수 없습니다.
- 텍스트(`nodeType: 3`)면 `true` — 텍스트 노드에는 태그가 없습니다.
- 요소(`nodeType: 1`)면 `tagName`이 같아야 `true` — DOM 요소의 태그는 생성 시 고정되므로, 다른 태그는 새 요소를 만들어 교체해야 합니다.

| 질문 | 담당 |
|---|---|
| 같은 노드로 대응됐는가? | `findChildMatches` |
| 실제 DOM을 재사용할 수 있는가? | `isLinkablePair` |
| 재사용 가능한 쌍에 참조를 연결 | `linkNode` |

같은 key + 다른 태그는 `matched`이지만 `linkable`하지 않습니다. 그래서 `replace`가 됩니다. `isLinkablePair`는 key, 속성, 프로퍼티, 자식, `prev.dom`의 연결 여부를 보지 않습니다. 그 판단은 각각 `findChildMatches`, `collectNodeChanges`, `linkNode`의 몫입니다.

예:

- `<div>A</div>` ↔ `<div>B</div>` → 같은 태그 → `true` → update/재귀
- `<div>A</div>` ↔ `<p>A</p>` → 다른 태그 → `false` → replace
- 텍스트 `"A"` ↔ 텍스트 `"B"` → 둘 다 텍스트 → `true` → update
- 요소 ↔ 텍스트 → `nodeType` 다름 → `false` → replace

**왜 `linkNode`와 분리했나?** `isLinkablePair`는 부작용 없는 판정만 하고, `linkNode`는 판정 후 `next.dom = prev.dom`을 연결하며 `prev.dom`이 `null`이면 예외를 던집니다. 판정과 부작용을 나누면 각 함수의 책임이 선명해지고, 판정 규칙만 따로 검증할 수 있습니다.

여기서 놓치기 쉬운 점이 하나 있습니다. **요소 자체에 변경이 없어도 자식 재귀로 내려갑니다.** 부모의 `update`가 없다고 재귀를 생략하면, 변경 없는 자손의 `dom` 참조가 다음 VDOM에 연결되지 않습니다. 그러면 다음 Patch에서 그 자손을 재사용하지 못하고 새로 만들게 됩니다. "변경이 없다"와 "연결할 것이 없다"는 다릅니다.

`replace`일 때 하위를 순회하지 않는 것도 의도입니다. Patch가 새 하위 트리를 만들 것이므로, 이전 하위 트리에 대한 명령을 중복으로 만들 필요가 없습니다.

**하지 않는 일:** 형제 간 이동 판정, 실제 DOM 변경.

### 3.5. `collectMoveChanges()` — 이동만 따로 판정

```text
collectMoveChanges(prevChildren, nextParent, matches)
├─ collectMatchedChildren(prevChildren, matches)
│  ├─ previousOrder: 이전 순서의 대응 노드
│  └─ targetOrder: 다음 순서의 대응 노드
├─ findMovedChildren(previousOrder, targetOrder)
│  └─ 작업 목록을 목표 순서로 맞추며 move 대상 선택
└─ createMoveCommands(movedChildren, nextParent, matches)
   ├─ nextByPrevious 구성
   ├─ nextSiblings 구성
   └─ movedChildren을 역순으로 move 명령 생성
   → move[]
```

삽입·제거가 섞인 목록에서 **인덱스 변화는 이동이 아닙니다.** `A B C`에서 `A`를 지우면 `B`와 `C`의 인덱스가 하나씩 당겨지지만, `B`와 `C`는 이동한 것이 아닙니다. 이걸 이동으로 오인하면 불필요한 `move`가 쏟아집니다.

그래서 이 함수는 **대응된 자식만** 추려서 비교합니다.

1. `targetOrder` — 다음 VDOM 순서대로 나열한, 대응된 이전 노드들
2. `previousOrder` — 이전 VDOM 순서대로 나열한, 대응된 노드들
3. 작업용 목록을 목표 순서에 맞추면서 실제로 위치가 어긋난 노드만 `move` 대상으로 선택

이 알고리즘은 **최소 이동 횟수를 보장하지 않습니다.** 목표 순서를 만드는 데 필요한 이동을 순서대로 선택할 뿐입니다. 대신 구현이 단순하고, 각 이동이 실제 DOM의 `insertBefore`로 바로 적용될 수 있는 형태입니다.

#### move 명령을 역순으로 만드는 이유

이동 대상이 여러 개일 때, 기준 형제(`before`)가 아직 이동하지 않았을 수 있습니다. `A`, `B`, `C`가 각각 key이고 태그가 같은 세 형제라고 합시다. 목표가 `B C A`일 때, `A`를 맨 뒤로 옮기는 한 번의 이동이면 될 것 같지만, 이 구현은 작업 목록 방식으로 `B`와 `C`를 선택합니다.

- 정방향으로 명령을 만들면:
  1. `B`를 `C` 앞으로 → `B`는 이미 `C` 앞이므로 사실상 변화 없음
  2. `C`를 `A` 앞으로 → `C A B`
  - 목표는 `B C A`인데 `C A B`가 되어 실패합니다.
- 역순으로 만들면:
  1. `C`를 `A` 앞으로 → `C A B`
  2. `B`를 `C` 앞으로 → `B C A`
  - 목표와 일치합니다.

그래서 **오른쪽 기준 형제의 위치를 먼저 확정**하도록 이동 명령을 역순으로 만듭니다. 이 보완이 없으면 정렬 함수가 아무리 정확해도 이동 결과가 어긋날 수 있습니다.

**하지 않는 일:** 삽입·제거 생성, 실제 DOM 변경.

`collectMatchedChildren`·`findMovedChildren`·`createMoveCommands`의 역할은 3.7.2에 정리했습니다.

### 3.6. `orderChanges()` — 실행 가능한 순서로 정렬

```text
orderChanges(changes)
├─ changes.length < 2 → 복사본 반환
├─ buildDependencyGraph(changes)
│  ├─ indexCommandMetadata(changes)
│  ├─ addCreatedDependency(...)
│  │  └─ isVNode(...)
│  └─ addDependency(...)
└─ stableTopologicalSort(changes, graph)
   ├─ indegree 0인 명령을 원래 순서로 선택
   ├─ 의존성 제거 후 새로 준비된 명령 삽입
   └─ 모든 명령을 처리하지 못하면 순환 의존성 예외
   → DiffCommand[]
```

Diff가 수집한 명령은 **발견 순서**입니다. 그대로 Patch에 넘기면 아직 만들어지지 않은 노드를 기준으로 삽입하거나, 이동하기 전에 교체하는 일이 생깁니다. `orderChanges`는 이 선행 관계를 정리합니다.

| 의존성 | 이유 |
|---|---|
| `insert`/`replace`가 만든 노드 → 그 노드를 `parent`나 `before`로 참조하는 `insert`/`move` | 아직 DOM에 없는 노드를 기준으로 삼으면 Patch가 실패한다. |
| `move` → 같은 대상의 `replace` | 이동으로 위치를 먼저 확정한 뒤, 그 자리에서 교체해야 최종 위치가 맞는다. |

정렬은 **안정적인 위상 정렬**입니다. 의존성이 없는 명령은 원래 입력 순서를 최대한 유지합니다. 그래서 "삽입은 다음 자식 순서대로" 같은 앞 단계의 순서가 쉽게 깨지지 않습니다.

**하지 않는 일:** 매칭이나 이동 선택이 잘못된 것을 고치지 않습니다. `parent`가 제거 대상인지 같은 **의미적 유효성도 검증하지 않습니다.** 그건 Diff의 앞 단계가 만들어야 하는 전제입니다. 대신 같은 다음 노드를 두 번 만들거나, 같은 이전 노드를 두 번 교체하는 **구조적 오류**는 예외로 잡습니다.

`buildDependencyGraph`·`stableTopologicalSort` 등 내부 헬퍼는 3.7.3에 정리했습니다.

### 3.7. 내부 헬퍼 함수 — 트리에만 나오던 함수들

앞의 절에서 이름만 보였던 함수를 여기서 정리합니다. 범위는 Diff 모듈과 `link.ts`이며, Patch·Snapshot 내부 헬퍼는 각 담당 문서의 범위입니다. 대부분 `export`되지 않은 내부 함수이고, `isLinkablePair`는 `link.ts`에서 export되지만 현재는 `linkNode` 내부에서만 호출됩니다.

#### 3.7.1. `findChildMatches.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `readKey(node)` | `VNode` → `string` 또는 `undefined` | 요소의 `attributes`에서 `key` 값만 읽는다. 빈 문자열도 key다. | key 읽기 규칙을 한 곳에 모아, `id`나 다른 속성을 key로 오인하지 않게 한다. |
| `findDuplicateKeys(prevChildren, nextChildren)` | 두 자식 배열 → `Set<string>` | 각 목록 안에서 두 번 이상 나온 key를 찾는다. prev/next에 하나씩 있는 key는 중복이 아니다. | 중복 key를 식별자로 쓰지 않는 규칙을 매칭 전에 확정한다. |
| `indexPreviousChildren(prevChildren, duplicateKeys)` | 이전 자식 배열, 중복 key → `{ keyedChildren, unkeyedChildren }` | 고유 key는 `Map`, keyless·중복 key는 순서 목록으로 나눈다. | key 조회와 순서 대응을 분리해 `matchNextChildren`을 단순하게 만든다. |
| `matchNextChildren(nextChildren, duplicateKeys, keyedChildren, unkeyedChildren)` | 다음 자식 배열, 색인 → `{ matches, usedPrevious }` | 다음 자식마다 key 조회 또는 순서 대응을 하고 `matched`/`inserted`를 만든다. | "고유 key 실패는 insert, keyless는 순서" 규칙을 한 루프에 모은다. |
| `findRemovedMatches(prevChildren, usedPrevious)` | 이전 자식 배열, 사용된 prev 집합 → `ChildMatch[]` | 짝이 되지 않은 이전 자식을 `removed`로 만든다. | 다음 순서 매칭 결과 뒤에 이전 순서 제거를 붙이는 반환 순서를 지킨다. |

#### 3.7.2. `collectMoveChanges.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `collectMatchedChildren(prevChildren, matches)` | 이전 자식 배열, 매칭 결과 → `{ previousOrder, targetOrder }` | 대응된 노드만 이전 순서·다음 순서로 나열한다. | 삽입·제거 대상을 이동 판정에서 제외한다. |
| `findMovedChildren(previousOrder, targetOrder)` | 두 순서 배열 → `VNode[]` | 작업 목록을 목표 순서로 맞추며 이동 대상을 고른다. | 입력 배열을 바꾸지 않고 이동 계획만 만든다. 최소 이동 횟수는 보장하지 않는다. |
| `createMoveCommands(movedChildren, nextParent, matches)` | 이동 대상, 다음 부모, 매칭 결과 → `move[]` | 각 move의 `parent`·`before`를 채우고 역순으로 만든다. | 기준 형제가 먼저 제자리에 오도록 명령 순서를 고정한다. |

#### 3.7.3. `orderChanges.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `buildDependencyGraph(changes)` | `DiffCommand[]` → `DependencyGraph` | 명령 배열을 의존성 그래프로 바꾼다. | 정렬과 그래프 생성을 분리한다. |
| `indexCommandMetadata(changes)` | `DiffCommand[]` → `{ createdBy, replacementByTarget }` | 생성 노드와 replace 대상의 인덱스를 한 번에 모은다. | 의존성 검사마다 배열을 다시 스캔하지 않게 한다. |
| `addCreatedDependency(target, index, createdBy, graph)` | 대상, 명령 인덱스, 생성 색인, 그래프 → `void` | `target`이 새로 만들어지는 VNode면 생성 명령을 먼저 오게 한다. | `parent`·`before`가 새 노드인 경우를 한 곳에서 처리한다. |
| `isVNode(node)` | `VNode` 또는 `VRoot` → `boolean` | `nodeType` 유무로 VNode와 VRoot를 구분한다. | VRoot에는 생성 명령이 없으므로 의존성 대상에서 제외한다. |
| `addDependency(graph, before, after)` | 그래프, 두 인덱스 → `void` | `before → after` edge를 추가하고 indegree를 올린다. | self·중복 edge를 한 곳에서 거른다. |
| `stableTopologicalSort(changes, graph)` | 명령 배열, 그래프 → `DiffCommand[]` | indegree 0부터 꺼내며 원래 순서를 유지한다. | 실행 순서 계산을 그래프 생성과 분리한다. |
| `insertSorted(indices, value)` | 정렬된 인덱스 배열, 새 인덱스 → `void` | ready 목록에 원래 인덱스 순서를 유지해 삽입한다. | 안정 정렬의 "원래 순서"를 보장한다. |

#### 3.7.4. `link.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `isLinkablePair(prev, next)` | 두 `VNode` → `boolean` | 같은 실제 DOM을 재사용할 수 있는지 판정한다. | `linkNode`의 부작용과 판정을 분리한다. 자세한 규칙은 3.4. |

`linkNode`는 4장 계약 표에 정리되어 있습니다.

#### 3.7.5. 별도 private 헬퍼가 없는 함수

`diff`, `collectChildChanges`, `collectNodeChanges`는 파일 안에 별도 private 헬퍼가 없어 여기에 따로 적지 않았습니다. `findAttributeUpdates`와 `findPropertyUpdates`는 `collectNodeChanges`가 호출하는 공개 함수이며 3.4와 4장에 설명되어 있습니다.

---

## 4. 함수별 계약 표

| 함수 | 입력 | 출력 | 책임 | 하지 않는 일 |
|---|---|---|---|---|
| `diff` | `prevRoot`, `nextRoot` | `DiffCommand[]` | 루트 DOM 연결, 자식 비교 시작, 최종 정렬 | 실제 DOM 변경, 매칭 규칙 결정 |
| `collectChildChanges` | 이전·다음 부모 | `DiffCommand[]` | 매칭 결과를 insert/remove로 번역, 하위 변경·이동 취합 | 전역 실행 순서 보장, DOM 변경 |
| `findChildMatches` | 이전·다음 자식 배열 | `ChildMatch[]` | key/순서로 짝·삽입·제거 결정 | 내용 비교, 재귀, 이동 판정 |
| `collectNodeChanges` | 대응된 `prev`, `next` | `DiffCommand[]` | replace/update 판정, 유지 노드 연결, 자식 재귀 | 형제 이동 판정, DOM 변경 |
| `linkNode` | `prev`, `next` | `boolean` | 유지 가능한 쌍에 실제 DOM 참조 연결 | 매칭 결정, DOM 변경 |
| `findAttributeUpdates` | 이전·다음 `attributes` | `AttributeUpdate` | 추가·변경·제거 계산, 나열 순서 무시 | DOM 반영 |
| `findPropertyUpdates` | 이전·다음 `properties` | `setProperties`/`removeProperties` | 값의 추가·변경·제거 계산 | DOM 반영, 기본값 추측 |
| `collectMoveChanges` | 이전 자식 순서, 다음 부모, 매칭 결과 | `move` 명령 배열 | 대응 노드만 이동 판정, 역순 명령 생성 | insert/remove 생성, DOM 변경 |
| `orderChanges` | `DiffCommand[]` | `DiffCommand[]` | 생성→참조, move→replace 의존성 정렬 | 매칭·이동의 의미적 유효성 검증 |

`linkNode`는 `isLinkablePair`로 "같은 노드 종류 + (텍스트이거나 같은 태그)"인지 확인합니다. 이 조건을 통과하지 못하면 `replace` 대상입니다.

내부 헬퍼(`readKey`, `findDuplicateKeys`, `isLinkablePair`, `buildDependencyGraph` 등)는 3.7에 정리했습니다.

---

## 5. 설계 결정과 이유

### D1. 매칭과 변경 계산을 분리한다

- `findChildMatches`는 **누가 누구와 짝인가**를 결정하고, `collectNodeChanges`는 **그 짝을 재사용할 수 있는지와 내용이 어떻게 달라졌는가**를 판단합니다.
- 두 책임을 섞으면 재귀할 때마다 "이 노드가 같은 노드인가"를 다시 판단하게 되고, 경로에 따라 다른 대응이 나올 수 있습니다.
- `P1-MATCH-REMOVE-01`에서 **매칭 경로를 하나로 통일**한 이유도 같습니다. 경로가 두 개면 유지 노드의 DOM 연결 시점이 어긋날 수 있습니다.
- 관련 테스트: DIFF-01, DIFF-08

### D2. Diff가 유지 노드의 DOM 참조를 연결한다

- `P1-PATCH-LINK-02`에 따라, Diff는 매칭된 유지·이동·수정 노드와 루트에 `prev.dom`을 `next.dom`으로 연결합니다.
- 삽입·교체 노드는 연결하지 않고 `null`로 둡니다. Patch가 새 DOM을 만들면서 연결합니다.
- 이렇게 하면 **매칭은 한 번만** 수행됩니다. Patch가 다시 매칭하지 않으므로, 두 구현이 서로 다른 대응을 만드는 문제가 사라집니다. Patch는 실제 DOM 변경과 새 노드 생성에 집중할 수 있습니다.
- 관련 테스트: DIFF-01, NODE-COMMAND-02, IT-01~08

### D3. key 우선, keyless 순서 fallback, 중복 key 무효화

- `P1-CONF-03`의 규칙을 그대로 따릅니다.
- key는 노드의 정체성입니다. 같은 key + 같은 태그는 유지/수정, 같은 key + 다른 태그는 제자리 교체입니다. 코드가 "key 변경"을 직접 감지하지는 않습니다. 이전 key가 다음에 없고 새 key가 다음에만 있으면 결과적으로 `removed` + `inserted`가 되고, 이를 "다른 노드"로 해석합니다.
- key가 없으면 정체성을 판단할 근거가 없으므로 **같은 부모 안의 출현 순서**가 유일한 안정적인 규칙입니다.
- 중복 key는 "어느 쪽이 같은 노드인가"를 결정할 수 없으므로 key 식별자에서 제외하고 순서 대응으로 완화합니다. Patch를 중단하지 않기 위한 선택입니다.
- 관련 테스트: DIFF-04, DIFF-07~09, ORDER-04, CONF-03

### D4. 삽입·제거와 이동을 분리한다

- 삽입·제거는 목록의 인덱스를 바꿉니다. 인덱스 변화를 그대로 이동으로 보면 오탐이 발생합니다.
- 그래서 `collectMoveChanges`는 **대응된 노드만** 추려 이전 순서와 목표 순서를 비교합니다.
- 이 분리 덕분에 `A B C → A C` 같은 삭제에서 `C`를 이동시키지 않습니다. (MOVE-03)
- 관련 테스트: MOVE-03, MOVE-05, DIFF-09

### D5. move는 역순으로 만들고, 전체 명령은 위상 정렬한다

- 이동 명령끼리는 **기준 형제가 먼저 제자리에 있어야** 합니다. 그래서 오른쪽 기준 형제를 먼저 확정하도록 역순으로 만듭니다.
- 삽입·교체가 만든 노드를 참조하는 명령은 그 생성 명령보다 뒤에 와야 합니다. 이건 지역적인 역순만으로 해결되지 않으므로 **전역 위상 정렬**이 필요합니다.
- 두 장치를 분리한 이유는 책임이 다르기 때문입니다. 역순은 "move끼리의 순서", 위상 정렬은 "모든 명령 사이의 생성 의존성"을 다룹니다.
- 관련 테스트: MOVE-02, MOVE-06, ORDER-01~05

### D6. attribute와 property를 분리한다

- HTML 속성(`attributes`)과 DOM 프로퍼티(`properties`)는 같은 이름이어도 다른 상태입니다. 예를 들어 `checked` 속성과 `input.checked` 프로퍼티는 서로 다를 수 있습니다.
- 속성은 이름·값을 비교하고, 프로퍼티는 현재 값(예: `value`, `checked`, `selected`)을 별도로 비교합니다. `false`나 빈 문자열로의 변경도 누락하지 않습니다.
- 속성의 **나열 순서만 다른 경우**는 변경으로 보지 않습니다. `class="a" title="x"`와 `title="x" class="a"`는 같은 상태입니다.
- 관련 테스트: DIFF-03, DIFF-05

---

## 6. 실패 모드와 엣지 케이스

### 6.1. 실제 예외와 검증 경계

| 상황 | 코드의 처리 | 이유·주의 |
|---|---|---|
| 유지 노드의 `prev.dom`이 `null` | `linkNode`가 예외를 던진다 | Diff 전제 위반. 연결되지 않은 VDOM으로 명령을 만들면 Patch가 적용할 수 없다. |
| 같은 다음 VNode를 두 번 생성 | `orderChanges`가 예외를 던진다 | 정상 Diff에서는 한 노드를 만드는 명령이 하나여야 한다. |
| 같은 이전 VNode를 두 번 replace | `orderChanges`가 예외를 던진다 | 한 대상을 두 번 교체하는 구조적 오류다. |
| 순환 의존성 | `orderChanges`가 예외를 던진다 | 정상 Diff에서는 나오면 안 되는 구조적 오류다. |
| `parent`가 제거 대상 | `orderChanges`가 검증하지 않는다 | 정렬은 의미적 유효성을 고치지 않는다. 매칭·수집 단계의 전제다. |

### 6.2. 오해하기 쉬운 정상 동작

| 상황 | 코드의 처리 | 이유·주의 |
|---|---|---|
| 고유 key가 이전에 없음 | `inserted` → `insert` | key는 정체성이다. 순서 대응으로 fallback하면 무관한 노드를 비교하게 된다. |
| 한쪽 목록에 중복 key | 해당 key를 keyless 순서 대응으로 보낸다 | 어느 노드가 같은지 결정할 수 없다. Patch를 중단하지 않고 순서로 완화한다. |
| 같은 key + 다른 태그 | `matched` → `replace` | 같은 정체성의 제자리 교체. 이동은 별도 `move`가 담당한다. |
| 이전 key가 다음에 없고 새 key가 다음에만 있음 | 이전은 `removed`, 다음은 `inserted` | 코드가 "변경"을 직접 감지하는 것이 아니다. 각 key의 존재 여부만 보고, 결과적으로 key 변경처럼 보인다. |
| 교체 대상의 하위 트리 | 순회하지 않는다 | Patch가 새 하위 트리를 만든다. 이전 하위 트리에 중복 명령을 만들지 않는다. |
| 연속 삽입 / `before`가 새 노드 | `before`는 다음 VDOM의 오른쪽 형제, 생성 의존성은 `orderChanges`가 처리 | 결과 배열 기준으로 잡으면 목표 트리와 무관한 이웃을 기준으로 삼거나 생성 의존성을 표현하지 못한다. |
| 이동 대상이 여러 개 | move 명령을 역순으로 만든다 | 기준 형제가 아직 이동하지 않았으면 이동 결과가 어긋난다. |
| 양쪽 자식이 모두 빔 | `collectChildChanges`가 빈 배열을 반환한다 | 하위 함수를 호출하지 않는다. |
| 변경 없음 | 빈 배열 | 변경 없는 노드에 명령을 만들지 않는다. |
| 속성 순서만 다름 | 변경 없음 | 이름·값만 비교한다. |
| keyless 순서 교환 (`A B → B A`) | `move` 없이 위치별 `update` | key가 없고 태그가 같은 두 형제의 텍스트가 A·B인 경우. 정체성이 없어 순서로 대응한다. (MOVE-05 / DIFF-09) |

### 6.3. 증상 → 먼저 볼 곳

| 증상 | 먼저 볼 곳 |
|---|---|
| 연속 삽입 순서가 뒤집힘 | `collectChildChanges`의 `before`, `orderChanges`의 생성 의존성 |
| 여러 항목 이동 후 순서가 깨짐 | `collectMoveChanges`의 역순 생성, `orderChanges`의 move→replace |
| 변경 없는 자손의 `dom`이 비어 있음 | `collectNodeChanges`의 재귀, `linkNode` |
| keyless 교환에서 `move`를 기대함 | 3.3의 keyless 규칙, DIFF-09 |
| 같은 key인데 `replace`가 나옴 | 두 노드의 태그가 같은지, P1-CONF-03 |
| 명령 순서가 예상과 다름 | `orderChanges`의 의존성 그래프 |

---

## 7. 테스트 근거

| 테스트 | 확인하는 것 |
|---|---|
| DIFF-01 | 같은 데이터를 다시 비교하면 빈 배열, 유지 노드의 DOM 연결 |
| DIFF-02 | 텍스트만 바뀌면 요소 교체 없이 텍스트 `update` |
| DIFF-03 | 속성 추가·변경·제거, 속성 나열 순서 무시 |
| DIFF-04 | 같은 key + 다른 태그 → 하위 중복 없이 `replace` |
| DIFF-05 | `value`·`checked`·`selected`의 변경, `false`·빈 문자열 누락 없음 |
| DIFF-06 | 중첩 텍스트 하나만 바뀌면 부모·형제 명령 없음 |
| DIFF-07 | 같은 key 형제의 이동과 텍스트 수정이 함께 나옴 |
| DIFF-08 | keyed는 key로, keyless는 순서로 대응 |
| DIFF-09 | keyless 순서 교환은 `move`가 아니라 위치별 `update` |
| NODE-COMMAND-01·02 | replace/update/재귀 분기, 변경 없는 자손 연결, 교체 하위 트리 미순회 |
| MOVE-01~07 | 이동 없음, 순열 이동, 삽입·삭제 혼합, 대상·기준 형제 유효성 |
| ORDER-01~05 | 생성→참조 의존성, remove 대상 기준 금지, move→replace 순서 |
| CONF-03 (P1-CONF-03) | 중복 key, key가 바뀐 입력(remove + insert), 같은 key 태그 변경 규칙 |
| IT-01~08 | 실제 `parseHTML → createSnapshot → diff → applyPatch` 연결 |

작성 시점(2026-11-09) 기준 `npm run check`에서 22개 테스트 파일, 193개 테스트가 통과했습니다.
테스트 ID별 상세 입력·기대 결과는 `docs/p1_test_cases.md`와 `docs/p1_test_boards.md`를 따릅니다.

---

## 8. 어려웠던 점 / 배운 점

- **"이동"의 정의를 잡기까지**: 처음에는 인덱스가 바뀌면 이동이라고 생각했습니다. 하지만 삭제만 해도 뒤쪽 인덱스는 당겨집니다. 대응된 자식만 따로 뽑아 이전 순서와 목표 순서를 비교하고 나서야 "이동"을 정확히 정의할 수 있었습니다.
- **move 역순을 놓쳤던 이유**: 정렬 함수가 전체 순서를 맞춰 줄 것이라고 생각했습니다. `A B C → B C A`처럼 기준 형제가 뒤에서 움직이는 사례를 직접 그려보니, 이동 명령 자체를 오른쪽에서 왼쪽으로 만들어야 한다는 점이 보였습니다.
- **변경 없음과 연결 없음**: 부모에 `update`가 없으면 자식 비교를 생략하고 싶었습니다. 하지만 그러면 변경 없는 자손의 `dom`이 다음 VDOM에 연결되지 않아, 다음 Patch가 그 자손을 재사용하지 못합니다. "명령이 없다"와 "할 일이 없다"는 다르다는 것을 배웠습니다.
- **key fallback의 유혹**: 고유 key가 없을 때 순서 대응으로 넘어가면 편해 보였습니다. 하지만 실제로는 무관한 노드를 비교해 잘못된 `update`를 만들 수 있습니다. key는 정체성이라는 규칙을 끝까지 지키는 편이 안전했습니다.
- **매칭 경로를 하나로**: 초기에는 매칭 유틸리티가 두 곳에 있었습니다. 실제 Diff 경로와 테스트 준비 경로가 서로 다른 대응을 만들 수 있어서, 지금은 `findChildMatches` 한 경로만 남겼습니다.
- **정렬을 별도 단계로**: 명령을 만드는 재귀 함수들이 전역 순서까지 알게 하면 각 함수가 복잡해집니다. "수집"과 "정렬"을 나누니 각 함수의 책임이 선명해졌습니다.

---

## 9. 읽는 사람을 위한 확인 질문

1. keyless 목록 `A B → B A`에서 어떤 명령이 만들어질까요? `move`가 아닌 이유는 무엇인가요? → 3.3, DIFF-09
2. `A B C → B C A`에서 move 명령을 정방향으로 만들면 어떤 순서로 적용되어 실패할까요? 역순으로 만들면 왜 성공할까요? → 3.5, MOVE-02
3. 부모 요소에 속성·프로퍼티 변경이 없어도 자식 비교를 계속하는 이유는 무엇인가요? 재귀를 생략하면 다음 Patch에서 어떤 문제가 생길까요? → 3.4, NODE-COMMAND-02

<details>
<summary>짧은 해설 보기</summary>

1. keyless는 위치로 대응하므로 각 위치의 텍스트만 `update`되고 `move`는 만들어지지 않습니다.
2. 정방향은 `B`를 `C` 앞으로(이미 그 위치), `C`를 `A` 앞으로 → `C A B`가 되어 실패합니다. 역순은 `C`를 `A` 앞으로, `B`를 `C` 앞으로 → `B C A`가 됩니다.
3. 부모의 `update`가 없어도 자손의 `dom`을 연결해야 다음 Patch가 그 자손을 재사용합니다. 재귀를 생략하면 자손이 미연결(`null`)로 남습니다.

</details>
