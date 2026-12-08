# 발표 구성

> `presentation.pdf`(최종 발표, 16장)를 슬라이드별로 정리한 것입니다. 발표 대본이 아니라 "어느 슬라이드에서 무슨 근거를 말하는지" 찾기 쉽게 만든 목차입니다.

| # | 슬라이드 | 핵심 내용 | 근거 문서 |
| --- | --- | --- | --- |
| 1 | 표지 | 딱 재고 — 명세서 한 장, 확인한 만큼만 재고로 / 팀 소개 | `PRD.md` 1절 |
| 2 | 만든 것, 기능 7개 | F-01~F-07 한눈에 보기 (상품·단위 등록 / 발주 작성·전달 / 명세서 업로드·판독 / 발주와 대조·확정 / 박스·낱개 환산 / 예외 건 승인·반려 / 변경 이력 조회) | `PRD.md` 3절, `docs/requirements/backlog.md` |
| 3 | 업로드 대기부터 재고 반영까지 | 핵심 상태 흐름 4단계(업로드 대기→판독 중→직원 확인 대기→재고 반영 완료) + 예외 건 분기(사장 승인 대기→승인/반려) | `docs/requirements/user-flows.md`, `docs/decisions/mvp-scope.md` |
| 4 | 문제(WHO·WHY) | 명세서 1장 7분(기준서 대조 포함 17분), 반복 오류 4가지(박스·낱개 혼동·오선택·줄 누락·오타) | `docs/interview/client-meeting-1.md` |
| 5 | 1주차의 우리와 지금의 우리 | 아이디어→검증, 기능 많이→하나 끝까지, "잘 돌아갑니다"→"17/17, 0/5", AI 빨리→버린 것 기록 | `docs/decisions/scaffold-log.md`, `docs/domain/ai-check-log.md` |
| 6 | 팀 역할 | 5명, 스프린트마다 역할 교대(S1~S8) | `docs/team/roles.md` |
| 7 | 판단 01 — POS 연동 제외 | 고객 요청(데이터 한 곳 관리)에도 F-08을 선택으로 내린 이유 | `docs/decisions/mvp-scope.md` |
| 8 | 판단 02 — LLM 실험 결과 | OCR+LLM vs OCR+규칙 비교, 글자 정확 시 17/17, 합계 판독만 0/5(이슈 #39 추적 중) | `chongchongchongchong` issue #39, `tests/fixtures/ocr_llm_compare/` |
| 9 | 판단 02 — LLM이 맡는 범위 | 하는 일(서식 정리, 품목 후보)과 하지 않는 일(재고 반영, 추측, 원본 열람) | `docs/domain/03-rules-states-llm.md` 3-4 |
| 10 | 판단 03 — 기술 스택 | React + FastAPI + PostgreSQL + Figma + Vercel | `docs/STACK.md` |
| 11 | 증명 — 문장이 테스트가 된다 | 인수 조건 70개·스토리 8개 → 테스트 157개 → 일부러 틀리기. US-08 예시 코드 | `docs/requirements/backlog.md`, `docs/decisions/first-feature.md` |
| 12 | 증명 — 일부러 틀려 보기 | 오류 9개 중 6개 적발, 나머지 3개 처리 경위(테스트 추가/팀 질문으로 전환) | `docs/decisions/first-feature.md` 3절 |
| 13 | 효과 확인 | 재고 반영 시간·월 실사 불일치·LLM 수정 비율·비용 측정 — 목표 대비 지금 상태 | `docs/PRD.md` |
| 14 | AI를 멈춘 곳 | AI 확인 기록 보류 10건·채택 19건, 맡긴 일/안 맡긴 일, 보류 사례 2건(승인 단가 덮어쓰기, 충돌 정리 중 기능 삭제) | `docs/domain/ai-check-log.md` |
| 15 | 못 한 것과 배운 것 | Vercel DB 연결, 합계 판독 0/5, 손글씨 검증 못 함, 프론트 로그인/역할별 화면 — 배운 점 3가지 | `docs/decisions/scaffold-log.md`, 12/1~12/7 daily log |
| 16 | 마무리 | 감사합니다 | — |

## 최신 상태와 다른 점 (발표 자료 vs 지금 코드, 2026-12-08 기준)

> 발표 PDF는 만들어진 시점의 스냅샷이라, 그 뒤 PM 결정으로 바뀐 것들을 여기 적어 둡니다. 발표 때 질문이 나오면 이 표로 보충 설명하면 됩니다.

| 슬라이드에 없는 것 | 지금 상태 |
| --- | --- |
| 거래처(Supplier) 기능 | 2026-12-07 PM 결정으로 선택 기능(US-09, F-09)에 정식 포함됨 (`docs/decisions/mvp-scope.md`) |
| 프론트 로그인(슬라이드 15 "못 한 것") | 비밀번호+JWT 로그인으로 이미 전환 완료 (frontend PR #10, 12/1) |
| 배포 DB 연결(슬라이드 15 "못 한 것") | 12/7 읽기 전용 재확인 결과 복구된 것으로 보임(`/auth/login`이 500 대신 401 반환) — 다만 문서로 공식 기록하진 않기로 함 |
