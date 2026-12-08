# 실행·복구 절차

딱 재고를 처음 실행하거나 데모를 준비할 때 사용합니다. 기본 절차는 로컬 PostgreSQL, 백엔드, 프론트를 연결하고 가상 명세서로 입고를 확정하는 흐름입니다.

## 처음 받아서 실행하기

1. **코드와 PostgreSQL 준비.** Git, Python 3.12 이상, Node.js 24 이상, `openssl`을 준비합니다. Docker로 DB를 띄우는 경우 Docker Desktop을 실행합니다. 아래 명령으로 같은 상위 폴더에 두 저장소를 받습니다.

   ```sh
   git clone https://github.com/Ch0ngchongchong/chongchongchongchong.git backend
   git clone https://github.com/Ch0ngchongchong/frontend.git frontend

   export DEMO_DB_PASSWORD="$(openssl rand -hex 16)"
   docker run -d --name ddakjaego-demo-db \
     -e POSTGRES_PASSWORD="$DEMO_DB_PASSWORD" -e POSTGRES_DB=ddakjaego_demo \
     -p 127.0.0.1:5432:5432 postgres:16
   docker exec ddakjaego-demo-db pg_isready -h 127.0.0.1 -U postgres -d ddakjaego_demo
   ```

   `accepting connections`가 표시될 때까지 마지막 줄을 다시 실행합니다. 기존 로컬 PostgreSQL을 사용하는 경우에는 데모 전용 DB를 만들고 아래 `DATABASE_URL`을 그 접속 주소로 설정합니다. 기존 Docker 컨테이너를 다시 쓰려면 `docker start ddakjaego-demo-db`로 시작하고 생성할 때 사용한 DB 비밀번호를 사용합니다.

2. **백엔드 실행.** 같은 터미널에서 가상환경을 만들고 환경변수를 설정합니다. 첫 데모라면 서버를 띄우기 전에 아래 [시드 데이터 넣기](#시드-데이터-넣기)의 명령으로 데모 DB를 준비합니다.

   ```sh
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -e '.[dev]'

   export DATABASE_URL="postgresql+psycopg://postgres:${DEMO_DB_PASSWORD}@127.0.0.1:5432/ddakjaego_demo"
   export JWT_SECRET="$(openssl rand -hex 32)"
   export OCR_ENGINE=demo STRUCTURER=rule READING_WORKER=inline
   ```

   시드를 넣은 뒤 `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000`을 실행합니다. [API 문서](http://127.0.0.1:8000/docs)가 열리면 다음 단계로 갑니다.

3. **프론트 실행.** 새 터미널에서 `frontend/next.config.js`의 `/api/:path*` rewrite 대상(`destination`)을 `'http://127.0.0.1:8000/:path*'`로 바꿉니다. 이 설정은 로컬에서 사용합니다. 프론트를 띄운 뒤 [로그인 화면](http://127.0.0.1:3000/login)을 엽니다.

   ```sh
   cd frontend
   npm ci
   npm run dev -- --hostname 127.0.0.1
   ```

## 필요한 환경변수

| 이름 | 무엇 | 예시값 |
| --- | --- | --- |
| `DEMO_DB_PASSWORD` | 위 로컬 Docker 명령에서 사용하는 데모 DB 비밀번호 | `openssl rand -hex 16`으로 생성 |
| `DATABASE_URL` | 백엔드·시드·별도 워커가 접속할 PostgreSQL 주소 (필수) | `postgresql+psycopg://postgres:<데모-DB-비밀번호>@127.0.0.1:5432/ddakjaego_demo` |
| `JWT_SECRET` | 로그인 토큰 서명 키 (로그인에 필수) | `openssl rand -hex 32`로 생성 |
| `OCR_ENGINE` | 가상 명세서 데모 모드 또는 설치된 Tesseract로 실제 판독 | `demo` / `local` |
| `STRUCTURER` | 규칙으로 정리하거나 OpenAI를 호출 | `rule` / `openai` |
| `OPENAI_API_KEY` | `STRUCTURER=openai`에서 사용할 키 | `<발급받은-키>` |
| `OPENAI_MODEL` | OpenAI 모델 선택 (선택) | `gpt-4o-mini` (기본값) |
| `READING_WORKER` | API 서버 안에서 판독하거나 별도 워커에 맡김 | `inline` (기본값) / `external` |
| `TEST_DATABASE_URL` | `pytest`가 사용할 별도 테스트 DB 주소 | `postgresql+psycopg://postgres:<테스트-DB-비밀번호>@127.0.0.1:5432/ddakjaego_test` |

키와 비밀번호는 로컬 환경에만 보관합니다. 서버를 다시 시작해도 기존 토큰을 쓰려면 같은 `JWT_SECRET`을 유지합니다. 통합 테스트는 테이블을 초기화하므로 데모 DB와 별도 DB를 사용합니다.

## 시드 데이터 넣기

1. 백엔드 가상환경이 활성화된 터미널에서 `DATABASE_URL`이 **데모 전용 DB**를 가리키는지 확인합니다. 시드 스크립트는 그 DB의 앱 테이블과 데이터를 삭제하고 다시 만듭니다. 데모를 초기화할 때는 백엔드와 워커를 먼저 중지합니다.

   ```sh
   python -m scripts.seed_demo
   ```

2. `시드 완료` 메시지의 발주·검수 ID를 확인합니다. 매장 1의 사장님(ID `1`)과 직원(ID `2`), 상품 `P-0123`(서울우유 1000ml), `입고 대기` 발주 1건, `업로드 대기` 검수 1건이 생성됩니다. 초기 재고는 0개입니다.
3. 백엔드를 시작한 뒤 [API 문서](http://127.0.0.1:8000/docs)의 `POST /auth/register-password`에서 **Try it out**을 눌러 데모 계정 비밀번호를 처음 한 번 설정합니다. 아래 예시의 비밀번호를 직접 정한 값으로 바꿔 제출하고, 직원과 사장님 모두 사용할 경우 `store_user_id`를 `2`로 바꿔 한 번 더 실행합니다. 응답은 `{"ok": true}`입니다. 시드를 다시 넣으면 비밀번호도 다시 등록합니다.

   ```json
   {"store_user_id": 1, "password": "<사장님-데모-비밀번호>"}
   ```

## 자주 나는 문제

| 증상 | 해결 |
| --- | --- |
| 백엔드 시작 시 `DATABASE_URL` 오류 또는 DB 연결 거절 | 변수를 내보낸 터미널에서 서버를 실행합니다. PostgreSQL 실행 상태와 주소·포트·DB 이름을 확인합니다. 기존 Docker 컨테이너가 멈춰 있으면 `docker start ddakjaego-demo-db`를 실행합니다. |
| Docker에서 `5432` 포트를 이미 사용 중 | 새 컨테이너를 만들 때 `-p 127.0.0.1:5433:5432`로 바꾸고 `DATABASE_URL`의 포트도 `5433`으로 맞춥니다. |
| 프론트의 `/api` 요청이 실패하거나 배포 DB에 연결됨 | 백엔드의 `/openapi.json`이 열리는지 확인합니다. `next.config.js`의 rewrite 대상과 백엔드 포트를 맞춘 뒤 `npm run dev`를 다시 실행합니다. |
| 로그인에 `401 INVALID_CREDENTIALS` 또는 `404 USER_NOT_FOUND`가 표시됨 | 사용한 DB, 계정 ID, 시드 여부를 확인합니다. 첫 로그인 전 비밀번호를 등록합니다. 등록 시 `400 PASSWORD_ALREADY_SET`이면 해당 계정에 이미 설정된 비밀번호를 사용합니다. |
| `JWT_SECRET` 오류가 표시되거나 재시작 뒤 로그인이 풀림 | 변수를 설정한 뒤 백엔드를 다시 실행합니다. 서명 키가 바뀐 경우 프론트에서 다시 로그인합니다. |
| 사진·PDF를 올리면 판독에 실패해 `업로드 대기`로 돌아감 | 실제 판독은 `OCR_ENGINE=local`로 실행하고 `tesseract --list-langs`에서 `kor`·`eng`, PDF용 `pdftotext`·`pdftoppm` 설치를 확인합니다. `STRUCTURER=openai`일 때는 API 키도 확인합니다. 설치나 설정을 고친 후 다시 업로드합니다. 데모에는 `scripts/demo-statement.txt`를 사용할 수 있습니다. |
| `판독 중`에서 오래 멈춤 | 백엔드 또는 워커 로그를 확인합니다. `READING_WORKER=external`이면 같은 DB와 판독 설정을 사용해 `python -m app.worker`를 실행합니다. `inline`에서 서버가 중간에 종료됐다면 복구용으로 같은 설정의 워커를 실행합니다. 중단된 `처리 중` 작업은 시작 후 10분이 지나면 워커가 다시 가져갈 수 있습니다. |
| 이미 확정한 데모를 한 번 더 보여 줘야 함 | 데모 전용 DB에 시드를 다시 넣고 비밀번호를 등록합니다. 재로그인 후 새 검수 ID가 `업로드 대기`인지 확인합니다. |

## 데모 전 점검 (3분)

- [ ] **서버가 뜨는가** — 백엔드 `/docs`와 프론트 `/login`이 열린다.
- [ ] **로그인되는가** — 사장님(ID `1`)과 직원(ID `2`)으로 각각 로그인한다.
- [ ] **시드 데이터가 있는가** — 사장님 화면에서 `P-0123`과 `입고 대기` 발주를 보고, 직원 화면에서 `업로드 대기` 검수 건을 확인한다.
- [ ] **핵심 흐름이 끝까지 도는가** — 직원으로 해당 검수 건에 `backend/scripts/demo-statement.txt`를 업로드한다. `판독 중`을 거쳐 `직원 확인 대기`가 되면 발주와 일치하는지 보고 `확정하기`를 누른다. `재고 반영 완료`, 재고 0 → 10개, 발주 `입고 완료`를 확인한다.

## 알려진 제한사항

- `OCR_ENGINE=demo`에서 사진·PDF를 올리면 시드에 맞춘 가상 명세서가 사용됩니다. 실제 OCR+LLM을 시연하려면 Tesseract·Poppler를 준비하고 `OCR_ENGINE=local`, `STRUCTURER=openai`, `OPENAI_API_KEY`를 설정합니다. 기본 규칙 방식은 시드의 한 줄 품목 형식을 읽습니다.
- 현재 UI 로그인은 시드 계정 선택 방식입니다. 비밀번호는 최초 등록 API로 설정하며, 비밀번호 재설정 화면은 제공되지 않습니다. 업로드 파일 한도는 10MB입니다.
- 백엔드는 시작할 때 누락된 테이블을 생성합니다. 기존 DB의 열 변경은 별도의 스키마 반영이 필요합니다.
