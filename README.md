# AI Knowledge Bot

> An AI-powered assistant built as a set of FastAPI microservices. Ask it any question and get an answer, or upload your own documents and chat with them: it searches your files and answers from their content. Asynchronous processing, vector search, and a local language model all run on your own infrastructure, with no paid AI API.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-white?style=flat&logo=ollama&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat)

Frontend repository: [knowledge-bot-frontend](https://github.com/Rishav45-developer/knowledge-bot-frontend)

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [How a question gets answered](#how-a-question-gets-answered)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Using the API](#using-the-api)
- [Configuration](#configuration)
- [Useful commands](#useful-commands)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

AI Knowledge Bot is a general-purpose AI assistant that can also read your documents. It offers two ways to chat:

- **General chat**: ask any question and get an answer from the local language model. Conversation history is saved per user and sent to the model as context.
- **Document chat**: upload PDF or text files, then ask questions about them. The assistant finds the most relevant passages and answers from them, across all of your documents or just one that you choose.

Document chat works like this:

1. A user registers and logs in.
2. They upload a PDF or text file.
3. A background worker extracts the text, splits it into chunks, and creates embeddings.
4. The chunks are stored in a vector database.
5. When the user asks a question, the most relevant chunks are retrieved and handed to a local language model, which answers using that context.

Everything runs locally: the language model and the embedding model are served by [Ollama](https://ollama.com), so no paid AI API is needed.

## Features

- **Two chat modes**: general conversation, or document chat grounded in your own files. The mode is chosen per message with the `mode` field.
- **Conversation history**: conversations and messages are stored per user and passed to the model as context.
- **Authentication**: registration and login with hashed passwords and JWT access tokens.
- **Per-user isolation**: every search is filtered by the signed-in user, and a document can only be selected by its owner.
- **Asynchronous processing**: uploads return immediately; a RabbitMQ worker does the heavy lifting.
- **Reliable jobs**: a failed job is retried up to 3 times, then moved to a dead-letter queue (`document_processing_failed`) instead of being lost.
- **Semantic search**: embeddings from `nomic-embed-text`, stored and queried in ChromaDB.
- **Ask about everything or one document**: chat across all your documents, or restrict it to a single `document_id`.
- **Grounded answers**: in document mode the model only receives retrieved context, and replies that nothing was found instead of guessing when retrieval comes back empty.
- **Search caching**: retrieved context is cached in Redis for five minutes, separately for each user and document.
- **Single entry point**: an API gateway fronts every service.
- **One command to run**: the whole stack starts with Docker Compose.

## Architecture

```mermaid
flowchart LR
    Client["Client / Frontend"] --> Gateway["API Gateway :8080"]

    Gateway --> Auth["Auth Service :8000"]
    Gateway --> Users["User Service :8001"]
    Gateway --> Chat["Chat Service :8002"]
    Gateway --> Docs["Document Service :8003"]

    Chat -->|"retrieve chunks"| Docs
    Chat --> Redis[("Redis cache")]
    Chat -->|"generate answer"| Ollama["Ollama (LLM)"]

    Docs -->|"publish job"| Queue[["RabbitMQ"]]
    Queue --> Worker["Document Worker"]
    Worker -->|"embeddings"| Ollama
    Worker --> Chroma[("ChromaDB server")]
    Docs --> Chroma

    Auth --> Postgres[("PostgreSQL")]
    Users --> Postgres
    Chat --> Postgres
    Docs --> Postgres
    Worker --> Postgres
```

| Service | Port | Responsibility |
|---|---|---|
| **api-gateway** | 8080 | The only public entry point; routes requests to the other services |
| **auth-service** | 8000 | Registration, login, JWT creation |
| **user-service** | 8001 | User profiles |
| **chat-service** | 8002 | Conversations, retrieval-augmented answers (LangGraph + Ollama) |
| **document-service** | 8003 | Upload, listing, search, deletion; queues processing jobs |
| **document-worker** | none | Consumes jobs: extract text, chunk, embed, index |
| **chroma** | internal | The only process that opens the vector index |
| **rabbitmq** | 5672, 15672 | Job queue (management UI on 15672) |
| **redis** | 6379 | Search-result cache |

PostgreSQL and Ollama run on the host machine; the containers reach them through `host.docker.internal`.

> **Why a separate Chroma server?** Chroma's local mode is not safe when two processes (the API and the worker) open the same folder, because one can end up with a stale index and searches fail with `Error finding id`. Running Chroma as its own container means exactly one process owns the index.

## How a question gets answered

This is the flow in document mode. In general mode the chat service skips retrieval and sends the conversation straight to the model.

```text
Question ──► Chat service ──► Redis cache hit? ──yes──► use cached context
                                   │ no
                                   ▼
                     Document service /documents/search
                                   │   (filtered by user, and by document if chosen)
                                   ▼
                       ChromaDB: nearest chunks by embedding
                                   │
                                   ▼
          LangGraph: context + conversation history ──► Ollama ──► Answer
```

## Tech stack

- **Backend:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
- **AI and search:** ![Ollama](https://img.shields.io/badge/Ollama-white?style=flat&logo=ollama&logoColor=black) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat)
- **Data and messaging:** ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
- **Infrastructure and tools:** ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
- **Frontend:** ![Next.js](https://img.shields.io/badge/Next.js-black?style=flat&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

The web interface lives in a separate repository: [knowledge-bot-frontend](https://github.com/Rishav45-developer/knowledge-bot-frontend).

Authentication uses JWT (HS256) with bcrypt password hashing. Embeddings are created by the `nomic-embed-text` model, and the services use SQLAlchemy for database access.

## Project structure

```text
.
├── api-gateway/            # Routes external requests to the services
├── auth-service/           # Register, login, JWT
├── user-service/           # User profiles
├── chat-service/
│   └── app/
│       ├── ai/             # LangGraph graph, LLM client, chat state
│       ├── routes/         # Conversation and message endpoints
│       └── services/       # Client that calls the document service
├── document-service/
│   └── app/
│       ├── routes/         # Upload, list, search, delete
│       ├── worker/         # RabbitMQ producer, consumer, processor
│       ├── extractors/     # Text extraction
│       ├── processors/     # Chunking
│       └── vectorstore/    # ChromaDB access
├── docker-compose.yml
├── LICENSE
└── README.md
```

## Getting started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Docker Compose v2)
- [PostgreSQL](https://www.postgresql.org/download/) running on your machine
- [Ollama](https://ollama.com/download) running on your machine
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Rishav45-developer/knowledge-bot.git
cd knowledge-bot
```

### 2. Create the databases

Create four empty databases in PostgreSQL:

```sql
CREATE DATABASE auth_db;
CREATE DATABASE user_db;
CREATE DATABASE chat_db;
CREATE DATABASE document_db;
```

### 3. Pull the Ollama models

```bash
ollama pull nomic-embed-text
ollama pull qwen2.5-coder:3b
```

`nomic-embed-text` creates the embeddings. The chat model is configured in `chat-service/app/ai/llm.py`, and `qwen2.5-coder:3b` is what this project was developed with. If you switch to another model, pull it and update that file.

### 4. Create the `.env` file

Create a file named `.env` in the project root (it is git-ignored and must never be committed):

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD_URLENCODED=your_url_encoded_password
JWT_SECRET_KEY=replace-with-a-long-random-string
RABBITMQ_DEFAULT_USER=your_rabbitmq_user
RABBITMQ_DEFAULT_PASS=your_rabbitmq_password
```

Generate a strong secret with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

> The database password is placed inside a connection URL, so special characters must be URL-encoded (for example `@` becomes `%40`).

### 5. Start everything

```bash
docker compose up -d --build
```

The first build takes a few minutes. Then check that all containers are running:

```bash
docker compose ps
curl http://localhost:8080/health
```

The health check should return `{"status":"healthy"}`.

### 6. Open the interactive API docs

Visit **http://localhost:8080/docs** to try every endpoint from the browser.

> **Linux users:** the containers reach PostgreSQL and Ollama through `host.docker.internal`. Docker Desktop provides this name automatically; on Linux you need to map it to the host gateway in the compose file.

## Using the API

All requests go through the gateway at `http://localhost:8080`. (On Windows PowerShell, use `curl.exe` or simply try the endpoints in Swagger.)

**1. Register**

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","email":"alice@example.com","password":"a-strong-password"}'
```

**2. Log in** (the form field is called `username`, and holds the email). The response contains an `access_token`.

```bash
curl -X POST http://localhost:8080/auth/login \
  -d "username=alice@example.com&password=a-strong-password"
```

```bash
TOKEN="paste-the-access_token-here"
```

**3. Upload a document** (PDF or TXT). It is queued immediately and processed in the background.

```bash
curl -X POST http://localhost:8080/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@report.pdf"
```

**4. Wait until it is processed.** The `processing_status` moves from `queued` to `processing` to `completed` (or `failed`).

```bash
curl http://localhost:8080/documents/ -H "Authorization: Bearer $TOKEN"
```

**5. Start a conversation and ask a question**

```bash
curl -X POST http://localhost:8080/chat/conversations \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"My first chat"}'

curl -X POST http://localhost:8080/chat/conversations/1/messages \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"content":"What is this document about?","mode":"document","document_id":1}'
```

- `mode`: `"document"` answers from your documents; `"normal"` is general chat.
- `document_id`: optional. Leave it out to search across all your documents, or set it to restrict the answer to one.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Gateway health check |
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Log in, receive a JWT |
| GET | `/auth/me` | Current authenticated user |
| GET, POST, PUT | `/users/me` | User profile |
| POST | `/documents/upload` | Upload a document (multipart) |
| GET | `/documents/` | List your documents with their status |
| GET | `/documents/{id}` | Get one document |
| DELETE | `/documents/{id}` | Delete a document and its indexed data |
| POST | `/documents/search` | Semantic search (`query`, `n_results`, optional `document_id`) |
| GET, POST | `/chat/conversations` | List or create conversations |
| GET, POST | `/chat/conversations/{id}/messages` | Read messages or ask a question |

## Configuration

| Variable | Used by | Purpose |
|---|---|---|
| `POSTGRES_USER` | all database services | PostgreSQL user |
| `POSTGRES_PASSWORD_URLENCODED` | all database services | PostgreSQL password, URL-encoded |
| `JWT_SECRET_KEY` | auth, user, chat, document | Signs and verifies tokens (must be identical everywhere) |
| `RABBITMQ_DEFAULT_USER` / `RABBITMQ_DEFAULT_PASS` | rabbitmq, document service and worker | Broker credentials |
| `OLLAMA_BASE_URL` | chat, document service and worker | Defaults to `http://host.docker.internal:11434` in Compose |
| `CHROMA_HOST` / `CHROMA_PORT` | document service and worker | Address of the Chroma server (`chroma` / `8000`) |
| `DOCUMENT_SERVICE_URL` | chat | Internal address of the document service |
| `REDIS_HOST` / `REDIS_PORT` | chat | Redis connection |

## Useful commands

```bash
docker compose ps                              # what is running
docker compose logs --tail=50 chat-service     # recent logs for one service
docker compose logs -f document-worker         # follow logs live
docker compose stop                            # stop everything, keep data
docker compose start                           # start again
docker compose build chat-service              # rebuild after changing code
docker compose up -d --no-build chat-service   # restart it with the new image
```

> **Warning: never run `docker compose down -v`.** The `-v` flag deletes the named volumes that hold your vector index, your uploaded files, and your RabbitMQ data. Plain `docker compose down` is safe for your data.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Login or any request returns **500** | Run `docker compose ps`. If a container is missing, run `docker compose up -d`. The gateway cannot reach a service that is not running. |
| Search returns **503** with `Error finding id` in the document-service log | The `chroma` container must be running, and the document-service log should say `Chroma mode: SERVER`. |
| Chat says it cannot access any document | Send `"mode": "document"` in the request. In normal mode the model does not see your files. |
| A document stays `queued` or `processing` | Check `docker compose logs document-worker` and that `rabbitmq` is `Up`. |
| Answers or embeddings fail | Confirm Ollama is running (`curl http://localhost:11434/api/tags`) and the models are pulled. |
| Services cannot reach PostgreSQL | Make sure PostgreSQL is running and the four databases exist. |

## Security notes

- Never commit your `.env` file. It is listed in `.gitignore`.
- Replace the example `JWT_SECRET_KEY` with a long random value, and use the same value in every service.
- Tokens expire after about 30 minutes.
- This project is a learning and portfolio build, not a hardened production system. Before deploying publicly, put it behind HTTPS and review CORS, secrets management, and rate limiting.

## Roadmap

- [x] Microservice backend with an API gateway
- [x] JWT authentication
- [x] Asynchronous document processing with retries and a dead-letter queue
- [x] Semantic search with per-user and per-document filtering
- [x] Retrieval-augmented chat with LangGraph
- [x] Dedicated Chroma server shared by the API and the worker
- [x] Next.js + TypeScript frontend: [knowledge-bot-frontend](https://github.com/Rishav45-developer/knowledge-bot-frontend)
- [ ] Endpoint for document and chunk statistics
- [ ] Password reset
- [ ] Source citations in chat answers
- [ ] Automated tests and CI

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Author

**Rishav45-developer**: [github.com/Rishav45-developer](https://github.com/Rishav45-developer)

---

<div align="center">

If you find this project useful, consider starring the repository.

</div>
