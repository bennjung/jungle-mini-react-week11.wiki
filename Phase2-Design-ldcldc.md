# Phase 2 설계안 — 도겸 (ldcldc)

> 상태: **초안**  
> Phase 1 기준 담당: Patch(실제 DOM 반영), orderChanges(명령 정렬)

## 1. 설계 목표와 범위

- Phase 2의 State 변경 → Render → Diff → Patch 흐름을 Patch/orderChanges 관점에서 설계한다.
- Hook slot과 Hook 배열 크기 검사를 State 갱신 흐름에 어떻게 넣을지 정리한다.
- 초안 메모:
  - setter가 Hook slot/queue에 변경을 넣는 시점
  - `update()` 예약과 실제 Render 실행 시점
  - Render 결과 VDOM과 이전 VDOM의 Diff/Patch 연결
  - effect 실행과 DOM Commit 순서

## 2. 제안 구조

- 초안 메모:
  - `setState` → update 예약 → component Render → Diff → Patch
  - Batching 여부와 update 예약 방식
  - Hook slot queue 처리 시점
  - `useEffect` 등록과 Commit 이후 실행 순서
  - 배열 반환 VNode의 flatten과 Patch 연결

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

- [Phase 2 설계안 — 찬](Phase2-Design-chan): Diff 입력 VDOM과 State 변경 시점
- [Phase 2 설계안 — 승수](Phase2-Design-bennjung): 초기 mount와 Hook slot 초기화
- [Phase 2 설계안 — 레이아웃](Phase2-Design-layout)
- [Phase 2 설계안 — 메인 페이지](Phase2-Design-main-page)

## 6. 열린 질문

- setter가 Hook slot queue에 넣는 시점과 `update()` 예약을 분리할 것인가?
- Batching을 적용하면 update를 언제 flush할 것인가?
- `useEffect` 콜백을 Patch 전에 실행할 것인가, Commit 후에 실행할 것인가?
- Hook 배열 크기 검사를 `update()` 진입점과 Render 종료 중 어디서 할 것인가?

## 7. 체크리스트

- [ ] Hook slot과 queue 처리 시점을 정했다.
- [ ] Hook 배열 크기 검사 시점과 오류를 정했다.
- [ ] State 변경 → Render → Diff → Patch 흐름을 정리했다.
- [ ] effect 실행 시점과 다른 모듈과의 경계를 정리했다.
