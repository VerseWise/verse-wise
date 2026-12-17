# VERSEWise — Real-Time RAG Conversational AI Backend

> **HackAddis2024 Winner** *(Oct 25–27, 2024 · Indigitous & Great Commission Ministry Ethiopia)* · **Indigitous #HACK2024 Global Popular Vote Winner**

VERSEWise (`versewise.io`) is a real-time Retrieval-Augmented Generation (RAG) conversational AI backend for Bible study, scripture exploration, and theological Q&A. It serves grounded responses over **WebSockets** and a **Telegram bot** (`@VerseWiseBiblicalBot`), pairs **Weaviate** semantic vector search with **OpenAI (`gpt-4o-mini`)** via **LangChain**, maintains per-session conversation history in **Redis**, and stays synchronized with curated content through a **RabbitMQ** ingestion worker fed by the companion Flask CMS.

![VERSEWise Web App Preview](docs/assets/web-app-preview.png)

<table>
  <tr>
    <th align="center">Mobile Web App (<code>verse-wise-web-app</code>)</th>
    <th align="center">Telegram Bot (<code>@VerseWiseBiblicalBot</code>)</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/mobile-app-preview.jpg" alt="VERSEWise Mobile Web App Preview" width="240" /></td>
    <td align="center"><img src="docs/assets/telegram-bot-preview.jpg" alt="VERSEWise Telegram Bot Preview" width="240" /></td>
  </tr>
</table>

## Ecosystem Repositories

| Repository | Role |
| :--- | :--- |
| [**VerseWise/verse-wise**](https://github.com/VerseWise/verse-wise) *(this repo)* | Real-time RAG backend (WebSocket server, Telegram bot, Redis memory, Weaviate search, RabbitMQ embedder) |
| [**VerseWise/verse-wise-web-app**](https://github.com/VerseWise/verse-wise-web-app) | React + Vite WebSocket chat frontend |
| [**VerseWise/verse-wise-cms**](https://github.com/VerseWise/verse-wise-cms) | Flask + MySQL content management API, RBAC, RabbitMQ producer, and React admin UI |

---

## Problem & Approach

General-purpose LLM chat interfaces often hallucinate scripture references or lose theological consistency across multi-turn conversations. VERSEWise addresses this with a decoupled, retrieval-grounded pipeline:

1. **Curated Knowledge Base Sync**: Editors and admins manage structured articles and study materials in [`verse-wise-cms`](https://github.com/VerseWise/verse-wise-cms). Content mutations are published to RabbitMQ and consumed asynchronously by `embedder.py`, which upserts or deletes objects in Weaviate (`CRURAG` class, `text2vec-openai`, HNSW cosine index).
2. **Real-Time Grounded Generation**: Incoming queries from the React WebSocket client (`main.py`) or Telegram (`bot.py`) flow through `MessageManager`. Each turn searches Weaviate (`near_text`, default `max_distance=0.5`, `match_limit=3`), injects retrieved context alongside the VerseWise system prompt and Redis-persisted session history, and invokes `ChatOpenAI` (`gpt-4o-mini`).
3. **Stateful Multi-Turn Context**: Conversation threads are serialized per `chat_id` in Redis with a 30-minute expiration (`1800s`) and automatic reset once message history exceeds 50 messages.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Clients
        Web["React WebSocket Client<br/>(verse-wise-web-app)"]
        TG["Telegram User"]
    end

    subgraph Backend["VERSEWise RAG Backend (verse-wise)"]
        WS["WebSocket Server<br/>(main.py :8765)"]
        Bot["Telegram Bot<br/>(bot.py)"]
        MM["MessageManager<br/>(message/message_manager.py)"]
        Redis[("Redis Context Store<br/>(services/redis/redis_service.py)<br/>Pickled history, 1800s TTL")]
        LC["LangChainService<br/>(ChatOpenAI: gpt-4o-mini)"]
        WVS["WeaviateService<br/>(services/weaviate/weaviate_service.py)"]
        WV[("Weaviate Vector DB<br/>Class: CRURAG | HNSW Cosine<br/>text2vec-openai")]
        EMB["RabbitMQ Consumer<br/>(embedder.py)"]
    end

    subgraph CMS["Content Ingestion Control Plane (verse-wise-cms)"]
        Admin["React Admin UI<br/>(frontend/)"]
        Flask["Flask RESTful API + RBAC<br/>(backend/)"]
        MySQL[("MySQL 8.0")]
        RMQ[["RabbitMQ Queue<br/>(rag_content)"]]
    end

    Web <-->|"wss:// / ws://?id=chat_id"| WS
    TG <-->|"Bot Polling"| Bot
    WS --> MM
    Bot --> MM
    MM <-->|"Get / Set Chat History"| Redis
    MM -->|"Semantic Search (near_text)"| WVS
    WVS <-->|"Query / Upsert / Delete"| WV
    MM -->|"Prompt + Retrieved Context + History"| LC

    Admin -->|"JWT Auth"| Flask
    Flask <--> MySQL
    Flask -->|"Producer (create / update / delete)"| RMQ
    RMQ -->|"pika consumer (basic_ack)"| EMB
    EMB -->|"insert_data / delete"| WVS
```

---

## Key Features

- **Dual Conversational Interfaces**: Concurrent support for persistent WebSocket sessions (`main.py` using `websockets`) and Telegram bot polling (`bot.py` / `@VerseWiseBiblicalBot` using `python-telegram-bot`, designed to meet users on Ethiopia's most widely used messaging platform).
- **Weaviate Semantic Retrieval**: Configured via `schema.json` (`CRURAG` class) using `text2vec-openai` embeddings and an HNSW vector index with cosine distance (`vectorCacheMaxObjects: 1000000`).
- **Session Memory Management**: `RedisService` stores pickled LangChain message histories keyed by `chat_id` with a 30-minute TTL (`nx=True`), keeping multi-turn dialogue fast while bounding context length at 50 messages.
- **Event-Driven Embedding Pipeline**: `embedder.py` listens to the `rag_content` RabbitMQ queue with `prefetch_count=5` and manual acknowledgments (`auto_ack=False`) to keep Weaviate synchronized with CMS content lifecycle events (`create`, `update`, `delete`).
- **Containerized Multi-Service Stack**: `docker-compose.yml` orchestrates `rag-server`, `rag-embedder`, `telegram-bot`, `weaviate`, and `redis` on an isolated bridge network (`cru-rag-network`), with CI/CD deployment to DigitalOcean via GitHub Actions (`.github/workflows/deploy.yml`).

---

## Verified Tech Stack

| Layer | Technology (Verified in Repository) |
| :--- | :--- |
| **Language & Runtime** | Python 3.9 (`Dockerfile`: `python:3.9-slim`) |
| **LLM & Orchestration** | LangChain (`langchain==0.2.11`, `langchain-openai==0.1.17`), OpenAI `gpt-4o-mini` |
| **Vector Database** | Weaviate (`semitechnologies/weaviate:latest`, `weaviate-client==3.26.6`, `text2vec-openai`) |
| **Session Store** | Redis (`redis:latest`, `redis==5.0.7`) |
| **Transport & Messaging** | `websockets==12.0`, `python-telegram-bot`, `pika==1.3.2` (RabbitMQ) |
| **Infrastructure** | Docker, Docker Compose, GitHub Actions + DigitalOcean Container Registry (`deploy.yml`) |
| **Code Quality** | `black==24.4.2`, `pylint==3.2.6` |

---

## Performance & Evaluation Metrics

> Benchmarks below are reserved for measured evaluation runs against the production/staging stack.

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **End-to-End WebSocket Response Latency (p50 / p95)** | `<!-- TODO: add metric -->` | Measure from WebSocket frame receipt in `main.py` to reply send |
| **Weaviate Retrieval Precision / Recall@3** | `<!-- TODO: add metric -->` | Evaluate `WeaviateService.search(max_distance=0.5, match_limit=3)` on curated queries |
| **Active Users / Session Volume** | `<!-- TODO: add metric -->` | Track across WebSocket clients and Telegram bot chats |

---

## Quickstart & Reproducibility

### Prerequisites

- Docker and Docker Compose (recommended), **or** Python 3.9+ with running Weaviate, Redis, and RabbitMQ instances
- An OpenAI API key (`OPENAI_API_KEY`)
- *(Optional)* A Telegram Bot token (`TELEGRAM_BOT_KEY`) and RabbitMQ broker credentials (for `telegram-bot` and `rag-embedder`)

### 1. Configure Environment Variables

```bash
git clone https://github.com/VerseWise/verse-wise.git
cd verse-wise
cp .env.example .env
```

Update `.env` based on `.env.example`:

| Variable | Example / Default | Purpose |
| :--- | :--- | :--- |
| `APP_PORT` | `8765` | WebSocket server port exposed by `main.py` |
| `OPENAI_API_KEY` | — | OpenAI key used by `LangChainService` and Weaviate `text2vec-openai` |
| `GROQ_API_KEY` | — | Optional environment variable passed into Compose containers |
| `WEAVIATE_HOST` | `weaviate` | Weaviate service hostname |
| `WEAVIATE_PORT` | `8080` | Weaviate HTTP port |
| `WEAVIATE_SCHEMA_CLASS` | `CRURAG` | Weaviate class name matching `schema.json` |
| `RABBIT_MQ_HOST` / `PORT` / `VHOST` | `host` / `5672` / `vhost` | RabbitMQ connection settings for `embedder.py` |
| `RABBIT_MQ_USERNAME` / `PASSWORD` | — | RabbitMQ authentication credentials |
| `RABBIT_MQ_QUEUE` | `rag_content` | Queue name consumed by `embedder.py` |
| `TELEGRAM_BOT_KEY` | — | Bot token for `bot.py` |

### 2. Run with Docker Compose (Recommended)

```bash
docker-compose build
docker-compose up -d
```

Check container status and logs:

```bash
docker-compose ps
docker-compose logs -f rag-server
```

Stop all containers:

```bash
docker-compose down
```

### 3. Run Locally with Python

Ensure Weaviate, Redis (`redis:6379` or updated host in `services/redis/redis_service.py`), and RabbitMQ are reachable, then install dependencies and start the desired entrypoint:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Start the WebSocket server
python main.py

# Or start the RabbitMQ ingestion worker
python embedder.py

# Or start the Telegram bot
python bot.py
```

Verify Weaviate CRUD and semantic search using the included smoke script:

```bash
python test_weaviate_service.py
```

### Code Quality & Formatting

```bash
pylint .
black --check .
```

---

## Project Structure

```text
verse-wise/
├── bot.py                          # Telegram bot interface (/start, /help, message handler)
├── main.py                         # Async WebSocket server entrypoint (port APP_PORT)
├── embedder.py                     # RabbitMQ (pika) consumer syncing CMS updates to Weaviate
├── schema.json                     # Weaviate CRURAG schema (text2vec-openai + HNSW cosine)
├── test_weaviate_service.py        # Weaviate insert/search/exists/delete verification script
├── Dockerfile                      # Python 3.9-slim container image for rag-server
├── docker-compose.yml              # Multi-service stack (server, embedder, bot, weaviate, redis)
├── requirements.txt                # Pinned Python dependencies
├── .env.example                    # Environment variable template
├── docs/assets/                    # Documentation visuals (web-app-preview.png, mobile-app-preview.jpg, telegram-bot-preview.jpg)
├── message/
│   └── message_manager.py          # RAG turn orchestration, system prompt, Redis & Weaviate calls
├── services/
│   ├── openai/langchain_service.py # ChatOpenAI (gpt-4o-mini) wrapper
│   ├── redis/redis_service.py      # Pickled chat history (1800s TTL) & persona helpers
│   └── weaviate/weaviate_service.py# Weaviate client, schema initialization, CRUD & near_text search
└── utilities/
    ├── file_utilities.py           # JSON schema loader
    ├── string_utilities.py         # Text cleanup helper
    └── weaviate_utilities.py       # Flattens Weaviate Get.CRURAG query results
```

---

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file in this repository.
