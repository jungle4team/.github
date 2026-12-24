# AI 주식 투자 보조 플랫폼

한국투자증권 계좌를 연결해 주식을 사고파는 웹 서비스입니다.
말로 차트를 바꾸고 주문서를 채울 수 있습니다. 주문은 사용자가 직접 제출합니다.

## 팀

| 이름 | 담당 |
| --- | --- |
| 민서 | 공시·뉴스, 오케스트레이션 |
| 민희 | 시세, 거래, 알림 |
| 동연 | 로그인, 회원가입, 포트폴리오, 행동 로그 |
| 명준 | UI 에이전트, 프론트엔드, 음성 인식 |

## 레포

| 레포 | 내용 | 기술 |
| --- | --- | --- |
| [frontend](https://github.com/jungle4team/frontend) | 화면, 차트 | React, TypeScript, Vite, Canvas |
| [backend](https://github.com/jungle4team/backend) | 로그인, 시세, 주문, 계좌 | Java 21, Spring Boot, PostgreSQL |
| [ai](https://github.com/jungle4team/ai) | 요청 해석, 에이전트 | Python, FastAPI, LangGraph, LangSmith |
| [infra](https://github.com/jungle4team/infra) | 로컬 DB | Docker Compose |

```
브라우저 → frontend(5173) → backend(8080) → ai(8000)
                              ├→ PostgreSQL(5432)
                              └→ 한국투자증권 API
```

## 실행 방법

필요한 것: JDK 21, Node.js 22.12 이상, [uv](https://docs.astral.sh/uv/), Docker

1. infra: `docker compose up -d`
2. ai: `uv sync && uv run uvicorn app.main:app --reload --port 8000`
3. backend: `./gradlew bootRun`
4. frontend: `npm install && npm run dev` → http://localhost:5173

## 패키지 구조

### backend (`com.stock.api`)

```
├── kis        민희   한투 API 호출, 토큰, 호출 제한
├── market     민희   시세, 호가, 수급
├── order      민희   주문, 예약 주문
├── alert      민희   알림
├── auth       동연   가입, 로그인, 앱키 저장
├── account    동연   잔고, 총자산
├── analysis   동연   내 분석
├── activity   동연   행동 로그
├── screener   동연   조건검색
├── briefing   민서   시장 지표, 이슈 카드
├── agent      민서   AI 서버로 요청 전달
├── workspace  명준   내 탭 저장
└── common     공통
```

### ai (`app`)

```
├── orchestrator   민서   요청 분류, 순서대로 실행
├── news           민서   뉴스·공시 수집, 정리
├── agents
│   ├── trade      민희   주문서 초안
│   ├── market     민희   시세 조회
│   ├── chart      민희   차트 변경
│   ├── analysis   민희   종목 분석
│   ├── portfolio  동연   내 계좌 분석
│   └── ui         명준   화면 배치
└── common         공통
```

### frontend (`src`): 명준

```
├── pages      탭별 화면
├── features   auth, stock, chart, order, account, analysis,
│              briefing, alert, screener, workspace, chat, voice
└── shared     공통 부품, API 호출
```

## 커밋

`타입: 내용` 형식으로 씁니다. 내용은 한글로 씁니다.

| 타입 | 언제 | 예 |
| --- | --- | --- |
| `feat` | 기능 추가 | `feat: 지정가 매수 추가` |
| `fix` | 버그 수정 | `fix: 호가 단위 오류 수정` |
| `refactor` | 동작은 그대로, 코드만 정리 | `refactor: 토큰 발급 분리` |
| `docs` | 문서 | `docs: 실행 방법 수정` |
| `test` | 테스트 | `test: 주문 한도 테스트 추가` |
| `chore` | 설정, 라이브러리 | `chore: Security 추가` |

## 브랜치와 PR

| 브랜치 | 용도 |
| --- | --- |
| `main` | 시연할 수 있는 버전 |
| `develop` | 개발 중인 코드를 모으는 곳. 작업은 여기서 시작합니다 |
| `타입/영어-내용` | 기능 하나. 예: `feat/limit-order` |

- 작업 브랜치는 `develop`에서 만들고 `develop`으로 합칩니다. **Squash and merge**를 씁니다.
- 시연할 버전이 되면 `develop`을 `main`으로 합칩니다. 이때는 **Create a merge commit**을 씁니다.
- `main`과 `develop`에 직접 올리지 않습니다.
- PR은 작게 만들고, 하루에 한 번은 합칩니다. 자동 빌드가 통과해야 합칩니다.
- 주문, 로그인, 앱키 코드는 한 명 이상 리뷰를 받습니다. 나머지는 본인이 합쳐도 됩니다.
- `infra`와 `.github`는 `main`만 씁니다.

## API

**주소**

- `/api/복수명사`로 쓰고, 소문자에 `-`로 잇습니다. 예: `/api/order-drafts`
- 조회 `GET`, 생성 `POST`, 일부 수정 `PATCH`, 삭제 `DELETE`
- 검색과 기간은 쿼리로 받습니다. 예: `?from=2026-12-01&to=2026-12-24`
- 삭제가 아닌 동작은 `POST /주소/{id}/동사`로 씁니다. 예: `POST /api/orders/{id}/cancel`

**응답**

- 성공하면 감싸지 않고 데이터를 바로 줍니다. 목록은 `{ "items": [] }`로 줍니다.
- 이름은 `camelCase`, 금액과 수량은 숫자, 종목코드는 문자열로 씁니다. 예: `"005930"`
- 시각은 `2026-12-24T13:37:00+09:00` 형식으로 씁니다.
- 값이 없으면 빼지 않고 `null`로 줍니다.

**에러**

```json
{ "code": "ORDER_LIMIT_EXCEEDED", "message": "1회 주문 한도를 넘었어요" }
```

| 상태 | 언제 |
| --- | --- |
| 400 | 입력이 잘못됨 |
| 401 / 403 | 로그인 안 함 / 권한 없음 |
| 404 | 없음 |
| 409 | 지금은 할 수 없음 (한도 초과, 장 닫힘, 주문서 만료) |
| 502 | 한투가 거부하거나 오류를 줌 |

## 코드 규칙

- 다른 패키지는 서비스로만 부릅니다. 다른 패키지의 테이블은 직접 조회하지 않습니다.
- 한투 응답 이름(`stck_prpr` 등)은 `kis` 밖으로 내보내지 않습니다.
- API 형식을 바꾸면 쓰는 사람에게 먼저 알립니다.

**주문**

- AI는 주문서 초안까지만 만듭니다. 주문을 제출하는 기능은 AI에 넣지 않습니다.
- 주문할 때 `draftId`를 꼭 보냅니다. 같은 주문서가 두 번 오면 새로 주문하지 않고 처음 결과를 돌려줍니다.
- 한투 응답이 없으면 다시 보내지 않고 접수됐는지 먼저 조회합니다. 그동안 `202`와 `"status": "CHECKING"`을 줍니다.

## 보안

- 앱키, 시크릿, 계좌번호, `.env`는 올리지 않습니다.
- 실수로 올렸으면 지우기만 하지 말고 키를 바로 재발급합니다.
- 앱키는 각자 본인 것만 씁니다. 저장한 시세 파일은 공개 레포에 올리지 않습니다.
