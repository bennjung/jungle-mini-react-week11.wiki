# Phase 1 코드 설명 — 찬 (chan95821)

이 페이지는 Phase 1에서 내가 구현한 Diff 모듈을 코드를 열지 않아도 따라갈 수 있게 설명합니다. 실제 DOM을 바꾸지 않고, 이전·다음 VDOM의 차이를 실행 가능한 명령 목록으로 만드는 과정입니다.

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
  - [3.6. 내부 헬퍼 함수 — 트리에만 나오던 함수들](#36-내부-헬퍼-함수--트리에만-나오던-함수들)
- [4. 함수별 계약 표](#4-함수별-계약-표)
- [5. 설계 결정과 이유](#5-설계-결정과-이유)
- [6. 실패 모드와 엣지 케이스](#6-실패-모드와-엣지-케이스)
- [7. 테스트 근거](#7-테스트-근거)
- [8. 읽는 사람을 위한 확인 질문](#8-읽는-사람을-위한-확인-질문)

## 0. 한눈에 보는 Diff

Diff는 이전 VDOM과 다음 VDOM을 비교해 `DiffCommand[]`를 만듭니다. 이 단계에서 실제 DOM은 바뀌지 않습니다. Diff가 답하는 질문은 두 가지입니다.

1. 어떤 이전 노드와 어떤 다음 노드가 같은 노드인가? — **매칭**
2. 같은 노드 안에서 무엇이 달라졌는가? — **변경 계산**

그 결과를 `insert`·`remove`·`replace`·`update`·`move` 명령으로 정리하고, `orderChanges`가 실행 순서를 정합니다.

```mermaid
flowchart LR
    P["이전 VDOM<br/>dom 연결됨"] --> D["diff()"]
    N["다음 VDOM<br/>dom = null"] --> D
    D --> C["DiffCommand[]"]
    C --> O["orderChanges()<br/>도겸 담당"]
    O --> A["applyPatch()<br/>실제 DOM 변경"]
```

`diff()` 안에서는 부모 하나의 자식 목록마다 다음 판정을 합니다.

```mermaid
flowchart TB
    CC["collectChildChanges<br/>부모 하나의 자식 목록"]
    CC --> FM["findChildMatches<br/>짝·삽입·제거 결정"]
    FM -->|inserted| INS["insert 명령"]
    FM -->|removed| REM["remove 명령"]
    FM -->|matched| CN["collectNodeChanges<br/>대응 쌍 비교"]
    CN -->|"종류·태그 다름"| REP["replace 명령"]
    CN -->|"텍스트·속성·프로퍼티 변경"| UPD["update 명령"]
    CC --> CM["collectMoveChanges<br/>대응된 자식의 순서"]
    CM --> MOV["move 명령"]
```

`collectNodeChanges`는 요소의 자식 목록을 만나면 `collectChildChanges`를 다시 호출합니다. 이 재귀가 트리 전체를 훑는 방식입니다. 명령의 실행 순서는 마지막 `orderChanges`가 정합니다.

읽는 순서:

- 처음 읽는 분: **0 → 2 → 3.1~3.5 → 8**
- 코드를 함께 보는 분: **1 → 3 → 5 → 6**
- 설계 배경이 궁금한 분: **5 → 7**

---

## 1. 담당 범위와 협업 경계

### 설명하는 파일

| 파일 | 역할 |
|---|---|
| `src/vdom/diff/diff.ts` | 진입점. 루트 DOM 연결, 자식 비교 시작, `orderChanges` 호출 |
| `src/vdom/diff/collectChildChanges.ts` | 한 부모의 자식 목록 비교. 매칭 결과를 명령으로 번역하고 하위 변경·이동을 취합 |
| `src/vdom/diff/findChildMatches.ts` | 형제 목록의 짝·삽입·제거 결정 (key 우선, 없으면 순서) |
| `src/vdom/diff/collectNodeChanges.ts` | 대응 쌍 하나의 replace/update 판정, 유지 노드 연결, 자식 재귀 |
| `src/vdom/diff/collectMoveChanges.ts` | 대응된 자식만 골라 순서 이동 판정 |
| `src/vdom/link.ts` | 연결 가능한 노드 쌍인지 판정하고 실제 DOM 참조를 연결 |
| `src/vdom/diff/findAttributeUpdates.ts` | HTML 속성의 추가·변경·제거 계산 |
| `src/vdom/diff/findPropertyUpdates.ts` | DOM 프로퍼티의 추가·변경·제거 계산 |
| `src/vdom/diff/types.ts` | `Parent`, `ChildMatch`, `AttributeUpdate` 타입 |

`orderChanges`(최종 정렬)는 도겸 담당이라 이 페이지에서 설명하지 않습니다.

### 경계

| 모듈 | Diff와의 접점 |
|---|---|
| Snapshot (`createSnapshot`) | Diff의 입력이 되는 다음 VDOM을 만든다. 새 Snapshot의 `dom`은 모두 `null`이다. |
| Patch (`applyPatch`) | Diff가 만든 `DiffCommand[]`를 받아 실제 DOM을 바꾼다. |
| `orderChanges` (도겸 담당) | Diff가 모은 명령의 실행 순서를 정한다. 이 페이지에서는 호출 지점만 다룬다. |
| History·핸들러 | Patch가 끝난 VDOM과 HTML 원문을 저장하고, 복원 시 실제 화면을 다시 렌더링한다. 이 페이지에서는 다루지 않는다. |

Diff는 **비교와 참조 연결**까지 담당하고, **실제 DOM 생성·변경**은 Patch에 넘깁니다. 이 경계가 이 모듈을 읽는 핵심입니다.

---

## 2. 입력과 출력 계약

### 먼저 알아둘 용어

| 용어 | 이 페이지에서의 의미 |
|---|---|
| VDOM / VNode / VRoot | VDOM은 `VNode`로 구성된 가상 트리다. `VNode`는 요소(`nodeType: 1`) 또는 텍스트(`nodeType: 3`) 하나이고, `VRoot`는 실제 영역 컨테이너에 대응하는 논리적 루트다. |
| `dom` | VNode·VRoot에 연결된 실제 DOM 참조. 아직 연결되지 않았으면 `null`. |
| key / keyless | 요소의 `attributes`에 있는 `key` 속성 값 / 그런 속성이 없는 상태. 텍스트 노드는 항상 keyless다. |
| attribute / property | HTML에 기록된 속성(`attributes`) / 실제 DOM 객체가 가진 현재 값(`properties`). |
| 매칭 결과 | `matched`·`inserted`·`removed`. 아직 `DiffCommand`가 아니다. |
| 연결 가능 | 대응된 두 노드가 같은 `nodeType`이고, 텍스트이거나 `tagName`이 같아 실제 DOM을 재사용할 수 있는 상태. `matched`와 다르다. |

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
5. **`diff()`가 반환한 순서대로 실행하면 목표 트리가 된다.** 이 순서는 `orderChanges`가 보장한다.
6. **변경이 없으면 빈 배열이다.** 변경 없는 노드에 명령을 만들지 않는다.
7. **속성의 나열 순서는 변경으로 보지 않는다.** 이름과 값만 비교한다.

> 3번과 4번은 "Diff가 어디까지 책임지는가"를 보여주는 경계입니다. 유지되는 노드는 Diff가 연결하고, 새로 만들어질 노드는 Patch가 연결합니다.

---

## 3. 단계별 설명

3장은 함수 호출 관계를 한 번만 정리하고, 각 절에서 호출 하나씩 설명합니다. `insert`·`remove`·`replace`·`update`·`move`는 함수가 아니라 이 호출들이 반환하는 **명령**입니다.

```text
diff (3.1)
├─ collectChildChanges (3.2)
│  ├─ findChildMatches (3.3)
│  │  ├─ readKey (findDuplicateKeys·indexPreviousChildren·matchNextChildren가 공유)
│  │  ├─ findDuplicateKeys
│  │  ├─ indexPreviousChildren
│  │  ├─ matchNextChildren
│  │  └─ findRemovedMatches
│  ├─ collectNodeChanges (3.4) — matched마다
│  │  ├─ linkNode
│  │  │  └─ isLinkablePair
│  │  ├─ findAttributeUpdates
│  │  ├─ findPropertyUpdates
│  │  └─ collectChildChanges (3.2, 재귀)
│  └─ collectMoveChanges (3.5)
│     ├─ collectMatchedChildren
│     ├─ findMovedChildren
│     └─ createMoveCommands
└─ orderChanges (도겸 담당, 범위 밖)
```

각 절은 **하는 일 → 처리 순서 → 이유 → 하지 않는 일** 순서로 읽으면 됩니다.

### 3.1. `diff()` — 진입점

`diff(prevRoot, nextRoot): DiffCommand[]`

1. `nextRoot.dom = prevRoot.dom`으로 루트 참조를 물려준다.
2. `collectChildChanges(prevRoot, nextRoot)`로 루트의 자식부터 비교를 시작한다.
3. `orderChanges(changes)`에 넘겨 실행 순서를 정리한 배열을 반환한다.

이 함수의 몫은 1·2이고, 3은 `orderChanges`에 위임합니다.

**왜 루트를 먼저 연결할까?** 루트 자체는 태그·속성이 없는 논리적 컨테이너입니다. 실제 영역은 그대로 유지되므로, 다음 VDOM의 루트도 같은 실제 DOM을 가리켜야 합니다. 그래야 이후 Patch가 "이 루트 아래"에서 작업할 수 있습니다.

**하지 않는 일:** 실제 DOM 변경, 매칭 규칙 결정, 명령의 의미적 유효성 검증.

**전제:** 유지되는 이전 노드의 `dom`이 `null`이면 `linkNode`가 오류를 던집니다. Diff를 호출하기 전에 이전 VDOM이 실제 화면과 연결되어 있어야 한다는 뜻입니다.

### 3.2. `collectChildChanges()` — 자식 목록 비교의 조립자

`collectChildChanges(prevParent, nextParent): DiffCommand[]`

한 부모의 자식 목록을 비교해, 그 아래에서 필요한 명령을 모두 모읍니다. 실행 순서는 아직 보장하지 않습니다.

**처리 순서**

1. 양쪽 `childNodes`가 모두 비면 `[]`를 반환한다.
2. `findChildMatches`로 `ChildMatch[]`를 받는다.
3. 매칭 결과를 반환된 순서대로 처리한다.
   - `inserted` → `insert` 명령
   - `removed` → `remove` 명령
   - `matched` → `collectNodeChanges`가 만든 명령
4. `collectMoveChanges`를 호출해 `move` 명령을 뒤에 붙인다.

여기서 `matched`·`inserted`·`removed`는 **매칭 결과**이고, `insert`·`remove`·`replace`·`update`·`move`는 **명령**입니다. 이 함수가 둘 사이를 번역합니다.

**삽입 기준 `before`**

`insert`의 `before`는 **다음 VDOM에서 그 노드의 바로 오른쪽 형제**입니다. `before`가 `null`이면 맨 뒤입니다.

기존 트리가 `A B C`, 목표 트리가 `X Y A B C`라고 합시다.

- 다음 VDOM에서 `X`의 오른쪽 형제는 `Y`입니다.
- `Y`의 오른쪽 형제는 `A`입니다.
- 그래서 명령은 `X`를 `Y` 앞에, `Y`를 `A` 앞에 넣는 형태로 수집됩니다.
- `X`의 기준인 `Y`는 아직 만들어지지 않았습니다. `Y`를 만드는 명령이 `X`보다 먼저 실행되어야 합니다. `orderChanges`가 이 생성 의존성을 정렬합니다.
- 실행 결과는 `Y A B C`가 된 뒤 `X Y A B C`가 됩니다.

`X`를 먼저 실행하면 `before`인 `Y`의 `dom`이 `null`이라 Patch가 삽입 지점을 찾지 못합니다. 기준을 "결과 배열의 다음 명령 노드"로 잡으면, 정렬 전 배열의 이웃은 목표 트리의 이웃이 아니고 정렬 과정에서 명령 순서도 바뀝니다. 기준은 항상 **목표 트리**에서 찾습니다.

**하지 않는 일:** 전역 실행 순서 정렬, 실제 DOM 변경.

### 3.3. `findChildMatches()` — 누구와 누구를 비교할 것인가

`findChildMatches(prevChildren, nextChildren): ChildMatch[]`

이 함수는 **짝만 정합니다.** 내용이 같은지, 자식이 어떻게 달라졌는지는 보지 않습니다.

**처리 순서**

1. `findDuplicateKeys` — 각 목록 안에서 두 번 이상 나온 key를 모은다. 이전·다음에 하나씩 있는 같은 key는 중복이 아니다.
2. `indexPreviousChildren` — 이전 자식을 고유 key `Map`과 keyless 목록으로 나눈다. 중복 key는 keyless 목록으로 간다.
3. `matchNextChildren` — 다음 자식을 순서대로 본다.
   - 고유 key가 있으면 `Map`에서 찾는다. 있으면 `matched`, 없으면 `inserted`. 이때 keyless 목록은 소비하지 않는다.
   - key가 없거나 중복 key이면 keyless 목록에서 앞에서부터 하나 꺼내 `matched`로 묶는다. 목록이 비면 `inserted`.
4. `findRemovedMatches` — 짝이 되지 않은 이전 자식을 `removed`로 만든다.
5. 반환은 `[...다음 순서의 matched·inserted, ...이전 순서의 removed]`다.

| 상황 | 매칭 결과 |
|---|---|
| 같은 `key` + 같은 태그 | `matched` (이후 `update` 또는 자식 재귀) |
| 같은 `key` + 다른 태그 | `matched` (이후 `replace`) |
| 다음에만 있는 고유 `key` | `inserted` (순서 대응으로 대체하지 않음) |
| 이전에만 있는 `key` | `removed` |
| 한쪽 목록이라도 `key`가 중복 | 그 `key`는 식별자에서 제외하고, keyless 순서 대응 |
| `key`가 없음 (텍스트 포함) | keyless끼리 이전 목록 순서대로 `matched` |

핵심 규칙을 조금 더 풀어보겠습니다.

- **고유 key의 매칭 실패는 순서 대응으로 넘어가지 않습니다.** key는 "이 노드는 저 노드다"라는 정체성 선언입니다. key가 있는데 이전에 같은 key가 없다면, 그 노드는 새 노드로 보는 것이 맞습니다. 여기서 순서 대응을 하면 서로 무관한 노드를 비교해 엉뚱한 `update`를 만들 수 있습니다.
- **중복 key는 key 식별자로 쓰지 않습니다.** 편집기에서 같은 key를 두 번 입력할 수 있기 때문에, 중복 key를 그대로 믿으면 "어느 쪽이 같은 노드인가"를 결정할 수 없습니다. 그래서 중복된 key는 keyless 노드와 함께 **출현 순서**로 대응시킵니다. 이때도 원본 `key` 속성은 삭제하지 않습니다.
- **빈 문자열 key도 key로 봅니다.** `key=""`는 keyless가 아니라 고유 key `''`입니다. `key` 속성 자체가 없을 때만 keyless입니다.
- **keyless 대응은 keyed 자식을 건너뜁니다.** keyless 목록에는 keyless·중복 key 노드만 들어가므로, keyed 자식은 순서 대응의 자리를 차지하지 않습니다. 예를 들어 이전 `[key="a", B]`, 다음 `[key="a", B2]`라면 `B2`는 keyless 목록의 첫 노드인 `B`와 대응합니다.
- **key는 식별에만 쓰고, 속성에서 제거하지 않습니다.** `key`도 HTML 속성으로 실제 DOM에 렌더링됩니다.

반환 순서도 중요합니다. **다음 자식 순서대로 `matched`/`inserted`를 만들고, 마지막에 이전 순서대로 `removed`를 붙입니다.** 이 순서가 `collectMoveChanges`의 `targetOrder`를 만드는 바탕이 됩니다.

**하지 않는 일:** 내용 비교, 자식 재귀, 이동 판정.

내부 헬퍼(`readKey`, `findDuplicateKeys`, `indexPreviousChildren`, `matchNextChildren`, `findRemovedMatches`)의 역할은 3.6.1에 정리했습니다.

### 3.4. `collectNodeChanges()` — 대응 쌍 하나를 비교

`collectNodeChanges(prev, next): DiffCommand[]`

대응이 정해진 한 쌍을 받아, 실제 DOM을 재사용할 수 있는지 보고 내용 변경을 계산합니다.

**처리 순서**

1. **`linkNode`** — 연결할 수 없으면(노드 종류·태그가 다르면) 여기서 `replace` 하나를 반환하고 끝냅니다. 하위 트리는 비교하지 않습니다. 연결할 수 있으면 `next.dom = prev.dom`으로 참조를 연결합니다.
2. **텍스트** — `nodeValue`만 비교해 `[]` 또는 `update`를 반환합니다.
3. **요소** — `findAttributeUpdates`와 `findPropertyUpdates`로 자기 상태를 비교합니다. 변경이 있으면 하나의 `update` 명령에 두 결과를 합칩니다.
4. **자식** — 요소가 살아남았으면 `collectChildChanges`로 자식 목록을 비교합니다. 양쪽이 모두 비면 그 함수가 빈 배열을 반환하므로, 호출 전에 자식 유무를 따로 검사하지 않습니다.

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

같은 key + 다른 태그는 `matched`이지만 연결 가능하지 않습니다. 그래서 `replace`가 됩니다. `isLinkablePair`는 key, 속성, 프로퍼티, 자식, `prev.dom`의 연결 여부를 보지 않습니다. 그 판단은 각각 `findChildMatches`, `collectNodeChanges`, `linkNode`의 몫입니다.

예:

- `<div>A</div>` ↔ `<div>B</div>` → 같은 태그 → 연결 가능 → 텍스트 `update`와 자식 재귀
- `<div>A</div>` ↔ `<p>A</p>` → 다른 태그 → 연결 불가 → `replace`
- 텍스트 `"A"` ↔ 텍스트 `"B"` → 둘 다 텍스트 → 연결 가능 → `update`
- 요소 ↔ 텍스트 → `nodeType` 다름 → 연결 불가 → `replace`

**왜 `linkNode`와 분리했나?** `isLinkablePair`는 부작용 없는 판정만 하고, `linkNode`는 판정 후 `next.dom = prev.dom`을 연결하며 `prev.dom`이 `null`이면 예외를 던집니다. 판정과 부작용을 나누면 각 함수의 책임이 선명해지고, 판정 규칙만 따로 검증할 수 있습니다.

여기서 놓치기 쉬운 점이 하나 있습니다. **요소 자체에 변경이 없어도 자식 재귀로 내려갑니다.** 부모의 `update`가 없다고 재귀를 생략하면, 변경 없는 자손의 `dom` 참조가 다음 VDOM에서 `null`로 남습니다. 다른 변경 때문에 Patch가 실행되면 종료 시 `assertAllLinked`가 미연결 노드를 발견해 실패합니다. 이후 비교에서도 그 노드가 유지 대상이 되는 순간 `linkNode`가 `prev.dom`을 찾지 못합니다. "변경이 없다"와 "연결할 것이 없다"는 다릅니다.

`replace`일 때 하위를 순회하지 않는 것도 의도입니다. Patch가 새 하위 트리를 만들 것이므로, 이전 하위 트리에 대한 명령을 중복으로 만들 필요가 없습니다.

**하지 않는 일:** 형제 간 이동 판정, 실제 DOM 변경.

### 3.5. `collectMoveChanges()` — 이동만 따로 판정

`collectMoveChanges(prevChildren, nextParent, matches): move[]`

삽입·제거가 섞인 목록에서 **인덱스 변화는 이동이 아닙니다.** `A B C`에서 `A`를 지우면 `B`와 `C`의 인덱스가 하나씩 당겨지지만, `B`와 `C`는 이동한 것이 아닙니다. 이걸 이동으로 오인하면 불필요한 `move`가 쏟아집니다.

**처리 순서**

1. `collectMatchedChildren` — `matched`만 골라 두 배열을 만든다.
   - `targetOrder`: 다음 자식 순서대로 나열한 이전 VNode
   - `previousOrder`: 이전 자식 순서대로 나열한 같은 VNode
2. `findMovedChildren` — `targetOrder`의 각 노드를 `previousOrder`에서의 위치 번호로 바꾼다. 이 위치 수열에서 **최장 증가 부분 수열(LIS)** 을 찾아, LIS에 속한 노드는 상대 순서가 이미 맞으므로 그대로 둔다. 나머지만 이동 대상으로, `targetOrder` 순서로 반환한다.
3. `createMoveCommands` — 이동 대상마다 다음 VDOM의 오른쪽 형제를 `before`로 채우고, 이동 대상 배열을 뒤집어 명령을 만든다.

이 알고리즘은 **같은 부모 아래 일대일 대응된 기존 형제의 순서 변경**에서 이동 명령 수를 최소로 만듭니다. 전체 DOM 작업이나 실행 시간의 최소를 뜻하지는 않습니다. 테스트 명세는 최소 이동 횟수를 강제하지 않으며, 현재 구현이 더 강한 성질을 가진다고 해서 테스트 계약이 바뀌지는 않습니다(P1-MOVE-PERF-01). 시간 복잡도는 O(n²), 추가 공간은 O(n)입니다.

#### 예 1 — `A B C → B C A`

- `targetOrder = [B, C, A]`, `previousOrder = [A, B, C]`
- 위치 수열은 `[1, 2, 0]`
- LIS는 `[1, 2]`, 즉 `B`와 `C`다. 이 둘은 유지한다.
- 이동 대상은 `A` 하나다. `A`의 다음 오른쪽 형제는 없으므로 `before = null`, 즉 맨 뒤로 보낸다.
- 결과는 `B C A`다. 한 번의 이동으로 끝난다.

#### 예 2 — `A B C → C B A`

- 위치 수열은 `[2, 1, 0]`
- LIS 길이는 1이다. 동률이면 목표 순서의 뒤쪽에서 끝나는 수열을 고르므로 `A`를 유지한다. `A B → B A`에서 `A`를 유지하고 `B`를 옮기는 규칙과 같다.
- 이동 대상은 `targetOrder` 순서로 `[C, B]`다.
- `createMoveCommands`는 이를 뒤집어 `[B, C]` 순서로 명령을 만든다.
  1. `B`를 `A` 앞으로: `A B C` → `B A C`
  2. `C`를 `B` 앞으로: `B A C` → `C B A`
- 정방향 `[C, B]`로 만들면:
  1. `C`를 `B` 앞으로: `A B C` → `A C B`
  2. `B`를 `A` 앞으로: `A C B` → `B A C` (목표 `C B A`와 다름)

#### move 명령을 역순으로 만드는 이유

이동 대상이 여러 개일 때, 기준 형제(`before`)가 아직 이동하지 않았을 수 있습니다. 각 `move`의 `before`는 다음 VDOM의 오른쪽 형제입니다. 목표의 오른쪽부터 확정하면, 먼저 옮긴 노드가 나중에 다시 밀리지 않습니다. 그래서 `createMoveCommands`는 이동 대상 배열을 뒤집어 명령을 만듭니다.

이 보완이 없으면 이후 정렬 단계가 정확해도 이동 결과가 어긋날 수 있습니다. 이동 대상 선택(LIS)과 명령 생성 순서(역순)는 서로 다른 문제입니다.

**하지 않는 일:** 삽입·제거 생성, 실제 DOM 변경.

`collectMatchedChildren`·`findMovedChildren`·`createMoveCommands`의 역할은 3.6.2에 정리했습니다.

### 3.6. 내부 헬퍼 함수 — 트리에만 나오던 함수들

앞의 절에서 이름만 보였던 함수를 여기서 정리합니다. 범위는 이 페이지에서 설명하는 Diff 함수와 `link.ts`이며, `orderChanges`·Patch·Snapshot 내부 헬퍼는 각 담당 문서의 범위입니다. 대부분 `export`되지 않은 내부 함수이고, `isLinkablePair`는 `link.ts`에서 export되지만 현재는 `linkNode` 내부에서만 호출됩니다.

#### 3.6.1. `findChildMatches.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `readKey(node)` | `VNode` → `string` 또는 `undefined` | 요소의 `attributes`에서 `key` 값만 읽는다. 빈 문자열도 key다. | key 읽기 규칙을 한곳에 모아, `id`나 다른 속성을 key로 오인하지 않게 한다. |
| `findDuplicateKeys(prevChildren, nextChildren)` | 두 자식 배열 → `Set<string>` | 각 목록 안에서 두 번 이상 나온 key를 찾는다. 이전·다음에 하나씩 있는 key는 중복이 아니다. | 중복 key를 식별자로 쓰지 않는 규칙을 매칭 전에 확정한다. |
| `indexPreviousChildren(prevChildren, duplicateKeys)` | 이전 자식 배열, 중복 key → `{ keyedChildren, unkeyedChildren }` | 고유 key는 `Map`, keyless·중복 key는 순서 목록으로 나눈다. | key 조회와 순서 대응을 분리해 `matchNextChildren`을 단순하게 만든다. |
| `matchNextChildren(nextChildren, duplicateKeys, keyedChildren, unkeyedChildren)` | 다음 자식 배열, 색인 → `{ matches, usedPrevious }` | 다음 자식마다 key 조회 또는 keyless 순서 대응을 하고 `matched`/`inserted`를 만든다. | "고유 key 실패는 insert, keyless는 순서" 규칙을 한 루프에 모은다. |
| `findRemovedMatches(prevChildren, usedPrevious)` | 이전 자식 배열, 사용된 이전 노드 집합 → `ChildMatch[]` | 짝이 되지 않은 이전 자식을 `removed`로 만든다. | 다음 순서 매칭 결과 뒤에 이전 순서 제거를 붙이는 반환 순서를 지킨다. |

#### 3.6.2. `collectMoveChanges.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `collectMatchedChildren(prevChildren, matches)` | 이전 자식 배열, 매칭 결과 → `{ previousOrder, targetOrder }` | `matched`만 골라 이전 순서와 다음 순서로 나열한다. 두 배열 모두 이전 VNode를 담는다. | 삽입·제거 대상을 이동 판정에서 제외한다. |
| `findMovedChildren(previousOrder, targetOrder)` | 두 순서 배열 → `VNode[]` | 목표 순서의 이전 위치 수열에서 LIS를 복원해, 유지할 노드를 빼고 나머지를 목표 순서로 반환한다. | 이미 맞는 상대 순서를 최대한 남겨 이동 수를 줄인다. 입력 배열은 바꾸지 않는다. |
| `createMoveCommands(movedChildren, nextParent, matches)` | 이동 대상, 다음 부모, 매칭 결과 → `move[]` | 각 move의 `parent`·`before`를 채우고, 이동 대상 배열을 뒤집어 명령을 만든다. | 오른쪽 기준 형제의 위치를 먼저 확정한다. |

#### 3.6.3. `link.ts`

| 함수 | 입력 → 출력 | 역할 | 분리 이유 |
|---|---|---|---|
| `isLinkablePair(prev, next)` | 두 `VNode` → `boolean` | 같은 실제 DOM을 재사용할 수 있는지 판정한다. | `linkNode`의 부작용과 판정을 분리한다. 자세한 규칙은 3.4. |

`linkNode`는 4장 계약 표에 정리했습니다. `diff`, `collectChildChanges`, `collectNodeChanges`는 파일 안에 별도 private 헬퍼를 두지 않았습니다.

---

## 4. 함수별 계약 표

| 함수 | 입력 | 출력 | 책임 | 하지 않는 일 |
|---|---|---|---|---|
| `diff` | `prevRoot`, `nextRoot` | `DiffCommand[]` | 루트 DOM 연결, 자식 비교 시작, `orderChanges` 호출 | 실제 DOM 변경, 매칭 규칙 결정 |
| `collectChildChanges` | 이전·다음 부모 | `DiffCommand[]` | 매칭 결과를 insert/remove로 번역, 하위 변경·이동 취합 | 전역 실행 순서 보장, DOM 변경 |
| `findChildMatches` | 이전·다음 자식 배열 | `ChildMatch[]` | key/순서로 짝·삽입·제거 결정 | 내용 비교, 재귀, 이동 판정 |
| `collectNodeChanges` | 대응된 `prev`, `next` | `DiffCommand[]` | replace/update 판정, 유지 노드 연결, 자식 재귀 | 형제 이동 판정, DOM 변경 |
| `linkNode` | `prev`, `next` | `boolean` (true=연결, false=교체 대상) | 연결 가능한 쌍에 `next.dom = prev.dom`을 수행 | 매칭 결정, DOM 변경 |
| `findAttributeUpdates` | 이전·다음 `attributes` | `AttributeUpdate` | 추가·변경·제거 계산, 나열 순서 무시 | DOM 반영 |
| `findPropertyUpdates` | 이전·다음 `properties` | `setProperties`/`removeProperties` | 값의 추가·변경·제거 계산 | DOM 반영, 기본값 추측 |
| `collectMoveChanges` | 이전 자식 순서, 다음 부모, 매칭 결과 | `move` 명령 배열 | 대응 노드만 LIS로 이동 판정, 역순 명령 생성 | insert/remove 생성, DOM 변경 |

`linkNode`가 `false`를 반환하면 `collectNodeChanges`는 `replace` 하나만 만듭니다. 내부 헬퍼(`readKey`, `findDuplicateKeys`, `isLinkablePair` 등)는 3.6에 정리했습니다.

---

## 5. 설계 결정과 이유

### D1. 매칭과 변경 계산을 분리한다

- `findChildMatches`는 **누가 누구와 짝인가**를 결정하고, `collectNodeChanges`는 **그 짝을 재사용할 수 있는지와 내용이 어떻게 달라졌는가**를 판단합니다.
- 두 책임을 섞으면 재귀할 때마다 "이 노드가 같은 노드인가"를 다시 판단하게 되고, 경로에 따라 다른 대응이 나올 수 있습니다.
- `P1-MATCH-REMOVE-01`에서 **매칭 경로를 하나로 통일**한 이유도 같습니다. 경로가 두 개면 유지 노드의 DOM 연결 시점이 어긋날 수 있습니다.
- 관련 테스트: DIFF-01, DIFF-08

### D2. Diff가 유지 노드의 DOM 참조를 연결한다

- `P1-PATCH-LINK-02`에 따라, Diff는 유지·이동·수정 노드와 루트의 `next.dom`에 `prev.dom`을 대입합니다.
- 삽입·교체 노드는 연결하지 않고 `null`로 둡니다. Patch가 새 DOM을 만들면서 연결합니다.
- 이렇게 하면 **매칭은 한 번만** 수행됩니다. Patch가 다시 매칭하지 않으므로, 두 구현이 서로 다른 대응을 만드는 문제가 사라집니다. Patch는 실제 DOM 변경과 새 노드 생성에 집중할 수 있습니다.
- 관련 테스트: DIFF-01, NODE-COMMAND-02, IT-01~08

### D3. key 우선, keyless 순서 대응, 중복 key 무효화

- `P1-CONF-03`의 규칙을 그대로 따릅니다.
- key는 노드의 정체성입니다. 같은 key + 같은 태그는 유지/수정, 같은 key + 다른 태그는 제자리 교체입니다.
- key가 없으면 정체성을 판단할 근거가 없으므로 **같은 부모 안의 출현 순서**가 유일한 안정적인 규칙입니다. keyless 대응은 keyed 자식을 건너뛰고 keyless끼리 셉니다.
- 중복 key는 "어느 쪽이 같은 노드인가"를 결정할 수 없으므로 key 식별자에서 제외하고 순서 대응으로 완화합니다. Patch를 중단하지 않기 위한 선택이며, 원본 `key` 속성은 삭제하지 않습니다.
- 코드가 "key 변경"을 직접 감지하지는 않습니다. 이전 key가 다음에 없고 새 key가 다음에만 있으면 결과적으로 `removed` + `inserted`가 되고, 이를 "다른 노드"로 해석합니다.
- 관련 테스트: DIFF-04, DIFF-07~09, CONF-03

### D4. 삽입·제거와 이동을 분리한다

- 삽입·제거는 목록의 인덱스를 바꿉니다. 인덱스 변화를 그대로 이동으로 보면 오탐이 발생합니다.
- 그래서 `collectMoveChanges`는 **대응된 노드만** 추려 이전 순서와 목표 순서를 비교합니다.
- 이 분리 덕분에 `A B C → A C` 같은 삭제에서 `C`를 이동시키지 않습니다. (MOVE-03)
- 관련 테스트: MOVE-03, MOVE-05, DIFF-09

### D5. 이동 대상은 LIS로 고르고, 명령은 역순으로 만든다

- `findMovedChildren`는 목표 순서의 이전 위치 수열에서 **최장 증가 부분 수열(LIS)** 을 찾아, 상대 순서가 이미 맞는 노드는 그대로 둡니다. 나머지만 이동 대상이 됩니다.
- `createMoveCommands`는 이동 대상 배열을 뒤집어 명령을 만듭니다. 각 `move`의 `before`는 다음 VDOM의 오른쪽 형제이므로, 오른쪽부터 확정해야 기준 형제가 이미 제자리에 있습니다.
- 두 단계는 서로 다른 문제를 풉니다. LIS는 **무엇을 옮길지**, 역순 생성은 **어떤 순서로 명령을 낼지**를 정합니다. 전체 명령의 실행 순서는 `orderChanges`가 다시 정리합니다.
- LIS에 의한 최소 이동 보장은 같은 부모 아래 일대일 대응된 기존 형제의 순서 변경에 한정합니다. 전체 DOM 작업이나 실행 시간의 최소를 뜻하지 않으며, 테스트 명세는 최소 횟수를 강제하지 않습니다. (P1-MOVE-PERF-01)
- 관련 테스트: DIFF-07, MOVE-02, MOVE-06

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
| `matched` 이전 노드가 `previousOrder`에 없음 | `findMovedChildren`이 예외를 던진다 | `findChildMatches` 결과가 계약을 벗어난 경우다. 정상 경로에서는 발생하지 않는다. |
| move 대상의 다음 노드 위치를 찾지 못함 | `createMoveCommands`가 예외를 던진다 | `matches`와 `nextParent`가 서로 맞지 않는 경우다. 정상 경로에서는 발생하지 않는다. |
| `orderChanges`의 구조적 오류 | 중복 생성·중복 replace·순환 의존성에 예외를 던진다 | 도겸 담당 페이지에서 다룬다. |

### 6.2. 오해하기 쉬운 정상 동작

| 상황 | 코드의 처리 | 이유·주의 |
|---|---|---|
| 고유 key가 이전에 없음 | `inserted` → `insert` | key는 정체성이다. 순서 대응으로 대체하면 무관한 노드를 비교하게 된다. |
| 한쪽 목록에 중복 key | 해당 key를 keyless 순서 대응으로 보낸다 | 어느 노드가 같은지 결정할 수 없다. Patch를 중단하지 않고 순서로 완화한다. |
| 같은 key + 다른 태그 | `matched` → `replace` | 같은 정체성의 제자리 교체. 이동은 별도 `move`가 담당한다. |
| 이전 key가 다음에 없고 새 key가 다음에만 있음 | 이전은 `removed`, 다음은 `inserted` | 코드가 "변경"을 직접 감지하는 것이 아니다. 각 key의 존재 여부만 보고, 결과적으로 key 변경처럼 보인다. |
| 교체 대상의 하위 트리 | 순회하지 않는다 | Patch가 새 하위 트리를 만든다. 이전 하위 트리에 중복 명령을 만들지 않는다. |
| 연속 삽입으로 `before`가 새 노드인 경우 | `before`는 다음 VDOM의 오른쪽 형제, 생성 의존성은 `orderChanges`가 처리 | 결과 배열 기준으로 잡으면 목표 트리와 무관한 이웃을 기준으로 삼거나 생성 의존성을 표현하지 못한다. |
| 이동 대상이 여러 개 | LIS가 유지할 노드를 고르고, 남은 노드의 move를 역순으로 만든다 | 기준 형제가 아직 이동하지 않았으면 이동 결과가 어긋난다. |
| 양쪽 자식이 모두 빔 | `collectChildChanges`가 빈 배열을 반환한다 | 하위 함수를 호출하지 않는다. |
| 변경 없음 | 빈 배열 | 변경 없는 노드에 명령을 만들지 않는다. |
| 속성 순서만 다름 | 변경 없음 | 이름·값만 비교한다. |
| keyless 순서 교환 (`A B → B A`) | `move` 없이 위치별 `update` | key가 없고 태그가 같은 두 형제의 텍스트가 A·B인 경우. 정체성이 없어 순서로 대응한다. (MOVE-05 / DIFF-09) |

### 6.3. 증상 → 먼저 볼 곳

| 증상 | 먼저 볼 곳 |
|---|---|
| 연속 삽입 순서가 뒤집힘 | `collectChildChanges`의 `before`, `orderChanges`의 생성 의존성 |
| 여러 항목 이동 후 순서가 깨짐 | `collectMoveChanges`의 역순 생성 |
| 이동 횟수가 예상보다 많음 | `findMovedChildren`의 LIS 선택과 동률 처리 |
| 변경 없는 자손의 `dom`이 비어 있음 | `collectNodeChanges`의 재귀, `linkNode` |
| keyless 교환에서 `move`를 기대함 | 3.3의 keyless 규칙, DIFF-09 |
| 같은 key인데 `replace`가 나옴 | 두 노드의 태그가 같은지, P1-CONF-03 |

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
| CONF-03 (P1-CONF-03) | 중복 key, key가 바뀐 입력(remove + insert), 같은 key 태그 변경 규칙 |
| IT-01~08 | 실제 `parseHTML → createSnapshot → diff → applyPatch` 연결 |

작성 시점(2026-11-09) 기준 `npm run check`에서 22개 테스트 파일, 193개 테스트가 통과했습니다. 테스트 ID별 상세 입력·기대 결과는 `docs/p1_test_cases.md`와 `docs/p1_test_boards.md`를 따릅니다.

`MOVE-02`의 테스트 명세는 최소 이동 횟수를 강제하지 않습니다. 현재 구현은 LIS로 최소 이동을 만들지만, 이는 테스트 계약이 아니라 구현의 성질입니다. 전체 실행 시간 개선은 별도로 검증되지 않았습니다(P1-MOVE-PERF-01).

---

## 8. 읽는 사람을 위한 확인 질문

1. keyless 목록 `A B → B A`에서 어떤 명령이 만들어질까요? `move`가 아닌 이유는 무엇인가요? → 3.3, DIFF-09
2. `A B C → C B A`에서 이동 명령은 어떤 순서로 만들어지나요? `createMoveCommands`가 역순으로 만들지 않으면 어떤 결과가 되나요? → 3.5, MOVE-02
3. 부모 요소에 속성·프로퍼티 변경이 없어도 자식 비교를 계속하는 이유는 무엇인가요? 재귀를 생략하면 Patch 종료 시 무엇이 실패할까요? → 3.4, NODE-COMMAND-02

<details>
<summary>짧은 해설 보기</summary>

1. keyless는 위치로 대응하므로 각 위치의 텍스트만 `update`되고 `move`는 만들어지지 않습니다.
2. LIS가 `A`를 유지하고 이동 대상은 `[C, B]`가 됩니다. `createMoveCommands`는 이를 뒤집어 `B`를 `A` 앞으로, `C`를 `B` 앞으로 옮깁니다. 정방향이면 `C`를 `B` 앞으로 옮긴 뒤 `B`를 `A` 앞으로 옮겨 `B A C`가 되어 목표 `C B A`와 달라집니다.
3. 부모의 `update`가 없어도 자손의 `dom`을 연결해야 `applyPatch`의 `assertAllLinked`가 통과합니다. 재귀를 생략하면 자손이 미연결(`null`)로 남아 Patch 종료 시 실패합니다.

</details>
