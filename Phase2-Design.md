# Phase 2 — 설계안

Phase 2 구현 전에 각자가 제안하는 설계 초안을 모으는 섹션입니다.

> 상태: **초안**  
> 이 문서의 내용은 확정 설계가 아니며, 팀 논의를 위한 제안입니다.

## 문서 목록

| 구분 | 문서 | 상태 |
|---|---|---|
| 찬 | [Phase 2 설계안 — 찬](Phase2-Design-chan) | 초안 |
| 승수 | [Phase 2 설계안 — 승수](Phase2-Design-bennjung) | 초안 |
| 도겸 | [Phase 2 설계안 — 도겸](Phase2-Design-ldcldc) | 초안 |
| 통합 | [Phase 2 설계 통합안 — 비교·병합 후보](Phase2-Design-merged) | 병합 후보·미승인 |
| 레이아웃 | [Phase 2 설계안 — 레이아웃](Phase2-Design-layout) | 초안 |
| 메인 페이지 | [Phase 2 설계안 — 메인 페이지](Phase2-Design-main-page) | 초안 |

### 작성 방식의 최신 논의

찬 설계안은 **1차 목표를 `h()` 기반 핵심 기능 완성**, **HTML → VDOM 번역기를 후속 목표**로 변경했다. 기존 HTML·tagged template·임시 표식 논의는 후속 검토 자료다. 상세 내용은 [찬 설계안](Phase2-Design-chan)과 [통합 비교](Phase2-Design-merged)를 참고한다. 이 변경만으로 다른 개인안의 반환형·event·갱신 정책까지 팀 합의로 확정하는 것은 아니다.

## 공통 제약

모든 설계안은 아래 두 제약을 전제로 합니다.

### 1. Hook slot

- `FunctionComponent`는 Hook 호출 기록을 담는 `hooks` 저장소를 가진다.
- `useState`, `useEffect`, `useMemo` 호출 하나가 slot 하나를 차지한다.
- 렌더링 시작 시 cursor는 0부터 시작하고, Hook 호출 순서대로 slot을 읽는다.
- 첫 렌더링에서 slot이 없으면 초기값으로 생성한다.
- 이후 렌더링에서는 기존 slot을 재사용하며, 같은 순서를 유지해야 한다.
- `useState` slot은 현재 값, setter, 업데이트 queue를 가진다.
- `useEffect` slot은 의존성, cleanup, 실행 정보를 가진다.
- `useMemo` slot은 의존성, 이전 계산 결과를 가진다.
- setter는 특정 Hook slot에 귀속되며 다른 slot이나 다른 컴포넌트 인스턴스와 공유하지 않는다.

### 2. Hook 배열 크기 검사

- 첫 렌더링에서는 cursor가 가리키는 slot이 없으면 새로 만든다.
- 업데이트 렌더링에서 slot이 없으면 “이전 렌더보다 Hook이 많다”는 오류를 낸다.
- 컴포넌트 렌더링이 끝난 뒤 `cursor !== hooks.length`이면 “Hook이 줄었다”는 오류를 낸다.
- 같은 위치의 Hook 종류(kind)가 다르면 Hook 순서 변경 오류를 낸다.
- 조건문·반복문·early return으로 Hook 개수나 순서가 바뀌면 허용하지 않는다.

## 읽는 순서

1. 각자의 **제안 구조**를 읽고 공통점과 차이를 확인한다.
2. **Hook slot / 배열 크기 검사** 제약을 모든 설계가 지키는지 확인한다.
3. 레이아웃과 메인 페이지 설계가 컴포넌트 구조와 어떻게 연결되는지 확인한다.
4. 열린 질문을 모아 팀 회의 아젠다로 만든다.
