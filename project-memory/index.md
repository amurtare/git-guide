# project-memory

세션 시작 진입점. 관련 페이지만 골라 읽는다.
기록은 "기록 당시의 맥락"이다. **현재 파일·설정과 다르면 현재 파일이 우선**이며, 이쪽을 고치거나 superseded 표시한다.

## 개발 로그
- [log.md](log.md) — 작업 단위별 의도·맥락 (append-only)

## 설계 결정
- [decisions/version-source.md](decisions/version-source.md) — 버전 소스를 `VERSION` 파일로 둔 이유
- [decisions/version-display.md](decisions/version-display.md) — 화면 버전 사본 `assets/js/version.js` + 릴리즈 워크플로 비교 (B1 해소, 사용자 결정)
- [decisions/update-delivery-download.md](decisions/update-delivery-download.md) — 내려받기 안내, 앱 내 업데이트 확인 기능은 만들지 않음 (update-delivery.md를 대체)
- [decisions/release-automation.md](decisions/release-automation.md) — 태그·릴리즈를 GitHub Actions가 만드는 이유
- [decisions/reviewer.md](decisions/reviewer.md) — 독립 검수자 = Opus 5.5 서브에이전트 (사용자 결정)
- [decisions/dev-process.md](decisions/dev-process.md) — 장기 개발 프로세스 적용, 루트 `dev/`, 설계 완료 범위 A (사용자 결정·위임)
- [decisions/learning-scope-and-terms.md](decisions/learning-scope-and-terms.md) — 개념만 배운다·용어는 정확하게·단계별 완성 (R5~R7, 사용자 지시)
- [decisions/visual-style.md](decisions/visual-style.md) — HTML 시각 스타일은 visualize 스킬의 디자인 컨셉을 따른다 (사용자 지시)
- [decisions/lesson-layout.md](decisions/lesson-layout.md) — 레슨 화면은 슬라이드형, 도식 중심, 텍스트는 나레이션·툴팁 (사용자 결정)
- [decisions/term-notation.md](decisions/term-notation.md) — 용어 표기 "한글 표현 (원고 표기)" 병기 R8 (사용자 지시)
- [decisions/curriculum-foundations.md](decisions/curriculum-foundations.md) — 로컬·리모트 공용 틀, 0단계는 버전 관리 개념부터 (사용자 지시)
- [../dev/design/spiral-pass-table-draft.md](../dev/design/spiral-pass-table-draft.md) "작성 지침" — 나선형 회차(배치표·파일럿)를 만들거나 고칠 때 **먼저 읽는다**. 내용·도식·진행 방식에 대한 사용자 피드백 (사용자 지시)

## 함정
- [gotchas.md](gotchas.md) — 반복해서 부딪힐 문제와 해법

## 구조
- [components.md](components.md) — 파일 구조와 레슨·공통 스크립트 관계

## 미해결 이슈
- [open-questions.md](open-questions.md) — 장부 안내: 설계 중 [dev/plan/open-questions.md](../dev/plan/open-questions.md), 구현 중 [dev/impl/open-questions.md](../dev/impl/open-questions.md) (진행 상황은 [dev/plan/README.md](../dev/plan/README.md) "현재 위치")

## insight
- [insight/README.md](insight/README.md) — raw 메모 규칙
