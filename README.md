# 딱 재고

카페 매장에서 **거래명세서 사진·PDF를 올리면 품목·수량·단가를 읽고, 발주 내용과 대조**해 다른 줄을 보여 주고, 직원이 확인·확정하면 재고에 반영하는 **입고 확인 서비스**입니다. 사장님은 발주를 작성·승인하고 예외 건을 승인합니다.

이 저장소는 **문서 저장소**입니다. 조사, 요구사항(스토리·인수 조건), 결정 기록, 클라이언트 미팅 기록을 담습니다. **코드는 아래 "코드 저장소"의 별도 저장소에 있습니다.**

## 처음 읽는 분을 위한 안내

**한눈에 보기 (2026-12-02 기준)**

- **사용자**: 매장 직원(명세서 올리기·대조·확정), 매장 사장님(발주 작성·승인, 예외 건 승인·반려)
- **범위**: MVP 스토리 8개 (US-01~US-08), 기능 F-01~F-07. 포함·제외와 이유는 [mvp-scope.md](docs/decisions/mvp-scope.md)
- **기간**: 8주, 첫 데모 3주차. 데모 흐름은 [user-flows.md](docs/requirements/user-flows.md)
- **만들 것과 안 만들 것**: 인수 조건은 [backlog.md](docs/requirements/backlog.md), 제외 항목(POS 연동, 자동 발주 전송 등)은 [mvp-scope.md](docs/decisions/mvp-scope.md)

**읽는 순서**

| 순서 | 파일 | 여기서 알 수 있는 것 |
| --- | --- | --- |
| 1 | [docs/PRD.md](docs/PRD.md) | 무엇을, 왜 만드는지 (기능 F-01~F-07) |
| 2 | [docs/requirements/user-flows.md](docs/requirements/user-flows.md) | 첫 데모에서 보여 줄 흐름 |
| 3 | [docs/requirements/backlog.md](docs/requirements/backlog.md) | 스토리 8개와 인수 조건 (테스트의 입력) |
| 4 | [docs/decisions/mvp-scope.md](docs/decisions/mvp-scope.md) | 포함·제외 항목과 제외한 이유 |
| 5 | [docs/API.md](docs/API.md) | 화면과 서버가 주고받는 약속 |
| 6 | [docs/DATA-MODEL.md](docs/DATA-MODEL.md) | 데이터 구조와 상태값 |
| 7 | [docs/domain/03-rules-states-llm.md](docs/domain/03-rules-states-llm.md) | 규칙 R1~R10, 상태 전이, LLM이 맡는 일 |
| 8 | [docs/STACK.md](docs/STACK.md) | 기술 스택과 고른 이유, 안 고른 이유 |
| 9 | [docs/decisions/scaffold-log.md](docs/decisions/scaffold-log.md) | 실제로 돌려 본 명령과 막힌 곳 |

**용어**

| 용어 | 뜻 |
| --- | --- |
| 거래명세서 | 공급처가 물건과 함께 주는 명세서. 품목·수량·단가가 적혀 있음 |
| 발주 | 사장님이 공급처에 주문한 내용. 입고 때 명세서와 비교하는 기준 |
| 판독 | 명세서 사진·PDF에서 글자를 읽어 표로 정리하는 일 (OCR + LLM) |
| 입고 검수 건 | 명세서 한 장에 대한 확인 단위. 상태가 바뀌며 진행됨 |
| 일반 건 / 예외 건 | 발주와 모두 같으면 일반 건(직원이 확정), 다르면 예외 건(사장님 승인) |
| 인수 조건 | "이 문장이 맞으면 완성"이라고 정한 기준 문장 |

**코드 저장소**

| 영역 | 저장소 | 여기서 볼 것 |
| --- | --- | --- |
| 백엔드 (FastAPI, PostgreSQL) | [Ch0ngchongchong/chongchongchongchong](https://github.com/Ch0ngchongchong/chongchongchongchong) | `app/` 서버 코드, `tests/` 테스트, `docs/api/` 엔드포인트 명세 |
| 프론트엔드 (Next.js) | [Ch0ngchongchong/frontend](https://github.com/Ch0ngchongchong/frontend) | `pages/`, `src/` 화면 코드, README의 실행 방법 |

## 실행 방법

> 아래 명령은 [scaffold-log.md](docs/decisions/scaffold-log.md) 3절(2026-11-03)과 8절(2026-12-01)에서 **실제로 돌려 본 것**입니다. 확인하지 않은 부분은 "확인 필요"로 표시합니다.

**공통 준비**

- Git, Python 3.12 이상 (백엔드 `pyproject.toml`의 `requires-python`), Node.js (버전 확인 필요)
- Docker Desktop은 **Docker 방식으로 DB를 띄울 때만** 필요합니다.
- 환경 변수는 **이름만** 씁니다. 값은 각자 `.env`에 넣고 커밋하지 않습니다.
  - `DATABASE_URL`: 개발용 DB 주소. 형식 `postgresql+psycopg://사용자:비밀번호@localhost:포트/DB이름`
  - `TEST_DATABASE_URL`: 테스트 전용 DB 주소. 개발용과 **다른 DB**여야 합니다 (`tests/conftest.py`)
  - `JWT_SECRET`: 로그인 토큰 서명용 임의 문자열 (로그인 기능 이후 필요, 2026-11-24 기준)

**1단계: DB 준비 (둘 중 하나 선택)**

| 방식 | 언제 쓰나 | 상태 |
| --- | --- | --- |
| **로컬**: Mac에 Postgres 직접 설치 | Docker를 쓰지 않을 때 | 확인 필요. 설치 방법을 아직 돌려 보지 않았습니다 |
| **Docker**: Postgres만 컨테이너로 실행 | 설치 없이 바로 쓸 때 | 확인됨 (2026-12-01) |

Docker로 DB 띄우기 (`<비밀번호>`는 직접 정한 값으로 바꿉니다):

```sh
docker run -d -e POSTGRES_PASSWORD=<비밀번호> -e POSTGRES_DB=ddakjaego -p 5432:5432 postgres:16
```

- 5432 포트가 이미 쓰이면 `-p 5433:5432`로 바꾸고, `DATABASE_URL`의 포트도 5433으로 맞춥니다. (2026-12-01에 이렇게 했습니다)
- 테스트용 DB는 한 번만 만듭니다. `<컨테이너ID>`는 `docker ps`로 확인합니다:

```sh
docker exec <컨테이너ID> psql -U postgres -c "CREATE DATABASE ddakjaego_test;"
```

- **앱 자체는 Docker로 실행하지 않습니다.** 저장소에 `Dockerfile`이 없어서, Docker는 DB만 담당합니다. 백엔드와 프론트는 Mac에서 직접 실행합니다.

**2단계: 백엔드 실행 (로컬·Docker 공통, 백엔드 저장소 루트에서)**

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
DATABASE_URL=<DATABASE_URL> uvicorn app.main:app --reload
```

- 확인: 브라우저에서 `http://127.0.0.1:8000/docs`가 열리면 성공 (2026-11-03 확인)

**3단계: 프론트 실행 (프론트 저장소 루트에서)**

```sh
npm install
npm run dev
```

- 확인: `http://localhost:3000` (프론트 README 기준, 확인 필요)
- `npm install`에서 `EACCES` 권한 오류가 나면 쓰기 가능한 다른 캐시 폴더를 지정합니다. 예: `npm install --cache ~/npm-cache-ddakjaego` (2026-11-03 확인)
- **주의**: 프론트는 `/api` 요청을 배포 백엔드(`chongchongchongchong.vercel.app`)로 보냅니다. 로컬 백엔드에 연결하려면 프론트의 `next.config.js` rewrite 대상을 바꿔야 합니다 (확인 필요). 배포 백엔드는 2026-12-01 기준 DB 조회 요청이 모두 500으로 응답했습니다.

**4단계: 테스트와 린트 (백엔드 저장소 루트에서)**

```sh
source .venv/bin/activate
DATABASE_URL=<DATABASE_URL> TEST_DATABASE_URL=<TEST_DATABASE_URL> JWT_SECRET=<임의 값> pytest -q
```

- 결과 (2026-12-01): **169 passed, 4 xfailed**
- 백엔드 린트 `ruff check .`은 **오류 6개**로 실패합니다 (한글 테스트 함수 이름과 N802 규칙 충돌, 2026-11-03 확인). 해결 방법은 팀이 정하지 않았습니다.
- 프론트 `npm run lint`와 `npm run build`는 통과했습니다 (2026-11-03 확인).

**문제 해결**

| 증상 | 해결 |
| --- | --- |
| `npm install`에서 `EACCES` | `--cache`로 다른 폴더 지정 (위 3단계) |
| Docker 실행 시 포트 충돌 | `-p 5433:5432`로 바꾸고 URL 포트도 맞춤 |
| 프론트 화면에서 데이터가 안 나옴 | 배포 백엔드 상태 확인, 또는 로컬 백엔드 연결로 바꿈 |

## 팀

| 항목 | 내용 |
| --- | --- |
| 팀명 | 총총총 |
| 배정받은 큰 도메인 | 소상공인, 이커머스 운영 최적화 서비스 |
| 세부 주제 (한 줄) | `카페 소상공인이 거래명세서·판매·재고 데이터를 관리하고, AI 수요 예측을 바탕으로 적절한 발주 시점과 수량을 결정하도록 돕는 서비스` — 4단계에서 확정한 뒤 씁니다 |
| 팀원과 역할 | [docs/team/roles.md](docs/team/roles.md) |

## 세부 주제 필수 조건

| 조건 | 우리 주제에서는 | 자세히 |
| --- | --- | --- |
| LLM이 서비스 기능 안에서 쓰인다 | (예: 고객 문의를 읽고 답변 초안을 만들어 CS 담당이 고쳐 보낸다) | [03-rules-states-llm.md](docs/domain/03-rules-states-llm.md#3-4-llm이-들어갈-자리) |
| 핵심 대상에 상태 전이가 있다 | (예: 결제완료 → 상품준비중 → 배송지시 → 배송중 → 배송완료, 취소·반품 분기) | [03-rules-states-llm.md](docs/domain/03-rules-states-llm.md#3-2-핵심-대상과-상태-전이) |

## 문서 지도

| 단계 | 파일 | 하는 일 | 상태 |
| --- | --- | --- | --- |
| 0 | [docs/team/roles.md](docs/team/roles.md) | 팀 구성, 역할, 교대 계획 | ☑ |
| 0 | [docs/domain/README.md](docs/domain/README.md) | 조사 관점, 태그 규칙, 파일 규칙, 찾아볼 곳 | 읽기만 |
| 1 | [docs/domain/01-first-look-glossary.md](docs/domain/01-first-look-glossary.md) | 첫인상, 용어 사전, 검색어 | ☑ |
| 2 | [docs/domain/02-people-flow-benchmark.md](docs/domain/02-people-flow-benchmark.md) | 사람, 현재 흐름, 데이터, 기존 서비스, 논문 | ☑ |
| 3 | [docs/domain/03-rules-states-llm.md](docs/domain/03-rules-states-llm.md) | 규칙, 상태 전이, LLM 자리, 법령·통계 | ☑ |
| - | [docs/domain/cards/](docs/domain/cards/) | 논문·자료 근거 카드 (카드마다 파일 하나) | ☑ |
| - | [docs/domain/ai-check-log.md](docs/domain/ai-check-log.md) | AI에게 물어본 것과 확인 결과 | ☑ |
| 4 | [docs/decisions/topic-selection.md](docs/decisions/topic-selection.md) | 필수 조건 확인, 후보 평가, 주제 확정 | ☑ |
| 5 | [docs/interview/mvp-assumptions-questions.md](docs/interview/mvp-assumptions-questions.md) | MVP 가설, 기능 목록, 가정·위험, 질문지, 미팅 준비 | ☑ |
| 6 | [docs/proposal/README.md](docs/proposal/README.md) | **클라이언트에게 보내는 프로젝트 제안서** (Claude 초안 → 팀 확인 → Word 양식, 완성본 docx·PDF) | ☑ |
| - | `logs/pre-[GitHub 아이디].md` | 개인 회고 (사람마다 파일 하나) | ☐ |
| 2-1 | [docs/requirements/user-flows.md](docs/requirements/user-flows.md) | 첫 데모에서 보여줄 핵심 사용자 흐름 (상태 4개 이상) | ☐ |
| 2-1 | [docs/requirements/backlog.md](docs/requirements/backlog.md) | 스토리와 인수 조건, 필수/선택 | ☐ |
| 2-1 | [docs/decisions/mvp-scope.md](docs/decisions/mvp-scope.md) | MVP 포함·제외(이유), 제안서(v2)와 다른 점 | ☐ |
| 2-1 | [docs/decisions/stack-inputs.md](docs/decisions/stack-inputs.md) | 기술 스택을 정하기 전 우리 팀 경험·조건 정리 | ☐ |
| 2-1 | [docs/team/working-agreement.md](docs/team/working-agreement.md) | 팀 작업 규칙 | ☐ |
| 2-1 | [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/) | 스토리·버그 이슈 양식 | ☐ |
| 2-2 | [docs/STACK.md](docs/STACK.md) | 기술 스택 결정과 이유 | ☐ |
| 2-2 | [docs/PRD.md](docs/PRD.md) | 정한 문서를 모은 PRD v0.1과 대조 기록 | ☐ |
| 2-2 | [CLAUDE.md](CLAUDE.md) | Claude가 매 세션 읽는 팀 지침 | ☐ |
| 2-2 | [.claude/settings.json](.claude/settings.json) | 허용·확인·차단 권한 | ☐ |
| 2-2 | [docs/decisions/permissions.md](docs/decisions/permissions.md) | 권한 규칙의 이유와 시험 결과 | ☐ |
| 2-2 | [docs/team/claude-rules.md](docs/team/claude-rules.md) | 팀 규칙 합의 기록 | ☐ |
| 2-2 | [.claude/agents/](.claude/agents/) | stack-advisor, prd-writer | ☐ |
| 2-2 | [docs/decisions/scaffold-log.md](docs/decisions/scaffold-log.md) | 뼈대 계획·실행 결과·막힌 지점 | ☐ |
| 3-1 | [docs/decisions/prd-review.md](docs/decisions/prd-review.md) | PRD 검토 지적과 팀 판단 | ☐ |
| 3-1 | [docs/DATA-MODEL.md](docs/DATA-MODEL.md) | 데이터 구조·상태값·시드 데이터 | ☐ |
| 3-1 | [docs/DESIGN.md](docs/DESIGN.md) | UI 디자인 방향·토큰·화면 목록 | ☐ |
| 3-1 | [docs/CODE-STYLE.md](docs/CODE-STYLE.md) | 팀 코딩 스타일 | ☐ |
| 3-1 | [.mcp.json](.mcp.json) | 팀이 고른 MCP 서버 설정 (키 없음). **MCP를 고른 팀만** | ☐ |
| 3-1 | [docs/decisions/mcp-use.md](docs/decisions/mcp-use.md) | MCP를 고른 이유(또는 고르지 않은 이유), 설치, 연결 확인, 사용 기록 | ☐ |
| 3-1 | [docs/decisions/first-feature.md](docs/decisions/first-feature.md) | 우리가 고른 첫 기능과 범위, 실행 확인 | ☐ |
| 3-1 | [docs/API.md](docs/API.md) | 화면·서버가 주고받는 약속 (기능 1항목) | ☐ |
| 3-1 | [.claude/agents/](.claude/agents/) | prd-reviewer | ☐ |

> 단계가 끝나면 상태 칸을 ☑로 바꾸고 PR로 올립니다.

## 발표 자료
- [시연 영상](https://github.com/Ch0ngchongchong/document/releases/download/v1.0/demo.mp4) — 아직 릴리즈를 안 만들어서 깨진 링크임, 영상 올린 뒤 실제 릴리즈 주소로 바꿀 것
- [슬라이드](docs/demo/presentation.pdf)

## 작업 규칙

- 첫 커밋 이후에는 main에 바로 커밋하지 않습니다. 모든 변경은 브랜치를 만들고 PR로 올린 뒤, 팀원 1명 이상이 승인하면 병합합니다.
- 표가 있는 단계 파일(01~03, topic-selection 등)은 **블록마다 정리 담당 1명**이 고칩니다. 다른 사람은 근거 카드를 쓰거나 PR에 댓글을 남깁니다. 여러 명이 같은 파일을 동시에 고치면 충돌이 납니다.
- 근거 카드와 개인 회고는 사람마다 파일이 달라 동시에 써도 충돌하지 않습니다.
