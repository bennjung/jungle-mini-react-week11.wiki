# Phase 1 코드 설명 - 승수 (bennjung)

담당 범위는 테스트 명세의 2. 초기화(INIT), 3. 코드 읽기·파싱(HTML), 4. 스냅샷(SNAP)이다. 편집기의 HTML 원문을 화면과 분리된 DOM으로 파싱하고, 비교 가능한 VDOM 데이터로 바꾸는 과정과 최초 실행 순서를 구현했다.

이 페이지는 이 세션에서 구현한 부분을 중심으로 설명한다. 이후 팀 통합으로 바뀐 함수 계약은 현재 코드 기준으로 표시한다. 요구사항 원문은 [resc/phase1.md][requirements], 세부 입력·기대 결과는 [docs/p1_test_cases.md][test-cases]를 따른다.

## 1. 내가 구현한 범위

- [src/app/init.ts][init] — 편집기·실제 영역·버튼 조회, 초기화 순서 조율, 버튼 이벤트 연결.
- [src/app/initialize.ts][initialize] — 의존 함수를 받아 `initializeDOM(sampleHTML)`을 만들고, 최초 렌더링과 편집기·첫 이력 준비를 연결.
- [src/app/editor.ts][editor]의 `readEditorHTML()` — 전달받은 편집기 요소에서 HTML 원문 읽기.
- [src/vdom/create.ts][create]의 `parseHTML()`, `createSnapshot()`, `snapshotChildren()`, `snapshotNode()`, `readAttributes()`, `readProperties()` — HTML 파싱과 VDOM 데이터 추출.
- [src/vdom/types.ts][types]의 기존 `VNode`·`VRoot` 계약을 사용해 구현했다. 기존 `createEmptyVDOM()`도 초기 비교 기준으로 재사용했다.
- [tests/unit/app.init.test.ts][init-tests] — 초기화·버튼 연결 검증. [editor.read.test.ts][editor-tests], [html.parse.test.ts][html-tests], [html.empty.test.ts][empty-tests] — 원문 읽기·파싱·빈 입력 검증.
- [tests/unit/vdom.snapshot.test.ts][snapshot-tests] — SNAP-01~06 검증. [tests/helpers/html.context.ts][context] — History mock이 연결된 사전 상태와 유지 조건 확인.

**협업 경계:** UI 셸·초기 테스트 환경과 실제 DOM을 변경하는 Patch는 엘디, Diff는 찬의 담당 영역이다. 나는 초기화에서 이 모듈을 호출하는 연결부와 HTML → VDOM 변환을 구현했다. 초기에는 Snapshot·Diff·Patch·History·핸들러를 테스트 대역으로 주입했다. 이후 실제 History·복원·핸들러와 앱 실행 연결이 추가된 과정은 [통합 코드 설명](Phase1-Code-Explanation-integration)을 참고하면 된다.

현재 `create.ts`의 `cloneSnapshotData()`와 `editor.ts`의 `writeEditorHTML()`은 후속 History·복원 작업에서 추가됐다. 이 페이지에서 설명하는 최초 담당 구현과 구분한다.

## 2. 핵심 흐름 (자연어)

### 2.1 함수 초기화 

`init(dependencies)`에서 편집기·실제 영역·버튼을 조회하고, 전달받은 History 생성 함수와 샘플 조회 함수를 호출하도록 구현했다. 여기서 `actualRoot`는 렌더링 결과를 표시할 컨테이너임.

`createInitializer(elements, history, dependencies)`는 이 값들을 기억하는 `initializeDOM(sampleHTML)`을 반환한다. 초기화 함수를 별도로 꺼내 호출할 수 있어, 테스트에서는 `<section><p>A</p></section>`을 직접 전달해 초기화 부분만 검증할 수 있다.

초기화 함수의 순서는 다음과 같다.

1. `createEmptyVDOM(actualRoot)`로 자식이 없는 비교 기준을 준비.
2. `parseHTML(sampleHTML)`로 임시 DOM을 만들고, `createSnapshot()`으로 샘플 VDOM을 생성.
3. 주입받은 `diff()`에 빈 VDOM과 샘플 VDOM을 전달하고, 그 결과를 주입받은 `applyPatch()` 전달.
4. 반영이 끝나면 편집기의 `value`를 샘플 원문으로 설정하고, 반영된 VDOM과 원문을 `history.set()`에 전달. 빈 비교 기준은 저장 X.

초기화 후에는 `bindEvents()`로 버튼을 전달받은 핸들러에 연결한다. Patch 클릭은 `handlePatch()`, 뒤로·앞으로 클릭은 각각 `handleHistoryMove(-1)`, `handleHistoryMove(1)`을 한 번씩 호출하도록 했다. 마지막으로 `history.get()`으로 현재 VDOM을 받아 요소들과 함께 반환한다.

이 부분에서 구현한 것은 **함수 호출 순서·인자 전달·편집기 설정·이벤트 등록**이다. 담당 모듈이 준비되기 전에는 Snapshot·Diff·Patch·History·핸들러를 mock으로 주입해 이 연결을 검증했다.

### 2.2 HTML 코드 파싱 -> 임시 Real DOM 생성

`readEditorHTML(editor)`는 전달받은 textarea의 현재 `value`를 그대로 반환하도록 구현했다. textarea 자체의 태그나 초기 내용을 읽지 않으며, 원문의 줄바꿈·들여쓰기도 유지한다.

`parseHTML(html)`은 화면에 붙이지 않은 `<template>`을 만들고 그 안에 HTML을 파싱한다. 반환하는 것은 `template.content`인 `DocumentFragment`다. 예를 들어 section 다음에 span이 있는 입력이면 임시 루트 아래에도 그 두 요소가 같은 순서로 생긴다. 입력이 빈 문자열이면 임시 루트의 자식도 없다.

두 함수는 편집기 원문을 읽고 파싱한 결과를 반환하는 데까지만 동작한다. 임시 노드를 실제 영역에 삽입하거나 현재 VDOM을 교체하지 않는다. 테스트에서는 기존 화면·현재 VDOM이 유지되는지와 연결된 History mock에 추가 저장·이동 호출이 없는지도 확인했다.

### 2.3 임시 Real DOM -> Virtual DOM 생성

`createSnapshot(parsedRoot)`는 전달받은 루트의 자식들을 `snapshotChildren()`에 넘기고, 변환한 자식 배열과 `dom: null`을 가진 `VRoot`를 반환한다. 파싱용 DocumentFragment나 실제 영역 컨테이너를 샘플 요소로 한 겹 더 넣지 않는다.

`snapshotChildren()`은 DOM의 자식 순서대로 `snapshotNode()`를 호출하고, 반환값이 null인 노드는 결과에서 제외한다. 같은 순회 함수를 루트와 요소의 자식에 사용해 중첩 구조에서도 순서를 유지하도록 했다.

`snapshotNode()`는 요소와 텍스트를 나누어 복사한다. 요소는 `nodeType: 1`, 대문자 `tagName`, 속성 배열, 자식 배열, 입력 상태 객체를 가진다. 텍스트는 `nodeType: 3`, 문자열 `nodeValue`를 보존하고 `tagName`은 null로 둔다. 주석은 null을 반환해 제외한다. 따라서 텍스트 A → span → 텍스트 C처럼 요소 사이에 있는 텍스트도 순서를 유지한다.

`readAttributes()`는 속성을 이름·값 객체로 복사한다. `class`, `title`, 새 `data-*` 속성을 각각 분기하지 않고 모두 같은 방식으로 읽는다. `key`도 제거하지 않고 복사한다.

입력 요소의 상태는 `readProperties()`로 별도 수집한다. 읽는 범위는 정해진 스키마에 한정했다.

| 태그 | 수집하는 properties |
|---|---|
| INPUT | `value`, `checked`, `indeterminate` |
| TEXTAREA | `value` |
| SELECT | `value` |
| OPTION | `selected` |

예를 들어 checkbox의 `checked` 속성 값은 빈 문자열이지만, 현재 체크 상태는 `properties.checked`의 true·false로 표현한다. 속성이 없어 기본값인 경우에도 스키마에 있는 프로퍼티는 생략하지 않는다. TEXTAREA는 내용에서 읽은 value를, SELECT는 value와 각 OPTION의 selected 상태를 저장한다.

여기서 읽는 값은 전달받은 DOM 요소의 현재 값이다. HTML 원문을 파싱한 임시 요소를 넘기므로, 실제 화면에서만 사용자가 바꾼 입력값을 자동으로 가져오지는 않는다.

Snapshot은 속성 객체·배열·자식 배열·properties 객체를 새로 만든다. 현재 프로퍼티 스키마의 값은 문자열·불리언이므로 원본 DOM의 속성·텍스트·자식 구조를 나중에 바꾸어도 이미 만든 데이터에 반영되지 않는다.

변환이 끝나면 `VRoot`와 모든 `VNode`의 `dom`은 null이다. 임시 DOM이나 이전 VDOM의 실제 노드 참조를 저장하지 않는다. 테스트에서는 이 전체 미연결 상태와 원본 수정 후 데이터 유지, 기존 화면·History mock 유지를 확인했다.

## 3. 함수별 설명

| 함수 | 역할 | 왜 이렇게 나눴는가 |
|---|---|---|
| `getElements()` | 편집기·실제 영역·버튼 조회와 누락 검사 | DOM 조회를 앱 실행 순서에서 분리 |
| `init(dependencies)` | 요소·History·샘플·초기화·이벤트 연결 순서 조율 | 실제 구현과 테스트 대역을 같은 경로로 사용 |
| `createInitializer()` | 요소·History·의존 함수를 기억하는 초기화 함수 생성 | `initializeDOM(sampleHTML)`만 독립적으로 호출해 검증 |
| `initializeDOM(sampleHTML)` | 빈 기준 생성부터 첫 이력 저장까지 실행 | 최초 실행에도 동일한 Snapshot → Diff → Patch 경로 적용 |
| `bindEvents()` | 각 버튼에서 해당 핸들러 호출 | 이벤트 등록과 변경·복원 로직 분리 |
| `readEditorHTML(editor)` | 편집기의 현재 HTML 원문 반환 | UI 구조와 원문을 혼동하지 않고 요소를 인자로 전달 |
| `parseHTML(html)` | 문자열을 임시 DocumentFragment로 파싱 | 브라우저 파싱과 데이터 복사·화면 반영 분리 |
| `createEmptyVDOM(actualRoot)` | 실제 컨테이너에 연결된 빈 비교 기준 생성 | 최초 렌더링을 위한 이전 상태 표현 |
| `createSnapshot(parsedRoot)` | 루트 자식들의 데이터를 새 VRoot로 복사 | 논리적 루트와 실제 요소 노드를 구분 |
| `snapshotChildren()` | 자식 순회·순서 보존·제외 노드 필터링 | 루트와 요소의 자식에 동일한 순회 규칙 적용 |
| `snapshotNode(node)` | 요소·텍스트 변환, 주석 등 비지원 노드 제외 | 노드 종류에 따른 변환 규칙을 한곳에 모음 |
| `readAttributes(element)` | 모든 속성을 이름·값 배열로 복사 | 속성마다 전용 분기를 추가하지 않음 |
| `readProperties(element)` | 스키마에 지정된 현재 DOM 프로퍼티 읽기 | HTML 속성과 입력·선택 상태를 구분 |

## 4. 설계 결정과 이유

아래 항목은 새 제안이 아니라 구현에 사용한 공유 계약과 결정 기록이다. 자세한 내용은 [docs/p1_decisions.md][decisions], 함수·타입은 [docs/p1_interfaces.md][interfaces], 호출 구조는 [docs/p1_function_flow.md][flow]를 참고한다.

- **P1-INIT-TDD-01 — 초기화 분리와 의존성 주입:** 내부 초기화 함수를 팩터리로 분리해 명세의 `initializeDOM()`을 직접 테스트했다. 담당자가 다른 모듈은 mock으로 제공해 초기화의 인자 전달·실행 순서·이벤트 연결부터 검증했다.
- **P1-HTML-01 — 편집기 요소를 인자로 전달:** `readEditorHTML(editor)`가 현재 `value`만 읽도록 정했다. 호출자가 어떤 편집기를 읽을지 정하고 읽기 함수는 원문 보존에 집중한다.
- **P1-SNAP-01 — 데이터 복사와 참조 미연결:** 파싱된 구조를 재귀 복사하고 Snapshot에서는 실제 DOM을 연결하지 않는다. 빈 입력부터 입력 상태 수집까지 같은 변환 경로를 사용한다.
- **P1-VDOM-ROOT-01 — VRoot와 VNode 분리:** 기존 공유 타입을 따라 실제 컨테이너에 대응하는 논리적 루트와 샘플 요소·텍스트를 구분했다. 컨테이너 자체의 태그·속성은 Diff 대상이 아니다.
- **P1-KEY-01 — key 속성 보존:** 변환 단계에서는 key도 일반 속성으로 복사한다. 이 프로젝트의 key 보존 규칙이며, React 공식 동작에 대한 설명은 아니다.
- **P1-PROPERTY-SNAPSHOT-01 — 프로퍼티 기본값도 수집:** checked가 false이거나 value가 빈 문자열이어도 읽는다. 이름을 생략하지 않아야 뒤의 Diff가 true → false나 문자열 → 빈 값 변경을 비교할 수 있다.
- **후속 통합: P1-PATCH-LINK-02:** 유지 노드의 참조 연결을 Diff가 맡는 현재 계약을 따른다. 따라서 Snapshot 종료 시 전체 null이라는 보장과 Diff 종료 시 일부 참조가 연결된 상태를 구분한다. 최초 mock 구현 당시의 Patch 연결 설명을 현재 전체 흐름에 그대로 적용하지 않는다.

## 5. 어려웠던 점 / 배운 점

- **테스트의 호출 대상도 명세다.** 처음 INIT-01을 기존 `init()`과 앱 기본 샘플로 검사했지만, 명세는 초기화 함수와 특정 입력을 지정하고 있었다. 초기화 함수를 분리한 뒤 그 입력을 직접 전달하도록 고쳤다. 결과 화면이 비슷하다는 이유로 테스트 범위를 바꾸면 다른 기능을 검증하게 된다.
- **임시 DOM과 실제 DOM은 역할이 다르다.** HTML 파싱에는 DOM 객체를 사용하지만, 그 객체를 화면 노드 참조로 저장하면 안 된다. Snapshot에서 `dom: null`을 확인하는 이유는 데이터를 읽는 단계와 화면을 생성·재사용하는 단계를 구분하기 위해서다.
- **같은 객체 모양이라도 초기 상태가 다르다.** 빈 비교용 VRoot는 작업 대상 컨테이너가 필요하므로 `dom`이 연결돼 있다. 새 Snapshot의 VRoot는 아직 화면과 연결되지 않아 null이다. 둘을 같은 빈 객체 생성으로 취급하면 초기 연결 시점을 혼동한다.
- **속성과 프로퍼티를 따로 봐야 한다.** checkbox의 checked 속성과 checked 프로퍼티, textarea 내용과 value처럼 HTML 표현과 현재 상태가 다르다. 고정 스키마를 사용해 뒤 단계가 비교할 상태를 명시적으로 정리했다.
- **mock 통과와 실제 모듈 통과는 다르다.** INIT의 mock Patch는 테스트용 화면을 만들고 mock History는 저장 호출을 기록한다. 이것으로 초기화·버튼 연결은 검증할 수 있지만 실제 Diff 계산이나 이력 데이터 보존까지 증명하지는 않는다. HTML·Snapshot의 History 유지 조건도 실제 초기화에 연결한 mock의 추가 저장·이동 여부를 확인하고, History 자체는 HIST에서 다룬다.
- **실패 원인을 구분해 기록해야 한다.** 테스트를 먼저 만들었을 때 함수가 없어 호출에서 중단된 경우와, 구현이 실행됐지만 기대값이 달라 assertion이 실패한 경우는 다르다. HTML-03도 테스트를 먼저 작성했지만 빈 Snapshot 구현 전까지는 호출에서 중단됐으며, Snapshot 완성 후 기존 기대값으로 통과했다.

검증은 [INIT-01~02·HTML-01~03·SNAP-01~06 명세][test-cases]에서 시작했다. INIT-01을 두 테스트로 나누어 담당 범위의 테스트 함수는 INIT 3개·HTML 3개·SNAP 6개다. 최초 구현 당시에는 기존 빈 루트 테스트 1개까지 포함해 전체 13개가 통과했다. 이후 통합으로 테스트가 추가됐으며, 이 문서 작성 시점인 **2026-11-09에 `npm run check`를 실행해 현재 전체 22개 파일·193개 테스트와 타입 검사의 통과를 확인했다.** 193개는 내가 맡은 범위만의 개수가 아니라 프로젝트 전체 결과다. 현재 ID별 결과는 [docs/p1_test_boards.md][test-board]를 따른다.

## 6. 읽는 사람을 위한 확인 질문

1. 빈 비교용 VRoot는 actualRoot를 가리키는데, 새 Snapshot의 VRoot와 모든 하위 노드는 왜 `dom: null`이어야 할까요? 현재 통합 코드에서는 어느 단계가 유지 노드와 새 노드를 각각 연결하나요?
2. `parseHTML()`이 임시 DOM을 만들었는데도 바로 실제 영역에 넣지 않고 `createSnapshot()`을 거치는 이유는 무엇인가요? 원본 임시 DOM을 나중에 수정하면 이미 만든 Snapshot은 어떻게 되나요?
3. HTML 속성만 복사하면 checkbox·textarea·select에서 어떤 상태를 놓칠 수 있을까요? History mock으로 추가 저장이 없음을 확인하는 것과 실제 History의 과거 데이터 보존을 검증하는 것은 어떻게 다른가요?

[requirements]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/resc/phase1.md
[test-cases]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_test_cases.md
[decisions]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_decisions.md
[interfaces]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_interfaces.md
[flow]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_function_flow.md
[test-board]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/docs/p1_test_boards.md
[init]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/src/app/init.ts
[initialize]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/src/app/initialize.ts
[editor]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/src/app/editor.ts
[create]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/src/vdom/create.ts
[types]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/src/vdom/types.ts
[init-tests]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/tests/unit/app.init.test.ts
[editor-tests]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/tests/unit/editor.read.test.ts
[html-tests]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/tests/unit/html.parse.test.ts
[empty-tests]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/tests/unit/html.empty.test.ts
[snapshot-tests]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/tests/unit/vdom.snapshot.test.ts
[context]: https://github.com/bennjung/jungle-mini-react-week11/blob/dev/tests/helpers/html.context.ts
