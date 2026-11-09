# Phase 1 — 코드 설명

Phase 1에서 각자가 구현한 **Virtual DOM 변환 · Diff · Patch · 편집기/화면 · State History**를
코드 없이 **자연어 흐름으로 설명**하는 섹션입니다.

같은 기능을 서로 다른 방식으로 풀었을 수 있습니다.
아래 비교표와 멤버 페이지를 대조하며 읽으면 "왜 그렇게 설계했는지"가 드러납니다.

## 한눈에 비교

| 멤버 | 구현 범위 | 핵심 설계 결정 (한 줄) | 읽기 좋은 포인트 | 문서 |
|---|---|---|---|---|
| 찬 | Diff 알고리즘 전체 + 앱 흐름(history/patch) 통합 | key 매칭 + 명령 의존성 정렬로 "최소 변경" 보장 | 매칭·이동 판정 로직의 자연어 풀이 | [읽기](Phase1-Code-Explanation-chan) |
| 벤 | 초기화·HTML 파싱, VDOM 스냅샷(입력 상태 보존) | 작성 예정 | 작성 예정 | [읽기](Phase1-Code-Explanation-bennjung) |
| 엘디 | UI 셸·테스트 환경, Patch(실제 DOM 반영) | 작성 예정 | 작성 예정 | [읽기](Phase1-Code-Explanation-ldcldc) |

> 구현 범위는 git 기록을 바탕으로 한 초안입니다. 본인이 직접 정정해서 채워주세요.

## 멤버별 설명

- [찬 — Diff 알고리즘과 변경 명령 흐름](Phase1-Code-Explanation-chan) ✅ *(예시 완성 — 이 구성을 참고해서 채워주세요)*
- [벤 — Phase 1 코드 설명](Phase1-Code-Explanation-bennjung) *(템플릿)*
- [엘디 — Phase 1 코드 설명](Phase1-Code-Explanation-ldcldc) *(템플릿)*

## 통합 브랜치 설명

- [통합 임시 브랜치 — 앱 부수 로직](Phase1-Code-Explanation-integration) — Diff·Create VDOM·Patch 코어를 제외한 History·복원·Handler·앱 조립 흐름

## 읽는 순서 추천

1. 먼저 각자 페이지의 **"핵심 흐름 (자연어)"** 만 읽기
2. 같은 모듈(예: Diff)을 담당한 사람끼리 **"설계 결정과 이유"** 대조하기
3. 마지막에 **"확인 질문"** 으로 서로의 설명이 정확한지 검증하기
