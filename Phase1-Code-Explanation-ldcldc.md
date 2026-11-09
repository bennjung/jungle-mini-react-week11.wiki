# Phase 1 코드 설명 — 엘디 (ldcldc)

> 범위: Patch(실제 DOM 반영), orderChanges(명령 정렬)  
> UI 셸·테스트 환경은 이 페이지에서 다루지 않습니다.

## 1. 내가 구현한 범위

- `src/vdom/patch.ts` — `applyPatch`, `renderNode`, `renderChildren`, `assertAllLinked`와 update·insert·replace·remove·move 내부 연산
- `src/vdom/diff/orderChanges.ts` — `DiffCommand[]`의 실행 순서를 정하는 안정 위상 정렬
- 협업 지점
  - 유지 노드의 DOM 연결은 Diff가 담당하고, Patch는 그 연결을 전제로 변경을 반영합니다.
  - `orderChanges`의 move 정렬 규칙은 찬이 move 명령 정렬 문제를 보완한 부분과 함께 발전했습니다.
  - 초기화·Snapshot은 벤, Diff 알고리즘은 찬 담당입니다.

## 2. 핵심 흐름 (자연어)

### Diff에서 Patch로 넘어오는 경계

사용자가 Patch를 실행하면 편집기의 HTML은 새 Virtual DOM이 되고, 이전 VDOM과 비교해 `DiffCommand[]`가 만들어집니다.
이때 현재 설계에서는 Diff가 유지·이동·수정되는 노드의 실제 DOM 참조를 다음 VDOM에 먼저 연결합니다.

Patch는 그 연결을 신뢰하고, **변경 명령을 실제 DOM에 적용하는 일**과 **insert/replace 노드의 새 DOM을 만드는 일**에 집중합니다.

### `applyPatch()`의 흐름

1. `prevRoot.dom`이 실제 영역 컨테이너인지 확인합니다.
2. `changes`를 순서대로 실행합니다.
   - `update` — 기존 DOM의 텍스트·속성·properties를 바꿉니다.
   - `move` — 기존 DOM 객체를 지정한 위치로 옮깁니다.
   - `remove` — 기존 DOM을 부모에서 제거합니다.
   - `insert` / `replace` — `renderNode()`가 새 DOM을 만들고, 해당 VNode와 하위 트리의 `dom`을 연결합니다.
3. 모든 명령이 끝나면 `assertAllLinked()`로 `VRoot`와 다음 VDOM의 모든 `VNode`가 실제 영역 안의 DOM을 가리키는지 검증합니다.

```text
applyPatch(prevRoot, nextRoot, changes)
├─ prevRoot.dom 확인
├─ changes 순회
│  └─ applyChange(change)
│     ├─ update  → updateNode()
│     ├─ move    → moveNode()
│     ├─ remove  → removeNode()
│     ├─ insert  → insertNode()  → renderNode()
│     └─ replace → replaceNode() → renderNode()
└─ assertAllLinked(nextRoot, actualRoot)
```

Patch는 중간에 실패해도 스스로 롤백하지 않습니다. 실패 복구는 호출자인 `handlePatch()`가 현재 History 데이터로 실제 영역을 다시 렌더링하는 방식입니다.

### `orderChanges()`의 흐름

Diff가 만든 명령은 실행 순서가 보장되어야 합니다. `orderChanges()`는 다음 세 단계로 순서를 정합니다.

1. **메타데이터 인덱싱** (의존성 필요 명령 인덱싱)
   - `createdBy`: insert/replace가 만드는 next VNode → 그 명령의 인덱스
   - `replacementByTarget`: replace 대상인 prev VNode → replace 명령의 인덱스
2. **의존성 edge 추가**
   - insert/move의 `parent`나 `before`가 새로 만들어지는 VNode라면, 그 노드를 만드는 insert/replace가 먼저 실행됩니다.
   - 같은 prev VNode를 대상으로 하는 move와 replace가 있으면 move가 먼저 실행됩니다. replace를 먼저 하면 `prev.dom`이 분리된 이전 DOM이 되어 move가 잘못된 DOM을 옮기기 때문입니다.
3. **안정 위상 정렬**
   - 들어오는 의존성이 없는 명령부터 원래 인덱스가 작은 순서로 꺼냅니다.
   - 새로 준비된 명령은 원래 순서를 유지하도록 `ready` 배열에 삽입합니다.
   - 모든 명령을 꺼내지 못하면 순환 의존성으로 오류를 냅니다.
   
1 -> indexCommandMetadata
1,2 -> buildDependencyGraph
3 -> stableTopologicalSort

```text
orderChanges(changes) → DiffCommand[]
├─ changes.length < 2 → 복사 후 반환
├─ buildDependencyGraph(changes)
│  ├─ indexCommandMetadata()
│  │  ├─ createdBy: insert/replace node → command index
│  │  └─ replacementByTarget: replace target → command index
│  └─ changes 순회
│     ├─ insert/move의 parent·before → 생성 명령 선행
│     └─ move의 target → 같은 target의 replace 선행
├─ stableTopologicalSort(changes, graph)
│  ├─ indegree 0인 명령을 ready에 추가
│  ├─ 원래 index가 작은 명령부터 꺼내기
│  ├─ 후속 명령의 indegree 감소
│  └─ 남은 명령이 있으면 순환 오류
└─ 정렬된 DiffCommand[] 반환
```


## 3. 함수별 설명

| 함수 | 역할 | 왜 이렇게 나눴는가 |
|---|---|---|
| `applyPatch` | 정렬된 변경 명령을 실제 DOM에 적용하고 전체 연결을 검증 | Patch의 진입점. Diff가 만든 명령을 해석하고 반영하는 책임만 담당 |
| `renderNode` | VNode를 실제 DOM으로 만들고 하위 `dom` 참조 연결 | insert/replace의 새 DOM 생성과 참조 연결을 한 곳에 모음 |
| `renderChildren` | 실제 영역을 비우고 VDOM 자식을 전체 렌더링 | 초기화·이력 복원처럼 전체 렌더링이 필요한 경로에서 재사용 |
| `assertAllLinked` | `VRoot`와 모든 `VNode`의 실제 DOM 연결 확인 | Patch 종료 후 다음 VDOM에 미연결 노드가 남지 않게 함 |
| `applyChange` | `DiffCommand.type`에 따라 DOM 연산으로 분기 | 명령 종류별 실행을 한 곳에서 추적 |
| `updateNode` / `updateText` / `updateAttributes` / `updateProperties` | 기존 DOM의 값만 변경 | 요소 유지와 값 갱신을 분리 |
| `insertNode` / `replaceNode` / `removeNode` / `moveNode` | 위치·교체·제거·이동 연산 | 구조 변경 연산을 각각의 DOM API 단위로 분리 |

| `orderChanges` | 명령 배열의 실행 순서를 정함 | Diff와 Patch 사이의 순서 계약을 한 곳에 모음 |
| `buildDependencyGraph` | 메타데이터를 바탕으로 의존성 그래프 생성 | “어떤 순서가 필요한가”를 `orderChanges` 본문에서 분리 |
| `indexCommandMetadata` | 생성 노드와 replace 대상을 한 번의 순회로 인덱싱 | parent/before 의존성과 move/replace 관계를 찾기 위한 재료 |
| `stableTopologicalSort` | 원래 순서를 최대한 유지하는 위상 정렬 | 실행 가능한 순서를 만들면서 독립 명령의 상대 순서를 보존 |

## 4. 설계 결정과 이유

- **`P1-PATCH-LINK-02` — Diff가 유지 노드의 DOM 참조를 연결**
  - Diff가 매칭 결과를 바탕으로 유지·이동·수정 노드의 실제 DOM 참조를 다음 VDOM에 연결합니다.
  - Patch는 그 연결을 전제로 변경 적용과 insert/replace 새 노드 생성에 집중합니다.
  - Patch의 `applyPatch()`는 매칭이나 DOM 연결을 다시 수행하지 않습니다.
  - 관련 문서: [p1_decisions.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_decisions.md)

- **move → replace**
  - 현재 `move.target`은 이전 VNode입니다.
  - replace를 먼저 실행하면 `prevA.dom`은 분리된 이전 DOM을 가리키고, move는 새 DOM이 아니라 이전 DOM을 옮기게 됩니다.
  - 그래서 같은 대상에서는 move로 위치를 먼저 옮긴 뒤, 그 위치에서 replace가 일어나도록 정렬합니다.

<!-- 
- **`P1-VDOM-ROOT-01` — VRoot를 실제 영역 컨테이너로 분리**
  - 실제 영역 컨테이너 자체는 Diff 대상이 아닙니다.
  - `VRoot.dom`은 실제 컨테이너를 가리키고, root-level insert/move의 `parent`도 `VRoot`입니다. -->

- **`P1-KEY-01` — key는 실제 DOM에도 렌더링**
  - `key`를 속성에서 제거하지 않기 때문에 Patch는 다른 HTML 속성과 동일하게 처리합니다.
  - 노드 식별은 Diff의 책임이고, Patch는 전달받은 명령을 그대로 반영합니다.

- **`P1-ROLLBACK-01` — applyPatch는 롤백하지 않음**
  - Patch 중간에 예외가 나면 실제 DOM이 일부만 변경된 상태로 남을 수 있습니다.
  - 복구는 `handlePatch()`가 History의 현재 상태로 실제 영역을 다시 렌더링하는 방식으로 처리합니다.

- **orderChanges의 구조적 중복 오류**
  - 명령의 의미적 유효성(예: `parent`가 remove 대상인지)은 Diff의 책임입니다.
  - 다만 같은 next VNode를 만드는 insert/replace가 중복되거나, 같은 prev VNode를 여러 번 replace하는 입력은 실행 가능한 순서를 만들 수 없으므로 `orderChanges()`가 구조적 오류로 처리합니다.

## 5. 어려웠던 점 / 배운 점

- **“연결”과 “변경”은 다르다**
  - Diff는 “어떤 다음 노드가 어떤 이전 DOM을 재사용하는가”를 연결합니다.
  - Patch는 “무엇을 바꿀 것인가”를 실제 DOM 연산으로 실행합니다.
  - 두 책임을 섞으면 매칭을 두 번 하거나, Patch가 존재하지 않는 DOM을 만드는 문제가 생깁니다.

- **replace와 move의 순서**
  - replace는 새 DOM을 만들고, 이전 VNode의 `dom` 참조는 그대로 남습니다.
  - 같은 대상의 move를 replace 뒤에 실행하면 분리된 이전 DOM을 이동시키는 문제가 있습니다.
  - 명령 배열의 순서가 실제 DOM 결과를 바꾸는 대표적인 사례였습니다.

- **insert를 생성 노드로 보는 이유**
  - 처음에는 “insert된 노드를 다시 move/update할 일은 없다”고 생각했습니다.
  - 하지만 insert된 노드는 다른 명령의 `parent`/`before`로 참조될 수 있습니다.
  - 그래서 insert도 `createdBy`에 포함해야 ORDER-01 같은 삽입 순서를 보장할 수 있었습니다.

- **orderChanges는 sorter이지 validator가 아니다**
  - parent가 remove 대상인지 같은 의미적 유효성은 검증하지 않습니다.
  - 대신 같은 노드 생성 중복처럼 그래프를 만들 수 없는 구조적 모순은 fail-fast로 처리했습니다.

## 6. 읽는 사람을 위한 확인 질문

1. Diff가 유지 노드의 DOM 참조를 연결하는데도 Patch가 매칭과 연결을 다시 수행하면 어떤 문제가 생길까요?
2. 같은 `target`에 `replace`와 `move`가 있을 때, replace를 먼저 실행하면 실제 DOM에서 어떤 일이 벌어질까요?
3. `insert`된 노드가 `createdBy`에 포함되어야 하는 이유를 “move/update”가 아니라 “다른 명령의 참조” 관점에서 설명해보세요.
4. 같은 노드에 `update`와 `move`가 함께 있을 때 두 명령의 순서가 최종 결과에 영향을 주지 않는 이유는 무엇일까요?

## 참고 문서

- [p1_decisions.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_decisions.md)
- [p1_interfaces.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_interfaces.md)
- [p1_function_flow.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_function_flow.md)
- [p1_test_cases.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_test_cases.md)
