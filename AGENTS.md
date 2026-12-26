# AGENTS.md

Guidance for AI coding assistants (and human contributors) working in this repository.
Read this file before changing anything.

## Project overview

AI Knowledge Bot is an AI-powered assistant built as a set of FastAPI microservices.
Users can chat with a local language model (general mode) or upload documents and chat
with them (document mode). Everything runs on local infrastructure: the language model and
the embedding model are served by Ollama, so no paid AI API is used.

## Architecture

| Service | Port | Responsibility |
|---|---|---|
| `api-gateway` | 8080 | Only public entry point; forwards requests to the other services |
| `auth-service` | 8000 | Registration, login, JWT creation |
| `user-service` | 8001 | User profiles |
| `chat-service` | 8002 | Conversations, LangGraph chat pipeline, Redis search cache |
| `document-service` | 8003 | Upload, list, search, delete; publishes processing jobs |
| `document-worker` | none | Consumes RabbitMQ jobs: extract, chunk, embed, index |
| `chroma` | internal 8000 | The only process that opens the vector index |
| `rabbitmq` | 5672, 15672 | Job queue and management UI |
| `redis` | 6379 | Search-result cache |

PostgreSQL and Ollama run on the host machine, not in Docker. Containers reach them
through `host.docker.internal`. The databases are `auth_db`, `user_db`, `chat_db` and
`document_db`.

## Repository layout

```text
api-gateway/        Routes and request models for the public API
auth-service/       Register, login, JWT
user-service/       Profiles
chat-service/app/
  ai/               LangGraph graph (graph.py), LLM client (llm.py), state (state.py)
  routes/           Conversation and message endpoints
  services/         document_client.py calls the document service
document-service/app/
  routes/           Upload, list, search, delete
  worker/           producer.py, consumer.py, processor.py
  extractors/       Text extraction
  processors/       Chunking
  vectorstore/      chroma.py (all ChromaDB access)
docker-compose.yml  Runs the whole stack
```

The web interface is in a separate repository: https://github.com/Rishav45-developer/knowledge-bot-frontend

## Data safety rules (highest priority)

The named Docker volumes hold the user's vector index, uploaded files and RabbitMQ data.
Losing them cannot be undone.

- Never run `docker compose down -v`, `docker volume rm`, `docker volume prune` or
  `docker system prune --volumes`.
- Never delete or recreate the Chroma volume, the uploads volume, a PostgreSQL database
  or a table as a troubleshooting step.
- Before any risky operation, explain the risk and make a verified backup first. Example
  (read-only mount, writers stopped):
  `docker run --rm -v ai-microservices_document_chroma:/data:ro -v "${PWD}:/backup" alpine tar czf /backup/chroma-backup.tar.gz -C /data .`
- Prefer the smallest change that fixes the problem. Do not rewrite working code.
- Use `docker compose stop` to stop the stack, not `down`, while debugging, so container
  logs are kept.

## Setup and everyday commands

The maintainer works on Windows with PowerShell and Docker Desktop. Use PowerShell-friendly
commands and avoid Bash-only syntax in instructions.

```powershell
docker compose up -d --build          # first start, builds images
docker compose up -d --no-build       # start with existing images
docker compose ps                     # check every container is Up
docker compose logs --tail=50 chat-service
docker compose stop                   # stop, keep containers and data
```

Required environment variables live in a git-ignored `.env`: `POSTGRES_USER`,
`POSTGRES_PASSWORD_URLENCODED`, `JWT_SECRET_KEY`, `RABBITMQ_DEFAULT_USER`,
`RABBITMQ_DEFAULT_PASS`. Never print, log or commit their values.

## Things that will bite you

These are real problems already hit in this project. Check them before changing related code.

1. **Application code is copied into the Docker images.** Editing a file does nothing for
   the running container. Rebuild the service, then recreate it:
   `docker compose build <service>` followed by `docker compose up -d --no-build --no-deps <service>`.
2. **The gateway drops fields it does not declare.** Its Pydantic request models
   (`api-gateway/app/main.py`) silently ignore unknown JSON fields. When you add a request
   field to a service, add it to the gateway model too.
3. **LangGraph drops state keys it does not declare.** Every key passed to
   `chat_graph.invoke(...)` must exist in `ChatState` (`chat-service/app/ai/state.py`).
4. **Only the `chroma` service may open the vector index.** The document service and the
   worker connect with `CHROMA_HOST` and `CHROMA_PORT`. Letting two processes open the same
   local folder causes stale-index failures (`Error finding id`, HTTP 503 on search).
5. **The documents list route is `/documents/` with a trailing slash.** Keep the slash, and make
   sure nothing in front of the gateway (a proxy or rewrite rule) strips it, because FastAPI
   then redirects to the wrong address.
6. **The chat route hides internal errors.** It returns a generic 500 ("Unable to generate an
   AI response"). When chat fails, read the logs of `chat-service` and `document-service`
   to find the real cause, which is often a failed document search.
7. **`JWT_SECRET_KEY` must be identical in every service** that validates tokens. Tokens use
   HS256 and expire after about 30 minutes. The `sub` claim is the user id.
8. **Worker jobs are acknowledged only after success.** Failures retry up to 3 times, then go
   to the `document_processing_failed` queue. Keep that behaviour, and keep processing
   idempotent (reprocessing a document first removes its old chunks).

## Behaviour that must be preserved

- **User isolation.** Search always filters by `user_id`, and a chosen `document_id` is
  checked to belong to the caller (404 otherwise). Never weaken this.
- **Chat modes.** `mode: "normal"` skips retrieval; `mode: "document"` retrieves chunks first.
  An optional `document_id` restricts retrieval to one document.
- **No invented answers.** In document mode, if retrieval returns nothing, the answer says so
  instead of letting the model guess.
- **Cache keys** include the user id and the document id. Empty results are never cached.
- **Existing API contracts, database schema and Docker configuration** stay unchanged unless
  a change is required and explained.

## Code conventions

- Python 3.12, FastAPI, SQLAlchemy, Pydantic schemas. Use type hints.
- Keep route handlers thin; put logic in services or helper modules.
- Return meaningful HTTP status codes and clear `detail` messages. Do not expose tokens,
  secrets or stack traces to clients.
- Log enough to diagnose failures (user id, document id, operation) without logging secrets.
- When you add or change an endpoint, update the endpoint table in `README.md`.
- Documentation style: professional and plain. No emojis.

## Testing and verification

There is no automated test suite or CI yet. A few ad hoc scripts exist (for example
`document-service/test_search.py`). After any change:

1. Rebuild and restart only the affected services.
2. Confirm every container is `Up` with `docker compose ps`.
3. Exercise the changed behaviour through Swagger at `http://localhost:8080/docs`.
4. Read the service logs for errors.
5. Re-check anything that previously worked and could be affected.

Do not claim something is fixed until it has been tested.

## Security and git workflow

- Never commit `.env` files, tokens, passwords, backups or archives. `.gitignore` covers
  `.env`, `*.bak*`, `*.tar.gz`, virtual environments and local data folders.
- Run `git status --short` before every commit and stage files by name where possible.
- Scan staged changes for secrets before committing:
  `git --no-pager diff --cached | Select-String -Pattern "^\+.*(eyJ|password|secret)"`
- Write short, imperative commit messages. Never force-push.
- Treat the default `JWT_SECRET_KEY` in any example as a placeholder, and use a long random
  value in real deployments.

## Known open items

- `GET /users/me` returned HTTP 500 in an earlier session and has not been investigated.
- Password reset, source citations in answers, document and chunk statistics, and automated
  tests are not built yet.
- The Next.js and TypeScript frontend lives in a separate repository: https://github.com/Rishav45-developer/knowledge-bot-frontend