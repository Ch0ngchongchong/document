# 기술 스택 결정 기록

> **저장 위치:** `docs/STACK.md`

> **결정은 팀이 합니다.** Claude는 후보 2안을 비교해 줄 뿐입니다. "AI가 추천해서"는 이유가 아닙니다. **우리 팀 경험·기간·핵심 기능**으로 씁니다.
> 확인하지 못한 버전이나 실행 명령은 추측하지 말고 `확인 필요`로 씁니다. `>`로 시작하는 안내 문장은 지워도 됩니다.

- 결정일: 2026-10-27
- 근거: stack-inputs.md(팀 경험·조건), mvp-scope.md, backlog.md(필수 스토리)

## 우리 팀 상황
> 지난 시간에 쓴 `docs/decisions/stack-inputs.md`에서 요약해 옮깁니다. 새로 쓰지 않습니다.

| 항목 | 내용 |
| --- | --- |
| 서비스 | **딱 재고** — 거래명세서 사진·PDF를 OCR+LLM으로 읽어 상품명·수량·단가를 표로 정리하고 발주 내용과 다른 줄을 표시해, 직원이 대조·확정하고 필요하면 사장님 승인을 거쳐 재고에 반영하는 카페 대상 입고 확인 서비스 (proposal/draft.md) |
| 핵심 기능 (필수 스토리 기준) | US-02 발주 작성·승인·전달(F-02), US-03 거래명세서 업로드·판독(F-03, LLM), US-04 발주·납품 대조 및 확정(F-04) — mvp-scope.md 첫 데모 흐름 기준 |
| 팀이 **직접 써 본** 언어·도구 (이름만 들어 본 것은 제외) | Spring Boot(신은총·김지운), React(김가은·진수화·권기범), TypeScript(권기범), FastAPI(김지운), Java(권기범) — stack-inputs.md 팀원별 경험 |
| 개발 기간 | 미정 (stack-inputs.md에 아직 기록되지 않음. 첫 데모는 3주차로만 확인됨) |
| 화면 (웹 / 모바일, 반응형 여부) | 확인 필요 — client-meeting-1.md 질문 13 "추가 확인"으로 남음. [가정]은 명세서 촬영·검수는 모바일, 사장님 검토는 태블릿·PC (평균 연령대 약 47세 고려, 피드백 12) |
| 시연 방식 (로컬 / 외부 접속) | 미정 (stack-inputs.md에 아직 기록되지 않음) |
| 제약 (비용, 설치 권한, 외부 서비스) | 미정 (stack-inputs.md에 아직 기록되지 않음) |

## 후보 2안 비교
> 팀 경험(stack-inputs.md)을 기준으로 Claude가 비교한 2안입니다. 최종 선택은 팀이 합니다.

| 비교 항목 | A안: React + Spring Boot | B안: React + FastAPI |
| --- | --- | --- |
| 프론트엔드 | React (김가은·진수화·권기범 직접 경험) | React (동일) |
| 백엔드 | Spring Boot / Java (신은총·김지운 직접 경험) | FastAPI / Python (김지운만 직접 경험) |
| DB | 확인 필요 — 팀 중 DB를 직접 써 봤다고 적은 사람 없음 | PostgreSQL (결정, 팀 직접 사용 경험은 확인 필요) |
| UI 도구 | 확인 필요 (stack-inputs.md에 UI 도구 경험 항목 없음) | Figma (결정) |
| 새로 배워야 할 것 | DB 설계, Java에서 OCR·LLM API 호출 방식 | FastAPI 비동기 구조를 신은총·김가은·진수화·권기범 4명이 새로 배워야 함 |
| 화면·서버 연결에서 어려울 곳 | React ↔ Spring Boot 인증·CORS 설정, 명세서 이미지 업로드 처리 | React ↔ FastAPI 업로드→판독 비동기 처리(client-meeting-1 피드백 11), 업로드 처리 |
| 테스트·실행 재현 | JUnit 등 Java 테스트 환경 — 신은총·김지운 경험 있음 | pytest 등 Python 테스트 환경 — 김지운만 경험 있음 |
| 비용·무료 한도 (확인한 것 / 확인 필요) | 확인 필요 (stack-inputs.md 비용 제약 미기록) | 확인 필요 (동일) |

## 최종 선택

- 선택한 안: B안
- 프론트엔드: React (Next.js 16 기반, `frontend/package.json` 기준: next ^16.4.6, react ^19.3.1, swr ^2.5.1)
- 백엔드: FastAPI
- DB: PostgreSQL
- UI 도구: Figma
- 테스트 방식: 로컬 `.venv` 가상환경에서 실행 (구체적 테스트 프레임워크는 미정)
- 시연·배포 환경: 프론트엔드·백엔드 모두 Vercel (백엔드 `chongchongchongchong.vercel.app`, 현재 상태는 아래 참고)

## 선택 이유 (팀 경험·기간·핵심 기능으로)
1. Python(FastAPI)이 해외에서 널리 쓰여 참고할 자료와 레퍼런스가 많다
2. 코드 가독성이 좋아 팀원 간 공유·협업이 쉽다
3. OCR·LLM 연동(F-03 판독)에 쓸 라이브러리와 예제가 Python 쪽에 많아 핵심 기능 구현이 더 쉽다

## 선택하지 않은 안과 이유
- A안(React + Spring Boot): 위 세 가지 기준(해외 사용 빈도, 가독성, LLM 연동 편의성)에서 B안보다 불리하다고 판단해 선택하지 않았다

## LLM 연결
> 우리 서비스에서 LLM이 맡는 일(초안·요약·분류·설명)을 어느 스택에서 호출하는지, 상태를 바꾸는 최종 결정은 어디서 하는지 한 줄로 씁니다.
- FastAPI 백엔드가 OCR 판독 결과·발주 내용·상품 목록을 LLM에 보내 공통 JSON 정리와 품목 후보 매칭을 받는다 (03-rules-states-llm.md 3-4 L1). 재고 반영 여부는 LLM이 정하지 않고, 직원 확정(일반 건) 또는 사장님 승인(예외 건) 뒤 FastAPI가 시스템 규칙으로 반영한다 (R3, 3-2).

## 예상 어려움과 대응
| 어려움 | 대응 |
| --- | --- |
| Vercel은 서버리스 환경이라 실행 시간 제한이 있어, OCR+LLM 판독처럼 시간이 걸리는 작업이 시간 초과로 실패할 수 있다 | 판독처럼 오래 걸리는 작업은 별도 큐·워커로 분리하거나, 실행 시간 제한이 없는 호스팅(예: Railway, Render)을 함께 검토한다 |
| React ↔ FastAPI 사이 업로드 → 판독 비동기 처리 구조가 처음이다 (client-meeting-1 피드백 11) | 첫 데모 범위에서는 단순 폴링(polling) 방식으로 먼저 동작시키고, 필요하면 이후에 큐·웹소켓으로 바꾼다 |
| 온디바이스 마스킹(직원 기기 안에서 거래처 담당자 정보 가리기)의 구현 방식이 아직 정해지지 않았다 (03-rules-states-llm.md 3-4) | 뼈대 단계에서는 서버 쪽에서 임시로 마스킹 처리하고, 실제 기기 내 구현 방식은 이후 비교해 정한다 |

## 현재 상태와 결정 (2026-12-01 정정)

> 2026-12-01 앞서 쓴 "결정" 표는 백엔드 코드와 `backend/docs/api/`를 보지 않고 쓴 것이라 틀린 부분이 있었습니다. 아래는 코드·배포 설정으로 확인한 상태입니다.

| 항목 | 현재 상태 (근거) | 남은 일 | 담당 |
| --- | --- | --- | --- |
| 백엔드 호스팅 | **이미 Vercel에 배포됨.** `frontend/next.config.js`가 `/api/*`를 `https://chongchongchongchong.vercel.app`으로 넘김 | 판독(OCR+LLM)이 Vercel 함수 시간 상한 안에 끝나는지 확인. 상한은 Hobby 300초, Pro 기본 300초·최대 800초 (Vercel 문서 확인) | 신은총 |
| 로그인·사용자 식별 | 현재 구현은 `X-User-Id` 헤더 (`backend/app/routers/products.py`, `app/models/user.py`) | 실배포 전 로그인 방식 전환 여부 | 팀 (미정) |
| 상태값 저장 형식 | 현재 API는 한국어 값 사용 (예: `GET /inspections?status=업로드 대기`, `backend/docs/api/US-03-04`) | 영문 코드 전환 여부 | 팀 (미정) |
| 오류 응답 형식 | 필수값 빈칸은 `400 REQUIRED_FIELD_MISSING`(공통 형식), 그 밖의 검증 오류는 FastAPI 기본 `422` (`backend/app/main.py`) | 422까지 공통 형식으로 맞출지 | 개발자1 (미정) |
| 판독 실행 방식 | `POST /inspections/{id}/document` 뒤 `판독 중` 상태, 화면이 폴링 (명세서 문서 기준). 실제 구현 방식은 코드 확인 필요 | 확인 후 기록 | 김지운 |
| 테스트 | pytest, `backend/tests/`에 US-01·03·04·05·08 등 테스트 파일 있음 | 실행 명령과 DB 설정을 README에 기록 | 김지운 |
| OCR 엔진 | **2026-12-02 결정: 서버의 Tesseract(한국어·영어) + PDF는 Poppler.** 백엔드 `OCR_ENGINE` 기본값을 `demo`(가상 명세서)에서 `local`로 바꿈 (`backend/app/services/ocr.py`). 이유: ① 원본 사진을 외부로 보내지 않아 '가린 글자만 LLM에 보낸다'는 설계를 지킨다 ② 사용료·API 키가 없다 ③ 비교 실험(이슈 #31·#33)을 이 엔진으로 했다 | Vercel에는 Tesseract를 설치할 수 없어 사진·PDF 판독이 실패함 → 백엔드 `Dockerfile` 이미지를 컨테이너 호스팅(Railway·Render 등)에 올릴지, Vercel에서는 `OCR_ENGINE=demo`로 데모만 돌릴지 정하기. 실제 사진 정확도가 목표에 못 미치면 클라우드 OCR(예: CLOVA OCR)을 다시 검토 (원본이 외부로 나가므로 가리기 설계도 다시 정해야 함) | 신은총(호스팅), 팀 |
| 명세 문서 위치 | `backend/docs/api/US-01~US-08` 명세 (각 파일 "[제안]" 표시 있음) | PM이 확정된 항목만 `docs/API.md`에 옮김 | PM |

- 제품 쪽 임시 결정(R7·R8·재고 단위 등)은 `docs/interview/client-meeting-2.md` 4절에 있습니다.

## 의견이 갈렸다면
> 갈린 의견과, 어떤 정보가 부족했는지를 씁니다. 중요한 불확실성이 남았다면 **임시 선택과 확인 조건**을 남깁니다.
- 없음
