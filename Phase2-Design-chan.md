# Phase 2 설계안 — 찬 (chan95821)

> 상태: **초안**  
> Phase 1 기준 담당: Diff 모듈(매칭·변경 계산·이동), 앱 흐름 통합

## 1. 설계 목표와 범위

- Phase 2의 State 변경을 기존 Diff/Patch 흐름과 어떻게 연결할지 설계한다.
- Hook slot과 Hook 배열 크기 검사를 Diff/Patch 경계에서 어떻게 보장할지 정리한다.
- 초안 메모:
  - Phase 2에서 Diff가 입력받는 이전·다음 VDOM의 생성 시점
  - State 변경 → Render → Diff → Patch에서 Diff의 책임 범위
  - 컴포넌트 identity/key가 Diff 매칭에 미치는 영향

## 2. 제안 구조

- 초안 메모:
  - 컴포넌트 Render 결과를 VDOM으로 변환하는 경계
  - Diff 호출 전후의 VDOM `dom` 참조 연결 방식
  - State 변경이 여러 번 발생했을 때 Diff를 언제 한 번 실행할지
  - Hook 순서 검사와 Diff 재귀의 관계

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

- [Phase 2 설계안 — 승수](Phase2-Design-bennjung): 초기화·Snapshot과 VDOM 생성 경계
- [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc): Patch, orderChanges와 State 갱신 순서
- [Phase 2 설계안 — 레이아웃](Phase2-Design-layout)
- [Phase 2 설계안 — 메인 페이지](Phase2-Design-main-page)

## 6. 열린 질문

- 컴포넌트 Render 결과가 VNode 배열일 때 Diff 루트는 어떻게 표현하는가?
- State 변경이 여러 번 발생하면 Diff를 한 번만 실행할 것인가?
- Hook 순서 검사를 Diff 진입점에서 할 것인가, `FunctionComponent.update()`에서 할 것인가?
- 컴포넌트 identity/key를 Diff 매칭에 어떻게 반영할 것인가?

## 7. 체크리스트

- [ ] Hook slot 제약을 설계에 반영했다.
- [ ] Hook 배열 크기 검사 시점과 오류를 정했다.
- [ ] State 변경 → Render → Diff → Patch 흐름을 정리했다.
- [ ] 다른 모듈과의 경계와 열린 질문을 정리했다.
