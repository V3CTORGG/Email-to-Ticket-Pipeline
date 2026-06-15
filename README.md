# Asset Management Email Assistant

An AI-powered email assistant built with **FastAPI** and **LangGraph** that automatically processes incoming Gmail messages, classifies IT requests, and routes them through a multi-agent agentic workflow. Supports asset requests, software installation requests, and hardware issue reports — all resolved end-to-end via email.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [LangGraph Workflow](#langgraph-workflow)
- [Database Models](#database-models)
- [API Endpoints](#api-endpoints)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
  - [Local Development](#local-development)
  - [Docker](#docker)
- [Gmail Integration](#gmail-integration)
- [Mock Endpoints](#mock-endpoints)

---

## Overview

When a user sends an email to the monitored Gmail inbox, the system:

1. Receives a Pub/Sub push notification from Google Cloud
2. Parses the incoming email (subject, body, thread ID, sender)
3. Verifies the sender is a registered user in the organization
4. Classifies the request type using a Groq-hosted LLM
5. Routes the email through the appropriate AI agent (issue handler, asset request handler, or software request handler)
6. Generates a formal IT ticket or asks the user for more information
7. Replies via Gmail

---

## Architecture

```text
Gmail Pub/Sub
     │
     ▼
POST /webhook
     │
     ▼
parse email (subject, body, thread_id, sender)
     │
     ▼
LangGraph Workflow
     │
     ├── user_verifier       → validates sender email & DB membership
     ├── thread_verifier     → checks for existing conversation thread
     ├── supervisor          → classifies request, plans routing
     │       │
     │       ├── issue_handler            (hardware fault / damage)
     │       ├── asset_request_handler    (new laptop, monitor, etc.)
     │       └── software_request_handler (install Cursor, Slack, etc.)
     │               │
     │               └── supervisor (loop until fully resolved)
     │                       │
     │                 ┌─────┴──────┐
     │              email      ticket_generator
     │                │              │
     └────────────────┴──────────────┘
                      │
                     END
                      │
                      ▼
            Gmail reply sent to user
```

---

## Tech Stack

| Category | Technology |
| --- | --- |
| Web Framework | [FastAPI](https://fastapi.tiangolo.com/) 0.125 |
| ASGI Server | [Uvicorn](https://www.uvicorn.org/) |
| Agentic Framework | [LangGraph](https://langchain-ai.github.io/langgraph/) 1.0 |
| LLM Provider | [Groq](https://groq.com/) via `langchain-groq` |
| LLM Model | `meta-llama/llama-4-scout-17b-16e-instruct` |
| LLM Orchestration | [LangChain](https://python.langchain.com/) |
| Database | PostgreSQL 16 |
| ORM | [SQLAlchemy](https://www.sqlalchemy.org/) 2.0 |
| Migrations | [Alembic](https://alembic.sqlalchemy.org/) |
| Data Validation | [Pydantic](https://docs.pydantic.dev/) v2 |
| Gmail API | `google-api-python-client`, `google-auth-oauthlib` |
| Messaging | Google Cloud Pub/Sub |
| Package Manager | [UV](https://github.com/astral-sh/uv) |
| Containerization | Docker + Docker Compose |
| Tunneling (dev) | [ngrok](https://ngrok.com/) |

---

## Project Structure

```text
.
├── main.py                          # FastAPI app entry point
├── pyproject.toml                   # Dependencies (UV)
├── alembic.ini                      # Alembic config
├── Dockerfile
├── docker-compose.yml
├── docker-entrypoint.sh
│
├── alembic/
│   └── versions/
│       ├── 2ff48ec85c72_table_creation.py
│       └── 6d3a84e8ab73_added_software_table.py
│
└── app/
    ├── config/
    │   ├── env.py                   # Pydantic settings (env vars)
    │   ├── state.py                 # Shared LangGraph AgentState
    │   └── groq/
    │       └── inference.py         # ChatGroq LLM initialisation
    │
    ├── models/
    │   ├── base.py                  # Shared audit columns
    │   ├── user.py
    │   ├── asset_categories.py
    │   ├── asset_item.py
    │   ├── software.py
    │   ├── chat_history.py
    │   └── session.py               # SQLAlchemy session factory
    │
    ├── repository/
    │   ├── user.py
    │   ├── asset_item.py
    │   ├── asset_categories.py
    │   ├── chat_history.py
    │   └── software.py
    │
    ├── services/
    │   ├── user.py
    │   ├── asset_item.py
    │   ├── asset_categories.py
    │   ├── chat_history.py
    │   ├── software.py
    │   └── gmail/
    │       ├── auth.py              # OAuth2 flow
    │       ├── parser.py            # Pub/Sub message parser
    │       └── watcher.py           # Gmail watch subscription
    │
    ├── routers/
    │   └── mock.py                  # Mock routes for local testing
    │
    ├── workflows/
    │   └── mail_assistant/
    │       ├── graph/
    │       │   └── builder.py       # LangGraph graph definition
    │       ├── nodes/               # Individual LangGraph nodes
    │       ├── agents/              # LangChain agent definitions
    │       └── prompts/             # System prompts per agent
    │
    ├── utils/
    │   ├── email_check.py
    │   ├── user_check.py
    │   ├── thread_check.py
    │   ├── create_thread.py
    │   ├── llm_utils.py
    │   ├── tools/                   # LangChain tool callables
    │   └── constants/               # Enums, node names, error messages
    │
    └── seed/
        └── seed_dummy_users.py      # Idempotent seed script
```

---

## LangGraph Workflow

All nodes share a single typed state (`AgentState`) defined in `app/config/state.py`:

| Field | Type | Description |
| --- | --- | --- |
| `sender_email` | str | Sender's email address |
| `thread_id` | str | Gmail thread ID |
| `email_subject` | str | Email subject line |
| `email_body` | str | Parsed email body |
| `user_id` | str | Resolved DB user ID |
| `chat_history` | list | Prior conversation messages |
| `messages` | list | LangGraph message list |
| `plan` | str | Supervisor's execution plan |
| `next` | str | Next node to route to |
| `email_response` | str | Draft reply to send |
| `ticket_message` | str | Generated ticket content |
| `location` | str | Asset location context |
| `original_msg_id` | str | Gmail message ID for reply threading |

### Nodes

| Node | Role |
| --- | --- |
| `user_verifier` | Validates sender email; rejects non-org or unregistered senders |
| `thread_verifier` | Loads existing thread history or creates a new one |
| `supervisor` | Central LLM orchestrator — classifies request, writes plan, routes |
| `issue_handler` | Confirms faulty asset ownership, gathers issue context |
| `asset_request_handler` | Checks asset availability at requested location |
| `software_request_handler` | Validates software name and user laptop assignment |
| `ticket_generator` | Generates a structured IT ticket from verified context |
| `email` | Sends the final reply via Gmail API |

### LangChain Tools

Agents call these tools against the database during their reasoning loop:

| Tool | Description |
| --- | --- |
| `get_categories()` | List all available asset categories |
| `check_category(name)` | Verify a category exists |
| `get_asset(category_id, location)` | Check available assets at a location |
| `check_asset(category_id, location, asset_code)` | Confirm a specific asset exists |
| `user_asset(user_id, category_id)` | Get all assets assigned to a user in a category |
| `check_user_asset_code(asset_code, user_id)` | Verify a user owns a specific asset |
| `get_software(name)` | Look up a software title in the database |

---

## Database Models

All models extend a shared `Base` with audit columns: `created_at`, `updated_at`, `deleted_at`, `created_by`, `updated_by`, `deleted_by`, `is_active` (soft-delete pattern).

### User

| Column | Type |
| --- | --- |
| id | UUID (PK) |
| email | String (unique) |
| is_active | Boolean |

### AssetCategory

| Column | Type |
| --- | --- |
| id | UUID (PK) |
| name | String |
| quantity | Integer |

### AssetItem

| Column | Type |
| --- | --- |
| id | UUID (PK) |
| name | String |
| asset_code | String (unique) |
| asset_category_id | UUID (FK → AssetCategory) |
| user_id | UUID (FK → User) |
| status | Enum: `AVAILABLE`, `ALLOCATED`, `RETIRED` |
| location | Enum: `NYATI`, `GAIA` |

### Software

| Column | Type |
| --- | --- |
| id | UUID (PK) |
| name | String |

### ChatHistory

| Column | Type |
| --- | --- |
| id | UUID (PK) |
| thread_id | String |
| user_id | UUID (FK → User) |
| role | String (`user`, `assistant`, `tool`) |
| message | String |

---

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/webhook` | Receives Gmail Pub/Sub push notifications |
| `GET` | `/refresh` | Re-subscribes Gmail watch and refreshes OAuth token |
| `POST` | `/mock/asset-request` | Runs asset request workflow with a test email |
| `POST` | `/mock/issue-handling` | Runs issue handling workflow with a test email |
| `POST` | `/mock/software-request` | Runs software request workflow with a test email |

---

## Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=           # Groq API key
DB_NAME=asset_langgraph_assignment
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASS=                # PostgreSQL password
PROJECT_ID=             # GCP project ID for Pub/Sub
SCOPE=https://mail.google.com/
NGROK_AUTHTOKEN=        # ngrok auth token (Docker dev only)
```

Also required in the project root:

- `credentials.json` — Google OAuth 2.0 client credentials (download from GCP Console)
- `token.json` — auto-generated on first OAuth login (gitignored)

---

## Getting Started

### Local Development

**Prerequisites:** Python 3.13+, PostgreSQL, [UV](https://github.com/astral-sh/uv)

```bash
# Install dependencies
uv sync

# Run database migrations
alembic upgrade head

# Seed dummy users and assets
uv run python -m app.seed.seed_dummy_users

# Start the development server
uvicorn main:app --reload
```

The server starts at `http://localhost:8000`.

To expose it publicly for Gmail Pub/Sub webhooks, use [ngrok](https://ngrok.com/):

```bash
ngrok http 8000
```

Then update your Pub/Sub push subscription endpoint to the ngrok HTTPS URL.

### Docker

Docker Compose starts PostgreSQL, the FastAPI app, and an ngrok tunnel automatically.

```bash
# Copy your credentials into the project root first
cp /path/to/credentials.json .

docker compose up --build
```

The entrypoint script runs migrations, seeds the database, and starts the server on port 8000.

---

## Gmail Integration

The app uses the Gmail API with OAuth 2.0 and Google Cloud Pub/Sub for real-time email notifications.

**Setup steps:**

1. Create a GCP project and enable the Gmail API and Cloud Pub/Sub API
2. Create a Pub/Sub topic and a push subscription pointing to `https://<your-domain>/webhook`
3. Download OAuth 2.0 credentials and save as `credentials.json` in the project root
4. Call `GET /refresh` once to complete the OAuth flow and register the Gmail watch

The app tracks the last processed `historyId` in `last_history_id.txt` to avoid reprocessing messages across restarts.

---

## Mock Endpoints

Use these to test the full workflow locally without a live Gmail connection:

```bash
# Test asset request flow
curl -X POST http://localhost:8000/mock/asset-request

# Test issue handling flow
curl -X POST http://localhost:8000/mock/issue-handling

# Test software request flow
curl -X POST http://localhost:8000/mock/software-request
```

Each endpoint injects a pre-configured email into the LangGraph workflow and returns the full resulting state.
