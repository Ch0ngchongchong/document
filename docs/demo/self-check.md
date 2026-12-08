# 발표 전 자기 점검

- 작성일: 2026-12-08 (질문만 채움. 답은 각자 직접 씀)
- 팀명: 딱 재고

> 질문은 `demo-reviewer` 지시문(`.claude/agents/demo-reviewer.md`, 이슈 #196)으로 만들었고 받은 그대로 옮겼다. 다만 근거 칸의 임시 작업 폴더 경로는 저장소 기준 경로로 바꿨다. 저장소는 셋이다. 문서는 `document`, 백엔드는 `chongchongchongchong`, 프론트는 `frontend`.
> 근거 칸의 줄 번호·커밋은 질문을 만든 에이전트가 적은 것이라 사람이 아직 다시 확인하지 않았다. 답을 쓰면서 파일을 열 때 같이 확인한다.
> '질문 근거'는 질문이 어디서 나왔는지, '근거'는 **내가 답할 때 본 파일·화면**이다.
> 팀 질문 ①은 `docs/demo/`(main)와 아직 병합되지 않은 `origin/docs/189-demo-presentation-outline-scenario`의 `demo-scenario.md`·`final-presentation.md`를 근거로 했다. ③은 처음에 RUNBOOK 없이 만들었다가, `docs/RUNBOOK.md`가 main에 생긴 뒤 RUNBOOK '알려진 제한사항' 기준으로 다시 받아 11~13번을 바꿨다 (이슈 #202).

## 1. 팀 질문

### ① 발표 내용

| # | 질문 | 질문 근거 | 우리 답 (2~3문장) | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 1 | 슬라이드 9에는 담당자 이름·연락처를 "온디바이스 마스킹"으로 막는다고 되어 있는데, 코드 주석에는 원본 사진이 서버로 가고 서버에서 가린다고 적혀 있습니다. 실제로는 어디서 가리는 겁니까? 그리고 마스킹이 키워드("대표", "문의", "주소" 등)가 들어간 줄을 통째로 지우는데, 품목 줄이 이 키워드 때문에 지워지면 직원은 그 줄이 빠졌다는 걸 어느 화면에서 어떻게 알게 됩니까? | 발표 PDF 9장 "하지 않는 일" / 백엔드 `app/services/masking.py` 1-12행 주석, `_DROP_LINE_KEYWORDS`, `mask_sensitive()` / `app/services/reading.py` 159행 | | | 네 / 애매함 / 못 하겠음 |
| 2 | 4장에서 고객의 반복 오류로 "거래명세서 줄 누락"을 꼽았고, 8장·15장에서는 합계 판독이 0/5라고 했습니다. 그런데 코드는 합계를 못 읽으면 `summary_mismatch`를 항상 False로 둡니다. 지금 상태에서 OCR이 품목 줄 하나를 놓치면, 그 줄은 어떤 경로로 직원 앞에 "확인 필요"로 나타납니까? 아니면 그대로 `재고 반영 완료`까지 갈 수 있습니까? | 발표 PDF 4·8·15장 / 백엔드 `app/services/reading.py` 308행 주석("합계를 못 읽었으면 항상 False"), `Evaluation` 클래스 | | | |
| 3 | 14장에서 "승인 단가를 상품 기준 단가에 덮어씀"을 보류하고 되돌렸다고 했는데, `apply_stock()`에는 확정·승인 때 `product.base_unit_price`를 명세서 단가로 다시 넣는 줄이 남아 있습니다. 또 AI 확인 기록에 나온 2,900원/2,650원 테스트는 `test_inspection_flows.py`에서 찾을 수 없습니다. 사장이 2,900원짜리 예외 건을 승인한 다음, 같은 상품이 원래 단가 2,650원으로 들어오면 어떤 상태로 분류됩니까? 그리고 그 동작을 지키는 테스트는 지금 어디에 있습니까? | 발표 PDF 14장 사례 01 / `docs/domain/ai-check-log.md` 66행 / 백엔드 `app/services/reading.py` `apply_stock()` (549행 부근) / `tests/test_inspection_flows.py` | | | |
| 4 | 10장은 배포를 Vercel이라고 했지만, 백엔드 Dockerfile 주석에는 Vercel에 OCR 프로그램을 깔 수 없어서 판독은 별도 워커(`python -m app.worker`)가 맡는다고 되어 있습니다. 배포 환경에서 이 워커가 꺼져 있거나 처음부터 떠 있지 않으면, 이미 올린 명세서는 `판독 중`에서 어떻게 되고 직원은 얼마 뒤에 무엇을 보게 됩니까? `MAX_ATTEMPTS=3`, `STALE_AFTER=10분` 규칙은 이 경우에도 작동합니까? (README는 Dockerfile이 없다고 적고 있는데, 이 점도 함께 설명해 주세요.) | 발표 PDF 10·15장 / 백엔드 `Dockerfile` 주석, `app/worker.py`, `app/services/reading_queue.py` 12·47-48행 / README.md 81행 | | | |
| 5 | 11장은 "테스트 함수 157개", README는 "169 passed, 4 xfailed"입니다. xfail 가운데 하나는 `strict=True, reason="US-03 구현 전"`으로 표시된 `test_us03_number_not_in_ocr_text_is_blank_and_highlighted`입니다. 이 테스트는 9장의 "확신 없는 값은 추측하지 않고 uncertain_fields로 표시"와 같은 약속을 다루고 있습니다. 이 인수 조건은 지금 통과하는 겁니까, 실패하는 겁니까? 그리고 "문장 하나가 테스트 하나가 된다"고 했을 때, 발표에서 "된다"고 말한 기능 중 아직 xfail인 것은 어느 것이라고 세고 있습니까? | 발표 PDF 9·11장 / README.md 112행 / 백엔드 `tests/test_us03_reading.py` 21-22행, 278행, `tests/test_us04_review.py` 20-21행 | | | |

### ② 인수 조건과 테스트

| # | 질문 | 질문 근거 | 우리 답 (2~3문장) | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 6 | 백로그 US-01~US-09의 인수 조건이 모두 `[ ]`로 남아 있는데, tests/ 아래에는 `test_us01`~`test_us07` 파일이 이미 있습니다. 팀은 어떤 기준으로 인수 조건을 "완료"로 판단하나요? 테스트가 통과했는데도 체크하지 않은 이유는 무엇이고, 이 상태라면 발표에서 말하는 "완성된 기능"은 무엇을 근거로 하나요? | `docs/requirements/backlog.md` 83~326행 (체크된 항목이 하나도 없음), 백엔드 `tests/test_us0*.py` | | | |
| 7 | 권한·거절 테스트 대부분이 `status_code >= 400`만 확인합니다. 직원이 승인하려 할 때 403이 나와야 하는 상황에서 500(서버 오류)이나 422(입력 오류)가 나와도 통과하는데, "권한 때문에 거절됐다"는 것과 "다른 이유로 실패했다"는 것을 이 테스트들은 어떻게 구분하나요? | 백엔드 `tests/test_purchase_orders.py` 230·237·246·266~279행, `test_us06_exceptions.py` 188·198·231·247·288행, `test_us04_review.py` 277·296·298행, `test_products.py` 28·42행 | | | |
| 8 | US-03 인수 조건 중 "OCR 글자에 없는 숫자는 빈칸" 테스트와 "LLM 출력이 공통 JSON 모양이 아니면 판독 실패" 테스트가 `xfail(strict=True)`로 표시돼 있습니다. LLM이 지어낸 숫자나 깨진 출력이 지금 실제로 들어오면 재고 흐름의 어디까지 흘러가나요? 그리고 이 두 조건보다 다른 기능을 먼저 구현하기로 한 판단 근거는 무엇인가요? | 백엔드 `tests/test_us03_reading.py` 21~23행 (NOT_IMPLEMENTED 정의), 277~278행, 317~332행 | | | |
| 9 | US-07의 "기록된 이력은 누구도 수정·삭제할 수 없다"를 검증하는 DB 테스트는 실제로 행을 고치고 지운 뒤 `assert before`만 확인합니다. 주석에도 "ORM 레벨 불변성 제약이 없다 — 팀 확인 필요"라고 적혀 있습니다. API에 엔드포인트가 없다는 것(404/405 확인)만으로 이 인수 조건을 충족했다고 볼 수 있는 이유는 무엇인가요? | 백엔드 `tests/test_us07_history.py` 189~210행 (DB 수정·삭제 후 `assert before`), 213~220행 (`status_code in (404, 405)`) | | | |
| 10 | US-03에는 "암호화되지 않은 연결로 올리면 거절" 조건이 있고, US-01·US-06에는 사장님 화면 기준(18px·56px·48px) 조건이 있습니다. 그런데 tests/에서 https·암호화를 확인하는 테스트는 찾지 못했고, 프론트엔드에는 테스트 파일도 package.json의 test 스크립트도 없습니다. 백엔드 테스트 주석이 "화면 테스트 범위"로 넘긴 이 조건들은 지금 누가, 어떤 방법으로 확인하나요? | `docs/requirements/backlog.md` 95·147·245행, 백엔드 `tests/test_us01_us02_orders.py` 11행, `test_us06_exceptions.py` 10행, 프론트 `package.json` (scripts에 test 없음) | | | |

### ③ 못 한 것 (`docs/RUNBOOK.md` '알려진 제한사항' 기준, 2026-12-08 교체)

| # | 질문 | 질문 근거 | 우리 답 (2~3문장) | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 11 | RUNBOOK이 시연 설정으로 안내하는 `OCR_ENGINE=demo STRUCTURER=rule`에서는, 시연 시나리오가 보여 주겠다는 'LLM 품목 후보 최대 3개와 이유', '`uncertain_fields` 확인 필요 강조', 'F-07 LLM 비용·처리 시간'이 화면에 각각 무엇으로 나타납니까? 사전 준비한 `ocr_llm_compare` 명세서 사진을 올렸을 때 청중이 보는 결과가 그 사진에서 나온 것이 아니라는 사실은 어디서 드러납니까? | `docs/RUNBOOK.md` '처음 받아서 실행하기' 32행, '알려진 제한사항' 98행 / 백엔드 `app/services/ocr.py` 15~19행·73~79행 / 미병합 `demo-scenario.md` '사전 준비' 8행, '1. 핵심 흐름' 17행, '3. 보조 기능' 33행 / 발표 PDF 3장, 8~9장 | | | |
| 12 | RUNBOOK에 따르면 백엔드는 시작할 때 없는 테이블만 만들고, 기존 테이블의 열 변경은 따로 반영해야 합니다. 배포 서버가 이미 쓰고 있는 DB에서 모델의 열이 바뀌면 그 뒤 API 요청은 어떻게 실패합니까? 슬라이드 15의 '배포 서버(Vercel) DB 연결 끊김'과 이 스키마 불일치를 무엇으로 구분했으며, 12/7에 '401이 나오니 복구된 것으로 보인다'고 한 판단은 이 경우까지 설명합니까? | `docs/RUNBOOK.md` '알려진 제한사항' 100행 / 백엔드 `app/main.py` 32~33행(`create_all()`) / 발표 PDF 15장 '못 한 것 01' / 미병합 `final-presentation.md` '최신 상태와 다른 점' 32행 | | | |
| 13 | 발표 보충 문서는 프론트 로그인이 '비밀번호+JWT로 전환 완료'라고 합니다. 그런데 RUNBOOK은 UI 로그인이 시드 계정을 고르는 방식이고, 비밀번호는 최초 등록 API로만 정하며 재설정 화면이 없다고 적고 있습니다. 실제 매장에서 직원이 비밀번호를 잊거나 바뀌면 그 사람은 어떤 경로로 다시 들어옵니까? 계정이 사장님(1)·직원(2) 두 개로 고정된 이 화면은 매장이 둘 이상이거나 직원이 여럿일 때 어떻게 동작합니까? | `docs/RUNBOOK.md` '알려진 제한사항' 99행, '자주 나는 문제' 83행, '시드 데이터 넣기' 70행 / 프론트 `src/session.ts` 17~28행 / 미병합 `final-presentation.md` 31행 / 발표 PDF 15장 '못 한 것 04' | | | |

**RUNBOOK 제한사항 중 발표 자료에 없는 것** (6단계 분류할 때 참고)

- 사진·PDF가 시드에 맞춘 가상 명세서로 바뀜(`OCR_ENGINE=demo`): RUNBOOK 98행 / 찾아본 곳: 발표 PDF 3·8·9·10·15장, `final-presentation.md`, `demo-scenario.md`
- 실제 OCR+LLM 시연에는 Tesseract·Poppler, `STRUCTURER=openai`, `OPENAI_API_KEY`가 필요함: RUNBOOK 98행 / 찾아본 곳: 발표 PDF 10장, `demo-scenario.md` '사전 준비'
- 기본 규칙 방식(`rule`)은 시드의 한 줄 품목 형식만 읽음: RUNBOOK 98행 / 찾아본 곳: 발표 PDF 8장, `demo-scenario.md` 8행
- UI 로그인이 시드 계정 선택 방식: RUNBOOK 99행 / 찾아본 곳: 발표 PDF 15장('못 한 것'으로만 적음), `final-presentation.md` 31행('전환 완료'로 적음)
- 비밀번호 재설정 화면 없음, 최초 등록은 API로만: RUNBOOK 99행 / 찾아본 곳: 발표 PDF 전체, `demo-scenario.md`
- 업로드 파일 한도 10MB: RUNBOOK 99행 / 찾아본 곳: 발표 PDF 전체, `demo-scenario.md`
- 없는 테이블만 자동 생성하고 열 변경은 따로 반영해야 함: RUNBOOK 100행 / 찾아본 곳: 발표 PDF 10·15장, `final-presentation.md` 32행

**발표에서 '된다'고 했는데 RUNBOOK에는 제한으로 적힌 것** (시연 리허설에서 먼저 확인)

- 판독 흐름: 발표 PDF 3장 "OCR이 읽고 LLM이 정리", 9장 "공통 JSON으로 정리" ↔ RUNBOOK 32·98행 (demo·rule에서는 사진을 읽지 않고, 규칙은 시드 한 줄 형식만 읽음). 코드는 Vercel에서 demo로 고정 (`ocr.py` 17~19행)
- 프론트 로그인: `final-presentation.md` 31행 "비밀번호+JWT 로그인으로 이미 전환 완료" ↔ RUNBOOK 99행 "시드 계정 선택 방식, 재설정 화면 없음"
- LLM 관련 화면: `demo-scenario.md` 17행(품목 후보·이유·`uncertain_fields`), 33행(F-07 LLM 비용·처리 시간) ↔ RUNBOOK 32·98행 (안내 설정 `STRUCTURER=rule`이라 LLM을 부르지 않음)
- 예외 건 시연: `demo-scenario.md` 24행(발주보다 많은 수량의 명세서), 41행(미리 판독된 검수 건 추가), 7행(상품 2~3개·거래처 몇 곳) ↔ RUNBOOK 69행(시드는 상품 1개·발주 1건·검수 1건), 98행(사진은 항상 발주와 같은 10개짜리 가상 명세서로 바뀜, `ocr.py` 62~71행), 87행(다시 보여 주려면 시드를 다시 넣고 비밀번호도 다시 등록)

**그 밖에 문서에서 찾은 제한사항** (RUNBOOK이 생기기 전에 STACK.md·mvp-scope.md·scaffold-log.md로 찾은 것. 참고)

- Vercel 배포에서는 OCR이 데모(가상 명세서)로 강제되고, 실제 판독용 컨테이너 호스팅은 정해지지 않음: 백엔드 `app/services/ocr.py` 83–88행, `docs/STACK.md` 79행
- 판독(OCR+LLM)이 Vercel 함수 시간 상한 안에 끝나는지 확인하지 않았고 `vercel.json`도 없음: `docs/STACK.md` 73행, `docs/decisions/scaffold-log.md` 132·136행
- 백엔드 사용자 식별이 `X-User-Id` 헤더에 의존하며 로그인 방식 전환은 미정. 발표 보조 문서의 'JWT 전환 완료'와 서로 맞지 않음: `docs/STACK.md` 74행, `scaffold-log.md` 25·33행, 미병합 `final-presentation.md`
- 상태값이 한국어로 저장되며 영문 코드로 바꿀지는 미정: `docs/STACK.md` 75행
- 오류 응답 형식이 맞지 않음(400 공통 형식과 FastAPI 기본 422가 섞임): `docs/STACK.md` 76행
- 판독 실행 방식(비동기·폴링)을 코드로 확인하지 않음: `docs/STACK.md` 77행
- 마스킹이 기기가 아니라 서버에서 이루어지고, 원본 사진이 서버로 전송됨: 백엔드 `app/services/masking.py` 1–9행
- 클라우드 OCR로 바꾸면 가리기 설계를 다시 정해야 함: `docs/STACK.md` 79행, `masking.py` 8–9행
- 입고 달력은 제외됐지만 2장 스크린샷 내비게이션에는 '입고 달력' 메뉴가 보임: `docs/decisions/mvp-scope.md` 38행, 발표 PDF 2장
- 반품·재납품 처리와 공급처 자동 발주 전송 제외: `mvp-scope.md` 35–36행
- 거래처(US-09)가 발주의 `supplier` 문자열과 연결돼 있지 않음: `mvp-scope.md` 27행
- 시작 화면에서 매장이 여러 곳일 때의 처리와 새로고침 뒤 기억 여부가 미정: `mvp-scope.md` 28행
- 첫 데모 흐름에 예외 건 사장 승인을 넣을지 팀 확인이 필요함: `mvp-scope.md` 49행
- backlog 미확정 32개. 발표는 '인수 조건 70개·스토리 8개'인데 backlog 집계는 79개·9개: `docs/requirements/backlog.md` 24–36행, 발표 PDF 11장
- DATA-MODEL.md·API.md의 필수값 '미정'이 실제 구현(`product_code`만 필수)과 다름: `scaffold-log.md` 30·88행
- 백엔드 명세(`docs/api/US-*`)에 "[제안]" 표시가 남아 있고 확정본은 옮기지 않음: `docs/STACK.md` 80행
- 시연 영상 링크가 비어 있음(릴리즈를 만들지 않음): `docs/demo/README.md`

## 2. 개인 질문

> ⓐ = "방금 본 화면이 어느 파일에서 처리되나요?", ⓑ = "본인이 쓴 테스트가 어떤 잘못된 구현을 잡아내나요?" (안내문 6절 꼭 받아야 할 질문을 각자 작업에 맞춤)

### 신은총

| # | 질문 | 질문 근거 | 내 답 | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 1 | 예외 건을 사장님이 승인한 뒤에도 미입고 수량이 남아 있으면 발주를 `입고 대기`로 두도록 정했습니다. 공급처가 남은 수량을 끝내 보내지 않으면(품절, 거래 중단 등) 그 발주는 어떤 상태로 끝나고, 사장님 화면과 남은 수량 계산에는 무엇이 남습니까? 발주를 닫는 대신 계속 열어 두기로 한 이유는 무엇입니까? | 백엔드 `tests/test_demo_scenario.py` 642행 `test_owner_approval_records_history_and_preserves_shortfall`, 728행 `test_redelivery_uses_remaining_quantity` (커밋 1054128), `app/routers/purchase_orders.py` 262행 `create_redelivery`, `app/services/reading.py` 350행 `remaining_quantities` / `logs/daily/2026-11-23-신은총.md` | | | |
| 2 | 12월 1일에 Claude가 제안한 Render/Railway 이전을 "이미 Vercel에 배포돼 있다"는 이유로 버렸습니다. 같은 날 기록에는 판독이 Vercel 시간 상한 안에 끝나는지, 배포 백엔드가 응답하는지 확인하지 않았다고 적었습니다. 지금 코드는 Vercel에서 OCR을 데모로 강제합니다. 그렇다면 시연에서 보이는 Vercel 배포본의 판독 결과는 실제로 무엇을 읽은 결과입니까? 호스팅 담당으로서 이 상태에서 Vercel을 유지한 판단은 어떤 조건에서 틀린 것이 됩니까? | `logs/daily/2026-12-01-신은총.md`, `docs/STACK.md` 46·63·73행 (커밋 87dbfc4) / 백엔드 `app/services/ocr.py` 17~19행·86행, `app/services/reading_queue.py` 18행 / 11-10 기록 "배포 백엔드 명세서 업로드 500 원인 미확인" | | | |
| 3 | 11월 24일 병합에서 백엔드 담당자 구현을 기본으로 두고 본인 기능(uncertain_fields, document_date, 파손 처리, manual_base_quantity, 알림)과 변경 이력 DB 불변 보호를 더했다고 적었습니다. 그런데 테스트와 린트는 돌리지 않았다고 했습니다. 두 구현이 같은 검수 줄 필드나 상태 전이를 건드렸을 때 어느 쪽 동작이 남았는지 무엇으로 판단했습니까? 충돌이 잘못 풀렸다면 사용자는 어느 화면에서 어떤 증상을 처음 보게 됩니까? | `logs/daily/2026-11-24-신은총.md` / 비교: `2026-11-23-신은총.md`, 백엔드 커밋 ab8a582·ebedebb | | | |
| ⓐ | 방금 본 입고 확인 화면에서 직원이 검수 줄 수량을 고치고 확정을 누르면, 그 요청은 프론트의 어느 파일에서 만들어지고 백엔드의 어느 라우터 함수에서 처리됩니까? 발주 상태가 `입고 완료`나 `입고 대기`로 바뀌는 코드는 어디에 있습니까? | 프론트 `src/pages/InspectionReview.tsx`, `src/api/inspections.ts`, `src/api/client.ts`, `src/api/workspace.ts` / 백엔드 `app/routers/inspections.py`, 프론트 `next.config.js` | | | |
| ⓑ | 본인이 쓴 `test_openai_structurer_sends_masked_text_and_records_usage`는 어떤 잘못된 구현을 실패로 잡아냅니까? 반대로 이 테스트를 통과하면서도 개인정보를 OpenAI로 보내는 구현으로는 어떤 것이 있을 수 있습니까? | 백엔드 `tests/test_demo_scenario.py` 945행 (커밋 1054128), 1032행 `test_openai_sdk_structured_response` / `logs/daily/2026-11-17-신은총.md` | | | |

### 김가은

| # | 질문 | 질문 근거 | 내 답 | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 1 | 입고 검수 건의 "담당 직원"은 처음 명세서를 올린 직원으로 정해집니다. 사장님이 먼저 올렸거나 담당 직원이 교대·결근해서 다른 직원이 이어받아야 할 때, 이 규칙으로는 누가 무엇을 할 수 있고 누가 막힙니까? 그리고 조회(GET)는 막지 않고 수정만 막았는데, 그렇게 정한 이유를 멘토 피드백 문장 말고 사용자 입장에서 설명해 주세요. | 백엔드 `app/routers/inspections.py` `_forbidden_unless_assigned`(109~121행), 300~301행, 커밋 `d7d643a`(PR #13) / `docs/domain/ai-check-log.md` 54행, `logs/daily/2026-11-23-김가은.md` | | | |
| 2 | PR #28 충돌을 정리할 때 Claude가 충돌하지 않은 신은총님 기능까지 지웠고, 커밋 전에 `git status`·`git diff`로 발견하셨습니다. 그 삭제가 관련 테스트까지 함께 지워서 pytest가 모두 통과했다면 무엇으로 알아챌 수 있었습니까? 포팅 뒤 xfail 11개 중 7개가 통과했다고 하셨는데, 남은 4개는 무엇이고 왜 아직 실패로 남겨 두었습니까? | `docs/domain/ai-check-log.md` 68~69행, `logs/daily/2026-11-24-김가은.md` / 백엔드 커밋 `cdd618c` | | | |
| 3 | 12/7에 배포 백엔드의 `/auth/login`이 500 대신 401을 돌려주는 것을 보고 "DB 조회가 복구됐다"고 판단하셨습니다. 그 판단이 틀렸다면 발표 시연 중 어느 화면, 어느 요청에서 처음 드러납니까? 이 확인 결과를 적은 PR #183을 폐기하고 팀에도 알리지 않은 채 발표에 들어가면 어떤 일이 생깁니까? | `logs/daily/2026-12-07-김가은.md` (커밋 `394ea5e`), `logs/daily/2026-12-01-김가은.md`, `docs/decisions/scaffold-log.md` 8절 / 백엔드 `app/routers/auth.py` | | | |
| ⓐ | 방금 본 "사장님 예외 승인·반려" 화면에서 승인 버튼을 누르면 프론트의 어느 파일, 어느 함수가 백엔드의 어느 엔드포인트를 호출합니까? 승인 뒤 예외 목록과 변경 이력이 새로 그려지는 부분은 어디입니까? 그 뒤 다른 팀원이 이 파일을 고쳤는데, 지금 본인 코드로 남아 있는 부분은 어디입니까? | 프론트 `src/pages/ExceptionApproval.tsx`(78~135행 부근), `src/api/inspections.ts`, `src/pages/ChangeHistory.tsx`, 커밋 `1884387`(PR #1), 이후 `1b9f5c8`·`7d02a19`·`1cac7ee` | | | |
| ⓑ | 본인이 쓴 `test_metrics_reflect_corrected_unit_price`는 어떤 잘못된 구현을 잡아냅니까? 반대로 같은 커밋에서 직원이 단가·금액을 PATCH로 고칠 수 있게 했는데, 직원이 단가를 발주 단가와 같게 고쳐 "단가 다름" 예외를 피하는 경우를 이 테스트나 본인이 쓴 다른 테스트가 잡아냅니까? 못 잡는다면 어떤 테스트가 있어야 합니까? | 백엔드 `tests/test_demo_scenario.py` 918~931행 (커밋 `b0b44e3`, PR #43), `app/routers/inspections.py` `update_line`·`inspection_metrics`, 234행 `test_staff_corrects_misread_unit_price_before_confirm` | | | |

### 진수화

| # | 질문 | 질문 근거 | 내 답 | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 1 | 판독 대기열에서 `처리 중`인 작업은 10분(`STALE_AFTER`)이 지나면 다른 워커가 다시 가져갑니다. 그런데 앞의 워커가 죽은 게 아니라 Tesseract나 OpenAI 응답을 기다리느라 10분을 넘겼다면, 두 워커가 같은 검수 건을 동시에 판독할 때 검수 건의 줄·알림·`reading_jobs` 행은 각각 어떤 상태로 끝나나요? 그리고 10분과 3회(`MAX_ATTEMPTS`)는 무엇을 근거로 정했나요? | 백엔드 `app/services/reading_queue.py`(`STALE_AFTER`, `MAX_ATTEMPTS`, `claim_next_job`, `process_job`), `app/services/reading.py` `run_reading`, 커밋 c1b2851 (PR #59) | | | |
| 2 | 12-02에 가리기를 "기기 안"이 아니라 "서버, OCR 직후"로 확정했습니다. 10-26 기록에서는 온디바이스 가리기를 근거로 들었는데, 이 방향 전환은 누구와 합의했고 어디에 기록했나요? 또 가리기 규칙은 낱말이 들어 있으면 줄 전체를 지우고 `·`/`\|` 구분자로만 날짜를 살립니다. 품목 이름에 `대표`·`문의`·`주소` 같은 낱말이 들어 있거나, Tesseract가 구분자를 다른 글자로 읽으면 판독 결과는 어떻게 달라지나요? 품목 줄이 빠진 사실을 직원은 어떻게 알게 되나요? | 백엔드 `app/services/masking.py`(`_DROP_LINE_KEYWORDS`, `_SEGMENT_SEPARATOR`, `_date_segments`), 커밋 c592d96 (PR #58), `tests/test_masking.py` / `logs/daily/2026-10-26-shusbox.md` | | | |
| 3 | 품목 후보 점수를 순위값에서 LLM이 직접 준 확신도(0~1)로 바꾸었고, LLM이 "맞는 상품 없음"이라고 하면 글자 유사도 후보로 되돌아가지 않게 했습니다. LLM이 틀린 상품에 0.95를 주면 그 줄은 화면과 확정 단계에서 어떻게 처리되나요? 10-20 기록에서 "불확실 값을 사람 검수로 넘기는 확신도 기준은 정하지 않았다"고 했는데, 그 기준은 지금 어디에 정해져 있나요? | 백엔드 `app/services/structurer.py`(`_clamp_confidence`, `_structurer_name`), 커밋 70f6412 (PR #57), `tests/test_structurer.py` / `logs/daily/2026-10-20-shusbox.md` | | | |
| ⓐ | 방금 본 입고 확인 화면에서 주황색 "확인 필요" 칸과 빨간색 "규칙 검증 실패" 칸이 나왔습니다. 이 판정은 어느 파일의 어느 함수에서 하나요? 강조가 떠도 확정 버튼을 실제로 막을지는 어느 저장소의 어느 파일에서 결정하나요? | 프론트 `src/inspectionChecks.ts`(`checkLine`, `countFlagged`), `src/pages/InspectionReview.tsx`, 커밋 896af21 (PR #4) / `logs/daily/2026-11-23-진수화.md` | | | |
| ⓑ | 본인이 쓴 `test_gives_up_when_worker_keeps_dying`(또는 `test_stale_running_job_is_claimed_again`)는 `reading_queue.py`를 어떻게 잘못 고치면 실패하나요? 구체적인 잘못된 구현 하나를 말해 주세요. 반대로 1번 질문의 "판독이 오래 걸리는데 다른 워커가 다시 가져가는" 경우를 잘못 구현해도 지금 테스트들이 통과해 버리는 경우가 있나요? | 백엔드 `tests/test_reading_queue.py` 173~247행, 커밋 c1b2851 | | | |

### 권기범

| # | 질문 | 질문 근거 | 내 답 | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 1 | 화면은 판독값 네 칸(수량·단위·단가·금액)이 모두 비어 있으면 "직원이 추가한 줄"로 보고, 그 줄에는 "읽지 못했어요" 경고를 띄우지 않습니다. OCR이 명세서 한 줄을 통째로 못 읽으면 직원과 사장님 화면에는 무엇이 보이고, 변경 이력에는 어떻게 남나요? 서버가 줄 출처를 보내지 않는 상황에서 왜 이 판정 방법을 골랐나요? | 프론트 `src/api/inspections.ts:100` `isStaffAddedLine`, `src/inspectionChecks.ts:56-62`, 커밋 `12c51f7`(PR #12) / `logs/daily/2026-12-02-권기범.md` | | | |
| 2 | "일부러 틀린 구현 시험"에서 "다른 매장의 같은 코드까지 거절하는 중복 검사"를 넣었는데 어떤 테스트도 실패하지 않았습니다. 인수 조건에 범위가 없다는 이유로 테스트를 추가하지 않고 팀 질문으로 남겼습니다. 지금 상태에서 다른 매장 두 곳이 같은 상품 코드를 등록하면 무슨 일이 일어나나요? 무엇을 기준으로 테스트를 넣을지 말지 정했나요? 인수 조건 문장인가요, DATA-MODEL.md인가요? | `docs/decisions/first-feature.md` 3절 (커밋 `cce5a45`) / 백엔드 `tests/test_products.py:80` / `docs/DATA-MODEL.md` (커밋 `f15511f`) | | | |
| 3 | 비교 실험에서 표 양식 규칙(rule-table)과 LLM의 수량·단가·금액은 17/17로 같았습니다. 하지만 표 규칙은 그 표본 5종을 보고 만들었고, LLM은 합계가 0/5였습니다. 이 결과만으로 팀이 "LLM을 쓴다/안 쓴다"를 정한다면 어떻게 말하겠습니까? 처음 보는 거래처 양식이 들어오면 두 방식 중 어느 쪽이 어떤 식으로 먼저 깨진다고 보나요? | 백엔드 `tests/fixtures/ocr_llm_compare/table_rule.py`, `run_compare.py`, `README.md` / `docs/domain/ai-check-log.md:78` / `logs/daily/2026-11-24-권기범.md` | | | |
| ⓐ | 방금 본 변경 이력 화면에서, 판독 정확도 숫자와 종류(`kind`)별 타임라인 항목은 각각 어느 파일에서 처리되나요? 이전에 화면에서 하던 정확도 계산은 지금 어디서 하나요? | 프론트 `src/pages/ChangeHistory.tsx`, `src/api/inspections.ts`, 커밋 `12c51f7`에서 지운 `src/readingAccuracy.ts` / `logs/daily/2026-12-02-권기범.md` | | | |
| ⓑ | 본인이 추가한 `test_us08_product_created_in_store2_appears_in_store2_list`와 `test_us08_store1_cannot_view_product_created_in_store2`는 어떤 잘못된 구현을 잡아내나요? 원래 있던 `test_us08_other_store_cannot_view_product`가 같은 오류를 왜 못 잡았는지 함께 설명해 주세요. | 백엔드 `tests/test_products.py:118`, `:336`, `:342` (커밋 `a9961e7`, PR #14) / `docs/decisions/first-feature.md` 3절 | | | |

### 김지운

| # | 질문 | 질문 근거 | 내 답 | 근거 | 자신 있나 |
| --- | --- | --- | --- | --- | --- |
| 1 | `PATCH /products/{id}`를 만들면서 "수정하면 그 뒤에 확정하는 건부터 새 값이 쓰인다"고 적었습니다. 명세서 판독은 끝났고 아직 직원 확인 대기인 검수 건이 있을 때 사장님이 환산값을 10에서 12로 바꾸면, 직원 화면의 숫자와 확정 뒤 재고는 각각 어느 값을 따릅니까? 그리고 본인 테스트는 왜 "상품 쪽 저장까지만" 확인하는 것으로 범위를 정했습니까? | 백엔드 `app/routers/products.py` `update_product` (커밋 76086a6), `tests/test_products.py` `test_us08_updated_conversion_qty_and_price_are_saved`, `app/services/reading.py` 268·564행 | | | |
| 2 | test-writer 에이전트에 "기존 테스트를 지우거나 고치지 않는다, 추가만 한다"는 규칙을 직접 넣었습니다. 그런데 본인이 다시 살린 US-08 매장 2 테스트 2개는 다른 팀원 PR(#28)에서 지워졌습니다. 이 규칙은 누가 어떤 상황에서 작업할 때만 효력이 있습니까? 같은 테스트가 다음에 또 지워지면 팀은 무엇을 보고, 언제 알아차리게 됩니까? | `.claude/agents/test-writer.md` (bd06156) / 백엔드 커밋 1b2e1d9, a9961e7 | | | |
| 3 | `CLAUDE.md`는 본인이 썼고 거기에는 "인수 조건은 사람이 쓴다"가 아직 남아 있습니다. 미팅 2 때는 Claude가 거절했는데도 인수 조건 초안을 쓰게 했습니다. 그렇게 반영한 backlog 인수 조건 가운데 하나가 미팅 내용과 다르게 적혔다면 어느 단계에서 걸러졌어야 합니까? 본인은 실제로 무엇을 대조해서 "검증했다"고 판단했습니까? | `docs/requirements/backlog.md`, `docs/interview/client-meeting-2.md` (4de3f71, d890e26), `logs/daily/2026-11-17-김지운.md`, `CLAUDE.md` (cb9e76c, 8312ec9) | | | |
| ⓐ | 방금 본 상품 목록·등록 화면(US-08)에서 이미 있는 코드 P-0123으로 저장을 누르면 상품 코드 칸 아래에 오류 문구가 뜹니다. 버튼을 누른 순간부터 그 문구가 뜨기까지 프론트와 백엔드에서 어느 파일들을 거칩니까? Vite에서 Next.js로 바뀐 뒤 이 화면의 진입점은 어느 파일입니까? | `document` 커밋 1bc6f6a, 57c29b7 / 프론트 커밋 928aa76 / `logs/daily/2026-11-10-김지운.md` | | | |
| ⓑ | 본인이 쓴 `test_us08_other_store_cannot_update_product`는 어떤 잘못된 구현을 잡아냅니까? 이 테스트는 응답이 400 이상인지만 확인합니다. 그렇다면 틀렸는데도 이 테스트를 통과하는 구현으로는 무엇이 있습니까? | 백엔드 `tests/test_products.py` `test_us08_other_store_cannot_update_product`, `ProductApi.update_rejected` (커밋 76086a6) | | | |

## 3. 못 답한 것 분류

| 질문 | 분류 | 처리 |
| --- | --- | --- |
| | 지금 찾으면 됨 / 보완 가능 / 못 고침 | |

## 4. 발표에서 먼저 말할 것

(위에서 '못 고침'으로 분류한 것)
-
