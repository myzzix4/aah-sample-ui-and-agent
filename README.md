# aah-sample-ui-and-agent — UI + Custom Agent

AAH Code Deploy 시연용 **UI + Agent 직접 개발 샘플** (#1).

## 구조

```
┌─────────────────────────────────────────────────────────┐
│  사용자 브라우저                                       │
│    ↓ HTTP/SSE                                          │
│  UI 컨테이너 (Flask · App Runner · x86_64)             │
│    - / : 채팅 페이지 (templates/index.html)            │
│    - /api/chat-sse : invoke_agent_runtime SSE forward  │
│    ↓ boto3 invoke_agent_runtime                        │
│  Agent 컨테이너 (AgentCore Runtime · ARM64)            │
│    - /invocations : ReAct + Anthropic native tool_use  │
│    ↓ bedrock-runtime + KB                              │
│  Bedrock Claude + Bedrock KB / Databricks Vector       │
└─────────────────────────────────────────────────────────┘
```

## 서비스

| ID | Target | 역할 |
|---|---|---|
| `ui` | App Runner (x86_64) | Flask + HTML/JS 채팅 페이지. SSE forward |
| `agent` | AgentCore Runtime (ARM64) | ReAct loop. AWS Native 단순화 (`aah-rag-agent-only` 와 동일) |

`agent` 가 먼저 배포되어 ARN 발급 → AAH 가 자동으로 `AGENT_RUNTIME_ARN` env 를
`ui` 컨테이너에 주입 (matrix.env_from_services 매핑).

## 리소스

| ID | Kind | 처리 |
|---|---|---|
| `conversation_memory` | `agentcore_memory` | AAH 자동 프로비저닝 (action=create) |

## 환경변수

`agent` 서비스의 KB 도구 활성화 옵션:

| Key | 비어있으면 | 예시 |
|---|---|---|
| `BEDROCK_KB_ID` | retrieve_bedrock_kb 비활성 | `GZBQHKQ2OO` |
| `DBX_HOST`/`DBX_TOKEN`/`DBX_INDEX_NAME`/`DBX_EMBED_ENDPOINT` | retrieve_databricks_kb 비활성 | `aah-bge-m3` 같이 |

## 빠른 검증

1. AAH `/develop/code-deploy` → 새 배포
2. repo URL: `https://github.com/myzzix4/aah-sample-ui-and-agent`
3. **aah.yaml 분석** → 2 services + 1 resource
4. 환경변수 박기 (선택) — `BEDROCK_KB_ID` 또는 `DBX_*`
5. 배포 (약 6-8분 — agent + ui 둘 다 빌드)
6. 완료 후 UI URL 클릭 → 채팅 화면

## 의존성

- ui: `flask`, `gunicorn`, `boto3`
- agent: `boto3` only (LangChain/LangGraph 없음)

## 디렉토리

```
services/
  ui/
    Dockerfile         # amd64 python:3.12-slim, gunicorn
    requirements.txt
    app.py             # Flask + SSE forward
    templates/index.html
    static/{app.css, app.js}
  agent/
    (aah-rag-agent-only 와 동일 구조)
aah.yaml
```
