# Phase 2 설계안 — 승수 (bennjung)

> 상태: **초안**  
> Phase 1 기준 담당: 초기화·HTML 파싱, VDOM Snapshot, 요구사항 문서

## 1. 설계 목표와 범위

- Phase 2의 초기 mount와 VDOM Snapshot/생성 흐름을 설계한다.
- Hook slot 저장소가 컴포넌트 mount 시점에 어떻게 초기화되는지 정리한다.
- 초안 메모:
  - 초기 HTML/컴포넌트 Render 결과를 VDOM으로 만드는 경계
  - `createSnapshot()`과 컴포넌트 Render의 역할 차이
  - 초기 mount에서 Hook slot을 언제 생성할지
  - 입력값·선택 상태를 컴포넌트 State와 어떻게 구분할지

## 2. 제안 구조

- 초안 메모:
  - `initializeDOM()`과 Phase 2 `mount()`의 관계
  - 초기 VDOM을 실제 영역에 반영하는 순서
  - State가 없는 초기 렌더링과 State가 있는 갱신 렌더링의 차이
  - Snapshot 데이터와 컴포넌트 VDOM 데이터의 공존 방식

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

- [Phase 2 설계안 — 찬](Phase2-Design-chan): Diff 입력 VDOM과 Render 결과 연결
- [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc): Patch·State 갱신·orderChanges 연결
- [Phase 2 설계안 — 레이아웃](Phase2-Design-layout)
- [Phase 2 설계안 — 메인 페이지](Phase2-Design-main-page)

## 6. 열린 질문

- 초기 mount와 기존 `initializeDOM()`을 하나의 경로로 합칠 것인가?
- 초기 렌더링에서 Hook slot 생성 시점은 컴포넌트 함수 호출 전인가, 호출 중인가?
- Snapshot 기반 VDOM과 컴포넌트 기반 VDOM을 같은 타입으로 유지할 수 있는가?
- 초기 State와 입력 요소의 `properties`가 충돌할 때 우선순위는 무엇인가?

## 7. 체크리스트

- [ ] Hook slot 초기화 시점을 정했다.
- [ ] Hook 배열 크기 검사 시점과 오류를 정했다.
- [ ] 초기 mount와 Snapshot/VDOM 생성 경계를 정리했다.
- [ ] 다른 모듈과의 경계와 열린 질문을 정리했다.
