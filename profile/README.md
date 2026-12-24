# AI 주식 투자 보조 플랫폼

한투 계좌를 연결해 주식을 사고파는 웹 서비스다. 말로 차트를 바꾸고 주문서를 채울 수 있다. 주문은 사용자가 직접 제출한다.

| 레포 | 내용 | 기술 |
| --- | --- | --- |
| `frontend` | 화면, 차트 | React, TypeScript, Vite, Canvas |
| `backend` | 로그인, 시세, 주문, 계좌 | Java, Spring Boot, PostgreSQL |
| `ai` | 요청 해석, 도구 선택 | FastAPI, LangGraph, LangSmith |
| `infra` | 로컬 DB | Docker Compose |

```
브라우저 → frontend(5173) → backend(8080) → ai(8000)
                              ├→ PostgreSQL(5432)
                              └→ 한국투자증권 API
```

## 처음 켜는 순서

1. `infra`: `docker compose up -d`
2. `ai`: `uv sync && uv run uvicorn app.main:app --reload --port 8000`
3. `backend`: `./gradlew bootRun`
4. `frontend`: `npm install && npm run dev` → http://localhost:5173

필요한 것: JDK 21, Node 22.12 이상, uv, Docker

## 규칙

- `main`에 바로 올리지 않고 브랜치를 만들어 PR로 합친다. 이름은 `feat/chart-ma`, `fix/order-price`처럼 쓴다.
- **앱키, 시크릿, 계좌번호, `.env`는 절대 올리지 않는다.** 올렸으면 지우는 걸로 끝내지 말고 키를 바로 재발급한다.
