# Phase 2 — 요구사항 분석

Phase 2(**Component, State, Hooks** 구현)에 들어가기 전,
각자가 **전체 요구사항(`resc/phase2.md`)을 어떻게 해석했는지** 모으는 섹션입니다.

아직 구현 전이므로 여기 있는 내용은 **해석과 제안**입니다.
3명의 분석을 비교하고, 통합 문서에서 공통 이해와 설계로 넘길 항목을 정리합니다.

## 통합 분석

- [Phase 2 요구사항 분석 — 팀 통합](Phase2-Analysis-integration) — A~E 합의안을 요구사항 중심으로 정리한 통합본

## 한눈에 비교

| 멤버 | 개념 해석의 핵심 | 제약조건 해석 (Lifting State Up 등) | 제안하는 구현 방향 | 문서 |
|---|---|---|---|---|
| 찬 | 요구사항 중심. State·Hook은 루트에서만 사용하고, Hook 세부는 참고로 분리 | 최상위 컴포넌트에서만 State·Hook, 자식은 `props`만 사용 | Hook 세부를 요구사항과 분리하고 완료 판단 중심으로 정리 | [읽기](Phase2-Analysis-chan) |
| 승수 | 카운터 예시로 상태 변경 → 재렌더링 흐름을 설명 | 루트 컴포넌트 정의와 두 번째 제약 항목은 미작성 | `hooks` 배열과 `update()`로 상태·렌더링을 관리 | [읽기](Phase2-Analysis-bennjung) |
| 엘디 | Hook 호출 순서·slot, Phase 1 재사용 경계를 상세히 분석 | 루트 인스턴스 하나, 자식은 State 없는 순수 함수 | slot·cursor·검사와 Phase 1 Diff/Patch 연결 | [읽기](Phase2-Analysis-ldcldc) |

## 멤버별 분석

- [찬 — Phase 2 요구사항 분석](Phase2-Analysis-chan)
- [승수 — Phase 2 요구사항 분석](Phase2-Analysis-bennjung)
- [엘디 — Phase 2 요구사항 분석](Phase2-Analysis-ldcldc)

## 읽는 순서 추천

1. [통합 분석](Phase2-Analysis-integration)의 **요구사항 요약**과 **합의 상태**를 먼저 읽는다.
2. 3명의 개인 분석에서 **요구사항 요약**을 비교해 해석 차이를 확인한다.
3. 설계 쟁점은 [Phase 2 설계안](Phase2-Design)에서 이어서 본다.

## 함께 볼 문서

- 요구사항 원문: `resc/phase2.md`
- Phase 1에서 만든 Virtual DOM + Diff + Patch는 Phase 2 렌더링에 그대로 재사용됩니다.
  → [Phase 1 코드 설명](Phase1-Code-Explanation) 참고
