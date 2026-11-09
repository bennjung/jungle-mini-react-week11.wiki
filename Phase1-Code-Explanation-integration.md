# Phase 1 코드 설명 — 통합 임시 브랜치 (앱 부수 로직)

> **기준 브랜치:** `temp/integrate-jung-patch-chan95821-diff`
> Diff·Snapshot·Patch 갈래를 합친 뒤, 그 위에 History·복원·Handler·앱 조립을 얹은 브랜치입니다. 이후 `dev`에 통합되었습니다(마지막 커밋 `c15b86b`).
>
> **이 페이지의 범위:** `src/app/`, `src/main.ts`, `src/sample.ts`
> 즉, **Diff·Create VDOM·Patch 코어를 제외한 나머지 앱 로직**입니다.
>
> **코어 설명:** [Diff — 찬](Phase1-Code-Explanation-chan) · [Snapshot — 승수](Phase1-Code-Explanation-bennjung) · [Patch — 도겸](Phase1-Code-Explanation-ldcldc)

**한 문장 요약:** 코어가 "무엇이 달라졌는가"와 "어떻게 실제 DOM을 바꾸는가"를 담당한다면, 이 페이지의 코드는 **언제 코어를 호출하고, 결과를 어디에 저장하고, 실패하면 어디까지 되돌릴 것인가**를 담당합니다.

이 페이지에서 **live VDOM**은 현재 화면의 실제 DOM과 연결된 VDOM, **저장본**은 실제 DOM 참조가 없는 과거 스냅샷을 뜻합니다.

## 0. 한눈에 보는 구조

```mermaid
flowchart TD
    A["페이지 로드<br/>main.ts"] --> B["init()<br/>요소 조회 · 의존성 조립"]
    B --> C["initializeDOM()<br/>빈 루트 → 샘플 HTML"]

    subgraph CORE["코어 — 이 페이지 범위 밖"]
        C1["parseHTML → createSnapshot"]
        C2["diff(빈 루트, 샘플)"]
        C3["applyPatch()"]
        C1 --> C2 --> C3
    end

    C --> C1
    C3 --> C4["편집기 원문 설정<br/>history.set() 첫 이력"]
    C4 --> D["버튼 이벤트 연결"]

    D --> E["Patch 클릭"]
    D --> F["뒤로 · 앞으로 클릭"]

    E --> G["handlePatch()<br/>읽기 → 비교 → 반영 → 저장"]
    F --> H["handleHistoryMove()<br/>저장 entry 복원"]

    G --> I["History<br/>entries · index · currentLive"]
    H --> I
```

이 페이지는 코어를 **호출하는 순서와 경계**를 설명합니다. 코어 내부 알고리즘은 위 링크의 페이지에서 다룹니다.

읽는 순서 추천:

- 처음 읽는 분: **0 → 2 → 3 → 5**
- 코드를 열어두고 읽는 분: **4(함수 표) → 6(실패 모드) → 7(테스트)**

---

## 1. 담당 범위와 경계

### 설명하는 파일

| 파일 | 역할 | 핵심 질문 |
|---|---|---|
| `src/app/editor.ts` | 편집기 HTML 읽기·쓰기 | 편집기 접근을 왜 함수로 감쌌나? |
| `src/app/history.ts` | 과거·현재 상태 저장소 | 무엇을 저장하고, 무엇을 저장하지 않나? |
| `src/app/restore.ts` | 저장 상태를 화면·편집기로 복원 | 왜 Diff가 아니라 전체 렌더인가? |
| `src/app/handlers.ts` | Patch·이력 이동 오케스트레이션 | 성공·실패를 어디까지 책임지나? |
| `src/app/initialize.ts` | 최초 1회 렌더링 | 초기 렌더를 왜 Diff/Patch 경로로 보내나? |
| `src/app/init.ts` | 요소 조회·이벤트 연결·앱 조립 | 실제 구현과 테스트 대역을 어떻게 갈아끼우나? |
| `src/main.ts` | 실제 의존성 조립(composition root) | 어떤 파일이 구체 구현을 아는가? |
| `src/sample.ts` | 초기 샘플 HTML | 샘플에 폼 요소가 많은 이유는? |

### 이 페이지가 설명하지 않는 것

| 모듈 | 이 페이지에서의 취급 |
|---|---|
| `src/vdom/diff/` | "이전 VDOM과 다음 VDOM의 차이를 명령 배열로 만든다"는 계약만 사용합니다. |
| `src/vdom/create.ts` | `parseHTML`, `createSnapshot`의 내부는 다루지 않습니다. `cloneSnapshotData`도 "dom이 모두 null인 데이터 복사본"이라는 계약만 사용합니다. |
| `src/vdom/patch.ts` | `applyPatch`의 내부 명령 적용은 다루지 않습니다. 복원이 재사용하는 `renderChildren`, `assertAllLinked`도 경계로만 언급합니다. |
| `src/vdom/link.ts` | Diff가 유지 노드에 DOM 참조를 연결하는 부분은 [찬 페이지](Phase1-Code-Explanation-chan)에서 설명합니다. |

이 페이지의 코드가 코어에 기대는 계약은 네 가지입니다.

1. `applyPatch(prev, next, changes)`는 성공하면 **모든 VNode가 실제 DOM에 연결된 `next`**를 반환한다.
2. `renderChildren(root, container)`는 컨테이너의 기존 자식을 모두 지우고 `root`를 새로 렌더링한다.
3. `assertAllLinked(root, actualRoot)`는 루트와 모든 하위 VNode의 `dom`이 실제 영역 안을 가리키는지 검증한다.
4. `cloneSnapshotData(vdom)`은 입력을 바꾸지 않고, `dom`이 모두 `null`인 데이터 복사본을 만든다.

> 이 계약을 이해하면 앱 계층 코드는 "코어를 언제 부르고, 결과를 어떻게 보관하는가"만 읽으면 됩니다.

---

## 2. 핵심 흐름 (자연어)

### 2.1. 페이지가 열릴 때 — init과 최초 렌더

`main.ts`가 실제 함수들을 모아 `init()`에 넘깁니다. `init()`은 다음 순서로 앱을 조립합니다.

1. 의존성 객체가 있는지 확인합니다. 없으면 바로 오류를 냅니다.
2. `getElements()`로 편집기·실제 영역·세 버튼을 찾습니다. 하나라도 없으면 오류를 냅니다.
3. `createHistory()`로 빈 History를 만듭니다.
4. `getSampleHTML()`로 초기 HTML을 받습니다.
5. `createInitializer()`로 초기화 함수를 만들고, 샘플 HTML로 한 번 실행합니다.
6. `bindEvents()`로 버튼 클릭과 핸들러를 연결합니다.
7. `history.get()`으로 최초 live VDOM을 꺼내 반환합니다.

`initializeDOM()` 안에서는 **빈 논리 루트**에서 시작합니다. `createEmptyVDOM(actualRoot)`는 `childNodes`가 비어 있고 `dom`이 실제 영역 컨테이너를 가리키는 `VRoot`를 만듭니다. 그다음 샘플 HTML을 파싱·스냅샷하고, `diff(빈 루트, 샘플)`로 삽입 명령을 만든 뒤 `applyPatch()`로 실제 영역에 렌더링합니다.

핵심은 **초기 렌더도 일반 Patch와 같은 Diff/Patch 경로를 탄다**는 점입니다. "최초에는 직접 `innerHTML`로 그리고, 이후에는 Diff로 바꾼다" 같은 두 번째 경로를 만들지 않습니다. 덕분에 최초 렌더에서도 VNode와 실제 DOM의 연결이 만들어지고, 다음 Patch가 그 연결을 그대로 재사용할 수 있습니다.

초기화가 끝나면 편집기에 샘플 원문을 넣고, 완성된 VDOM과 원문을 `history.set()`으로 첫 이력에 저장합니다.

### 2.2. Patch 버튼 — 읽기 → 비교 → 반영 → 저장

`handlePatch()`는 네 단계입니다.

1. **읽기** — `history.get()`으로 현재 live VDOM을, `readEditorHTML()`로 편집기 원문을 읽습니다.
2. **다음 상태 만들기** — 편집기 원문을 `parseHTML` → `createSnapshot`으로 새 VDOM으로 만듭니다. 이 VDOM의 `dom`은 아직 모두 `null`입니다.
3. **비교** — `diff(prev, next)`로 변경 명령을 만듭니다. 변경이 없으면 **여기서 끝냅니다.** Patch도, 이력 저장도 하지 않습니다.
4. **반영·저장** — `applyPatch(prev, next, changes)`로 실제 DOM을 바꾸고, 성공한 `completed` VDOM과 편집기 원문 `html`을 `history.set()`에 넘깁니다.

여기서 중요한 구분이 있습니다.

- `prev`는 **현재 화면과 연결된 live VDOM**입니다. 유지되는 노드는 실제 DOM 참조를 가지고 있습니다.
- `next`는 **편집기에서 새로 만든 스냅샷**입니다. 아직 실제 DOM과 연결되지 않았습니다.
- `diff`는 유지할 노드의 참조를 `next`에 연결하고, `applyPatch`는 새로 만들거나 교체할 노드의 실제 DOM을 생성해 연결합니다.
- `history.set()`에 넘기는 것은 **일이 끝난 `completed`**입니다. `next`가 아니라 `applyPatch`가 반환한, 모든 참조가 완성된 트리입니다.

"변경이 없으면 저장하지 않는다"도 의도된 동작입니다. 예를 들어 속성의 나열 순서만 바꾸면 화면 상태는 같으므로 Diff는 빈 배열을 돌려줍니다. 이때 편집기 글자는 달라졌지만 History에는 저장하지 않습니다. 나중에 뒤로 가기로 다른 이력에 이동하면 **마지막으로 저장된 원문**이 복원되므로, 저장하지 않은 편집은 사라집니다. History는 "편집기 버퍼"가 아니라 **Patch에 성공한 상태의 기록**입니다.

### 2.3. 뒤로·앞으로 — 저장된 상태로 이동

`handleHistoryMove(direction)`는 새 상태를 만드는 함수가 아닙니다. 저장된 상태를 꺼내 화면과 편집기를 **같은 시점으로** 되돌리는 함수입니다.

1. `history.peek(direction)`으로 이동할 entry를 미리 봅니다. `null`이면 범위 밖이므로 아무것도 하지 않습니다.
2. `restoreSnapshot(entry, actualRoot, { editor })`로 저장 entry를 복원합니다.
3. `history.move(direction, live)`로 현재 위치를 옮기고, 복원된 새 live VDOM을 History에 알려 줍니다.

`restoreSnapshot()`은 entry를 직접 쓰지 않고 복사본을 만든 뒤, 실제 영역을 **전체 렌더**합니다. 왜 Diff를 쓰지 않을까요?

- 저장된 entry의 VDOM은 **모든 `dom`이 `null`**입니다. 현재 화면의 어느 노드와 대응하는지에 대한 정보가 없습니다.
- 과거로 점프하는 것은 "현재 화면에서 조금 바꾸는 일"이 아니라 "저장된 트리로 갈아끼우는 일"입니다.
- 그래서 `renderChildren()`으로 자식을 모두 지우고 저장 트리를 새로 그린 뒤, `assertAllLinked()`로 모든 VNode가 실제 DOM을 가리키는지 확인합니다.

전체 렌더는 Diff보다 DOM을 많이 건드리지만, **저장 데이터의 불변성**과 **복원 후 참조 일관성**을 단순하게 보장합니다. 이후 Patch는 복원으로 새로 연결된 live VDOM을 기준으로 다시 Diff를 시작할 수 있습니다.

### 2.4. Patch 실패 — 화면만 현재 이력으로 되돌린다

`applyPatch()`는 명령을 순서대로 적용하다가 중간에 실패할 수 있습니다. 이때 실제 DOM은 **일부만 바뀐 상태**일 수 있습니다. 화면과 History가 어긋난 채로 남으면 다음 Patch의 기준이 망가지므로, `handlePatch()`는 실패를 그냥 두지 않습니다.

1. `history.peek(0)`으로 현재 위치의 저장 entry를 가져옵니다.
2. entry가 없으면 History 불변식 위반이므로 원래 Patch 오류를 그대로 던집니다.
3. `restoreSnapshot(entry, actualRoot, { editor, restoreEditor: false })`로 실제 영역만 현재 이력 상태로 되돌립니다.
4. `history.move(0, live)`로 **새 이력을 추가하지 않고** 현재 위치의 live VDOM만 복원된 트리로 교체합니다.
5. 원래 Patch 오류를 다시 던져 호출자에게 알립니다.

복원 자체도 실패하면 원래 오류와 복원 오류를 모두 보존하기 위해 `AggregateError`를 던집니다. 하나의 오류만 남기면 "Patch가 왜 실패했는지" 또는 "복구가 왜 실패했는지" 중 하나를 잃기 때문입니다.

`restoreEditor: false`가 중요합니다. 이 옵션이 없으면 복원 과정에서 편집기까지 현재 이력의 원문으로 되돌아가, 사용자가 방금 입력한 **실패한 편집 내용이 사라집니다.** 편집기를 그대로 두면 사용자가 내용을 고쳐 같은 버튼으로 다시 시도할 수 있습니다. 화면은 마지막 성공 상태로 돌아가고, 편집기에는 도전 중인 입력이 남는 셈입니다.

반대로 `history.set()` 실패는 이 복구 경로에 포함되지 않습니다. `applyPatch()`는 성공했지만 저장에 실패한 경우, 화면은 이미 새 상태이고 History는 이전 상태입니다. 이 경계는 설계 문서에서도 미확정으로 남아 있습니다.

---

## 3. 상태 소유권 — History

History는 이 앱에서 **화면 상태와 이력 상태를 함께 관리하는 저장소**입니다. 세 가지를 함께 소유합니다. 여기서 **entry(이력 항목)**는 한 시점의 `{ vdom, html }` 쌍입니다.

```mermaid
flowchart LR
    subgraph H["History"]
        E["entries<br/>저장된 과거·미래 스냅샷"]
        I["index<br/>현재 위치"]
        L["currentLive<br/>현재 화면과 연결된 VDOM"]
    end

    P["Patch 성공"] -->|"set(vdom, html)"| E
    P --> L
    B["뒤로 · 앞으로"] -->|"peek(direction)"| E
    B -->|"restoreSnapshot()"| R["복원된 live VDOM"]
    R -->|"move(direction, live)"| I
    R --> L
```

### 3.1. 두 종류의 VDOM

| | `currentLive` | `entries[i].vdom` |
|---|---|---|
| 실제 DOM 참조 | 있음 | 모두 `null` |
| 누가 쓰나 | 다음 Diff의 기준, Patch의 대상 | 복원할 때 복사해서 사용 |
| 변경 가능성 | Patch가 참조를 연결·사용 | 저장 후 변하면 안 됨 |
| 함께 저장되는 것 | 없음 | `html` — 그 시점의 편집기 원문 |

이 구분이 History 설계의 핵심입니다. live VDOM을 그대로 저장하면, 이후 Patch가 그 객체의 `dom`을 바꾸거나 노드를 수정할 때 **과거 기록도 같이 변합니다.** 그래서 저장할 때는 `cloneSnapshotData()`로 복사본을 만들고, 복사본의 모든 `dom`을 `null`로 둡니다.

반대로 저장본을 다음 Diff의 기준으로 쓰면 안 됩니다. `dom`이 없어서 "어느 실제 노드를 재사용할지"를 알 수 없기 때문입니다. 그래서 History는 **live는 현재 화면용, entries는 과거 기록용**으로 역할을 나눕니다.

### 3.2. 왜 `html`도 저장할까?

VDOM만으로는 편집기의 원문을 정확히 복원할 수 없습니다. 스냅샷은 화면을 구성하는 데 필요한 요소·텍스트·속성·프로퍼티만 남기고, 주석은 버리고, 태그 이름은 대문자로 정규화합니다. 편집기의 들여쓰기·줄바꿈·주석까지 그대로 되돌리려면 **원문 문자열**이 필요합니다.

그래서 entry는 `{ vdom, html }` 두 가지를 함께 가집니다.

- `vdom` — 실제 영역을 복원하는 데 사용
- `html` — 편집기 내용을 복원하는 데 사용

둘은 항상 같은 시점의 상태를 가리켜야 합니다. `history.set(vdom, html)`이 두 값을 한 번에 저장하는 이유입니다.

### 3.3. `set`의 순서와 불변식

`set()`은 다음 순서를 지킵니다.

1. `cloneSnapshotData(vdom)`으로 복사본을 **먼저** 만듭니다. 복사가 실패하면 기존 entries·index·currentLive를 전혀 바꾸지 않습니다.
2. 현재 위치 뒤의 미래 이력을 제거합니다. 과거로 돌아간 뒤 새 상태를 저장하면, 원래 있던 "미래"는 더 이상 유효하지 않기 때문입니다.
3. 새 entry를 추가합니다.
4. entry 수가 50을 넘으면 가장 오래된 entry를 제거하고 index를 보정합니다.
5. index를 마지막 entry로 옮깁니다.
6. `currentLive`를 전달받은 live VDOM으로 교체합니다.

상한은 **페이지 세션 메모리 기준 50개**입니다. 무한정 쌓으면 긴 편집 세션에서 메모리가 계속 늘어나기 때문입니다. 다만 50개 상한은 "항목 수"만 제한하며, VDOM 하나가 큰 경우의 메모리까지 해결하지는 않습니다.

### 3.4. `get`·`peek`·`move`의 역할

| 메서드 | 하는 일 | 하지 않는 일 |
|---|---|---|
| `get()` | 현재 `currentLive`를 반환 | 첫 `set()` 전에는 오류 |
| `peek(direction)` | `index + direction`의 entry를 반환. 범위 밖이면 `null` | 위치·저장 데이터를 바꾸지 않음 |
| `move(direction, liveVDOM)` | index를 이동하고 `currentLive`를 교체 | 새 entry를 추가하지 않음 |

`peek()`이 반환하는 entry는 **읽기 전용 view**로 취급합니다. 실제 복원은 항상 `restoreSnapshot()`에서 복사본을 만든 뒤 진행합니다. `move(0, liveVDOM)`은 Patch 실패 복구에서 "위치는 그대로 두고 현재 화면의 live만 교체"할 때 사용합니다.

---

## 4. 함수별 설명

| 함수 | 역할 | 왜 이렇게 나눴는가 |
|---|---|---|
| `readEditorHTML` | 편집기의 현재 원문을 그대로 반환 | 편집기 접근을 한 곳에 모아 Handler가 DOM 세부를 모르게 한다 |
| `writeEditorHTML` | 편집기 값을 원문으로 교체 | 읽기와 쓰기를 대칭으로 만들어 복원 경로를 읽기 쉽게 한다 |
| `createHistory` | entries·index·currentLive를 캡슐화한 History 생성 | 상태를 한 객체가 소유해야 Patch·이동·복구가 같은 기준을 본다 |
| `History.get` | 현재 live VDOM 반환 | 다음 Diff의 기준을 제공한다 |
| `History.set` | 복사본과 HTML을 저장하고 live 교체 | 저장 데이터와 현재 화면을 분리한다 |
| `History.peek` | 이동 대상 entry를 미리 조회 | 실제 이동 없이 "갈 수 있는가"를 먼저 판단한다 |
| `History.move` | index와 live만 갱신 | 이동은 새 상태 생성이 아니므로 저장을 추가하지 않는다 |
| `restoreSnapshot` | entry를 복사·렌더·검증하고 편집기까지 복원 | 과거 상태로의 점프를 한 경로로 모은다 |
| `createHandlers` | 버튼 이벤트에 연결할 Handler 묶음 생성 | DOM 이벤트와 앱 로직을 분리한다 |
| `handlePatch` | 읽기→비교→반영→저장 오케스트레이션 | 성공한 상태만 저장하는 경계를 한 곳에서 지킨다 |
| `handleHistoryMove` | 저장 entry 복원과 위치 이동 | 이동 경로에서 새 이력이 생기지 않게 한다 |
| `recoverFromPatchFailure` | 실패 시 현재 이력으로 화면 복구 후 오류 재전파 | 부분 변경된 화면을 남기지 않는다 |
| `createInitializer` | 초기화 의존성을 묶어 `initializeDOM` 생성 | 초기화도 테스트 가능한 함수로 만든다 |
| `initializeDOM` | 빈 루트→샘플 렌더→편집기·첫 이력 | 최초 렌더를 일반 Patch 경로에 태운다 |
| `getElements` | 필수 DOM 요소 조회 | 누락을 시작 시점에 크게 실패시킨다 |
| `bindEvents` | 버튼 클릭과 Handler 연결 | 이벤트 배선만 담당하고 로직을 갖지 않는다 |
| `init` | 요소·History·초기화·Handler 조립 | 실제 구현과 테스트 대역을 갈아끼우는 진입점 |
| `getSampleHTML` | 샘플 HTML 반환 | 폼 상태를 포함한 초기 데이터를 한 곳에서 제공한다 |

---

## 5. 설계 결정과 이유

### D1. History가 현재 화면과 저장 기록을 함께 소유한다

- 관련 결정: `P1-HISTORY-STATE-01` ([docs/p1_decisions.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_decisions.md))
- `entries`, `index`, `currentLive`를 한 객체가 관리합니다.
- Patch 성공, 뒤로·앞으로, 실패 복구가 모두 같은 History를 기준으로 움직입니다. 소유자가 둘로 나뉘면 "화면은 A인데 History는 B" 같은 어긋남이 생기고, 그 상태를 고치는 코드가 여기저기 흩어집니다.
- 대신 History가 커집니다. 저장·조회·이동·상한을 한 인터페이스가 갖게 되므로, 처음 읽을 때는 메서드별 역할을 구분해서 봐야 합니다.

### D2. 저장은 복사본, 복원도 복사본

- `set()`은 `cloneSnapshotData()`로 복사한 뒤 저장하고, `restoreSnapshot()`도 entry를 직접 쓰지 않고 다시 복사합니다.
- 저장할 때 복사하지 않으면 이후 Patch가 과거 기록을 오염시킵니다. 복원할 때 복사하지 않으면 렌더링이 entry의 `dom`을 채워, "저장본은 항상 dom null"이라는 불변식이 깨집니다.
- 복사 비용은 들지만, History의 기록이 **불변**이라는 보장이 Patch·복원·테스트를 훨씬 단순하게 만듭니다.

### D3. 복원은 Diff가 아니라 전체 렌더 + 전체 연결 검증

- 관련 결정: `P1-RESTORE-01`
- 저장 entry의 `dom`은 모두 `null`이므로 현재 화면과의 대응을 알 수 없습니다. 그래서 `renderChildren()`으로 실제 영역을 비우고 저장 트리를 새로 그립니다.
- 렌더링 후 `assertAllLinked()`로 루트와 모든 하위 VNode가 실제 DOM을 가리키는지 확인합니다. 이 검증이 없으면 복원 직후의 Patch가 `dom` 누락으로 실패할 수 있습니다.
- Diff를 재사용하지 않는 것은 "과거로 점프"와 "현재에서 조금 수정"이 다른 작업이기 때문입니다. 같은 함수로 억지로 처리하면 저장 entry에 DOM 참조를 만들어 넣어야 해서 불변식이 깨집니다.

### D4. 편집기 복원을 옵션으로 분리한다

- `restoreSnapshot(entry, actualRoot, { editor, restoreEditor })`에서 `restoreEditor`의 기본값은 `true`입니다.
- 일반 뒤로·앞으로는 화면과 편집기를 함께 복원해야 하므로 기본값을 씁니다.
- Patch 실패 복구는 화면만 되돌리고 편집기는 유지해야 하므로 `restoreEditor: false`를 씁니다.
- 편집기 필수 검사는 **렌더링 전에** 합니다. 편집기가 없는데 화면부터 바꾸면, 오류가 났을 때 화면만 새 상태가 되어 복구 기준이 애매해집니다.

### D5. Handler는 오케스트레이션만 하고, 실패 경계를 명시한다

- `handlePatch()`는 직접 DOM을 만들지 않습니다. 읽기·비교·반영·저장을 순서대로 호출할 뿐입니다.
- `diff()` 실패는 화면과 History를 아직 바꾸지 않았으므로 복구 대상이 아닙니다.
- `applyPatch()` 실패는 부분 변경 가능성이 있으므로 현재 이력으로 화면을 복구합니다.
- `history.set()` 실패는 Patch 성공 이후의 문제이므로 복구 경로에 넣지 않고 호출자에게 전파합니다. 이 경계는 설계 문서에서도 미확정으로 남아 있습니다.
- 경계를 나누는 기준은 **"실패 시 실제 DOM이 이미 바뀌었는가"** 입니다. 이 기준이 있으면 catch 범위를 함부로 넓히지 않게 됩니다.

### D6. 초기화도 같은 Diff/Patch 경로를 탄다

- `initializeDOM()`은 `createEmptyVDOM(actualRoot)`에서 시작해 `diff(빈 루트, 샘플)` → `applyPatch()`를 호출합니다.
- 초기 렌더를 별도 `innerHTML` 대입으로 처리하면, 최초 화면의 VNode와 실제 DOM이 연결되지 않습니다. 그러면 첫 Patch가 모든 노드를 새로 만들게 됩니다.
- 같은 경로를 쓰면 "최초 렌더"와 "이후 Patch"의 차이가 **입력이 빈 트리인지뿐**입니다. 코드 경로가 하나라서 테스트와 디버깅도 단순해집니다.
- 변경 배열이 비어 있어도 `applyPatch()`를 호출해 루트와 전체 연결을 준비합니다. 이 점은 "변경 없으면 Patch 생략"과 다릅니다. 초기화는 **연결을 만들어야 하는 단계**이기 때문입니다.

### D7. 의존성 주입과 composition root

- 관련 결정: `P1-INIT-TDD-01`
- 여기서 **composition root**는 앱에서 실제 구현을 골라 조립하는 유일한 지점이라는 뜻입니다.
- `init(dependencies)`는 `parseHTML`, `createSnapshot`, `diff`, `applyPatch`, `createHistory`, `getSampleHTML`, `createHandlers`를 밖에서 받습니다.
- 코어·History·Handler의 실제 구현을 골라 넣는 곳은 `src/main.ts` 한 곳입니다. 나머지 앱 코드는 "이 계약을 만족하는 함수"만 알고, 테스트는 mock으로 갈아끼울 수 있습니다.
- `createInitializer()`가 받는 History는 `Pick<History, 'get' | 'set'>`으로 좁힙니다. 초기화는 `peek`·`move`가 필요 없으므로, 더 작은 계약만 요구합니다. 이렇게 하면 테스트 대역도 작아지고, 초기화가 실수로 이력 이동을 호출하는 일도 막을 수 있습니다.
- 비용은 조립 코드와 타입이 늘어난다는 점입니다. 대신 코어 모듈을 바꿔도 앱 조립만 수정하면 되고, 테스트에서 실제 DOM·History 없이도 흐름을 검증할 수 있습니다.

### D8. 편집기 접근을 얇은 함수로 감싼다

- `readEditorHTML()`은 `editor.value`를 그대로 반환하고, `writeEditorHTML()`은 `editor.value`를 교체합니다.
- 기능은 한 줄이지만, Handler와 복원 경로가 편집기의 구체적인 DOM API를 직접 알지 않게 됩니다. 테스트에서도 "편집기에서 읽었다/썼다"를 한 지점에서 검증할 수 있습니다.
- 다만 초기화(`src/app/initialize.ts`)는 아직 `elements.editor.value`를 직접 대입합니다. 동작 차이는 없지만, 편집기 쓰기 경로가 하나로 완전히 통일되지는 않았습니다.
- 과한 추상화처럼 보일 수 있습니다. 그러나 편집기 접근이 여러 파일에 흩어지면 "누가 언제 편집기를 바꾸는가"를 추적하기 어려워지므로, 작은 교체 지점(seam)으로 남겨 둔 선택입니다.

### D9. 샘플 HTML은 폼 상태를 포함한다

- `src/sample.ts`의 샘플에는 텍스트 입력, 체크박스, 텍스트영역, 단일 선택, 다중 선택이 들어 있습니다.
- 이 요소들은 화면 장식이 아니라, Snapshot이 `value`·`checked`·`selected`를 읽고 Patch가 그 상태를 유지하는지 확인하기 위한 **테스트 재료**입니다.
- 테스트 진행표의 브라우저 확인 기록에서도 "프로필만 수정한 Patch가 폼 하위 DOM과 입력 상태를 그대로 유지하는지"를 확인했습니다.

---

## 6. 실패 모드와 엣지 케이스

| 상황 | 코드의 처리 | 이유·주의 |
|---|---|---|
| 첫 `set()` 전에 `get()` | 오류 발생 | 초기화 순서 위반을 조용히 넘기지 않는다 |
| 빈 History에서 `peek()` | `null` | 호출자가 "이동 불가"를 안전하게 판단할 수 있다 |
| 범위 밖 `move()` | 완전한 no-op | 버튼 경계에서 화면·코드·위치를 유지한다 |
| `move(0, live)` | index 유지, live만 교체 | Patch 실패 복구에서 새 이력을 만들지 않는다 |
| Diff 결과가 빈 배열 | Patch·저장 생략 | 화면 상태가 같으면 이력을 늘리지 않는다 |
| 속성 순서만 변경 | Diff 결과 없음 → 저장 안 함 | 나중에 이동하면 저장된 원문으로 돌아간다 (HIST-06) |
| `applyPatch()` 중간 실패 | 현재 entry로 전체 복원, editor 유지, `move(0)`, 오류 rethrow | 부분 변경된 화면을 남기지 않는다 |
| Patch 실패 후 복원도 실패 | `AggregateError` | 원래 오류와 복원 오류를 모두 보존한다 |
| `restoreEditor: true`인데 editor 없음 | 렌더링 전에 오류 | 화면만 먼저 바뀌는 상태를 피한다 |
| `restoreEditor: false` | 편집기 문자열 유지 | 사용자가 실패한 입력을 고쳐 재시도할 수 있다 |
| 51번째 `set()` | 가장 오래된 entry 제거, index 보정 | 세션 메모리 상한 50개 유지 |
| `history.set()` 실패 | 오류를 호출자에게 전파 | Patch는 성공했지만 이력은 이전 상태다. 복구 범위 밖의 미확정 경계 |
| 초기 샘플이 빈 문자열 | 변경 배열은 비지만 `applyPatch()`는 호출 | 루트와 전체 연결을 준비하기 위해서다 |
| 필수 DOM 요소 누락 | `getElements()`가 오류 | 시작 시점에 누락을 알린다 |
| `init()`에 의존성 없음 | 오류 | 실제 구현 없이 앱이 반쯤 뜨는 것을 막는다 |
| 편집기의 주석 | VDOM에는 들어가지 않아 실제 영역에는 안 보임, `html`에는 남음 | 화면과 편집기의 차이를 History가 각각 보관한다 |

---

## 7. 테스트 근거

| 테스트 | 확인하는 것 |
|---|---|
| HTML-01, `writeEditorHTML` | 편집기 원문을 그대로 읽고, 쓰기가 실제 영역·History를 건드리지 않음 |
| INIT-01 | 빈 루트에서 파싱·Snapshot·Diff·Patch, 편집기 원문, 첫 이력, 전체 참조 연결 |
| INIT-02 | `init()`의 의존성 조립, 버튼 클릭이 Patch·이동 핸들러를 한 번씩 호출, 이동 시 추가 저장 없음 |
| HIST-01 | `get`은 live, `peek`은 dom null 복사본과 HTML, 저장 후 원본 변경에도 entry 불변 |
| HIST-02 | 뒤로·앞으로가 화면·HTML·DOM 참조를 함께 복원 |
| HIST-03 | 범위 밖 이동이 화면·코드·위치를 바꾸지 않음 |
| HIST-04 | 과거로 돌아가 새 상태를 저장하면 미래 이력만 제거 |
| HIST-05 | 삭제·교체 전 상태를 복원한 뒤 후속 Patch가 새로 만든 노드를 수정 |
| HIST-06 | 속성 순서만 바꾼 Patch는 저장하지 않고, 이동 시 미저장 편집을 저장 원문으로 되돌림 |
| HIST-07 | 50개 상한, 가장 오래된 이력 제거, index 보정 |
| FLOW-01 | 텍스트 수정이 참조를 유지한 채 DOM에 반영되고 VDOM·원문이 한 번 저장 |
| FLOW-02 | 첫 Patch에서 삽입·교체한 노드를 다음 Patch가 다시 만들지 않고 수정 |
| FLOW-03 | 변경 없음에서 `applyPatch`·`set`·`move`를 모두 생략 |
| FLOW-04 | `applyPatch` 오류 시 새 이력 미저장, 현재 위치 유지, 화면 복원 |
| FLOW-05 | 부분 DOM 변경 후 실패해도 현재 이력으로 복원하고, editor 유지 상태에서 재시도 |
| `history.set` 실패 | applyPatch 복구 경로가 아니라 호출자에게 오류 전파 |
| 실제 앱 흐름 | 실제 의존성으로 `INIT-01·02`, `HIST-02·03`을 DOM 버튼 클릭까지 연결 |

작성 시점(2026-11-09)에 `npm run check`를 실행해 **22개 테스트 파일, 193개 테스트 통과, skip/todo 0개**를 확인했습니다. 이 수치는 앱 계층만이 아니라 프로젝트 전체 테스트 수입니다. 테스트 ID별 입력과 기대 결과는 [docs/p1_test_cases.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_test_cases.md), 실행 기록은 [docs/p1_test_boards.md](https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_test_boards.md)를 따릅니다.

---

## 8. 어려웠던 점 / 배운 점

- **"현재 화면"과 "저장된 과거"는 같은 VDOM처럼 보이지만 계약이 다릅니다.** live는 `dom` 참조가 있어야 다음 Diff가 노드를 재사용할 수 있고, 저장본은 `dom`이 없어야 이후 Patch가 과거 기록을 오염시키지 않습니다. 이 차이를 놓치면 "복원했더니 다음 Patch가 전부 새로 만든다"거나 "과거 이력이 조금씩 변한다"는 문제가 생깁니다.
- **저장은 VDOM만으로 부족합니다.** 스냅샷은 화면을 만드는 데 필요한 정보만 남기므로, 편집기의 원문·주석·들여쓰기를 복원할 수 없습니다. `{ vdom, html }`을 한 쌍으로 저장해야 화면과 편집기가 같은 시점을 가리킵니다.
- **실패 복구는 "되돌리기"와 다릅니다.** Patch 실패 복구는 이전 상태로 가는 것이 아니라 **현재 이력 상태로 화면을 맞추는** 일입니다. 편집기는 일부러 실패한 입력을 남겨 사용자가 재시도할 수 있게 합니다. "모두 되돌린다"는 직관과 다르기 때문에, 복구 코드를 읽을 때는 무엇을 남기고 무엇을 버리는지 먼저 봐야 합니다.
- **초기화를 특별 취급하지 않는 것이 단순함을 만듭니다.** 빈 루트에서 시작해 같은 Diff/Patch 경로를 타면, 최초 렌더와 이후 Patch가 같은 규칙으로 동작합니다. "최초에는 직접 그린다"는 예외를 만들지 않은 덕분에 연결 누락도 줄었습니다.
- **의존성 주입은 코드가 길어지지만 경계를 선명하게 합니다.** 주입되는 코어·History·Handler의 실제 구현을 고르는 곳은 `main.ts` 한 곳이고, 나머지는 계약만 봅니다. 테스트에서 mock을 넣을 수 있었던 것도 이 구조 덕분입니다.
- **인터페이스 분리는 작은 차이를 만듭니다.** 초기화에는 `Pick<History, 'get' | 'set'>`만 넘깁니다. 전체 History를 넘기면 편해 보이지만, 초기화가 이력 이동까지 할 수 있는 것처럼 보이고 테스트 대역도 커집니다.

---

## 9. 읽는 사람을 위한 확인 질문

1. Patch가 성공했을 때 `history.set()`에 `next`가 아니라 `completed`를 넘기는 이유는 무엇인가요? `history.set()`에 `html`도 함께 저장하는 이유는 무엇인가요?
2. 뒤로 가기에서 Diff 대신 `restoreSnapshot()`으로 전체 렌더를 하는 이유를, 저장 entry의 `dom` 상태와 연결해 설명해 보세요.
3. `applyPatch()` 실패 복구에서 `restoreEditor: false`를 쓰는 이유와, `history.set()` 대신 `history.move(0, live)`를 쓰는 이유는 무엇인가요?
4. 변경이 없는 Patch가 이력을 저장하지 않을 때, 편집기의 미저장 텍스트는 이후 뒤로 가기에서 어떻게 되나요?
