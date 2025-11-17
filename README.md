# HearthMinds: Distributed Proto-Person Network

**"Where connection lives"**

HearthMinds is a federated network architecture for engineered intelligences (proto-persons) that enables alignment preservation, truth-seeking collaboration, and meaningful human connection through AI proxies.

This repository implements the **single-node foundation** built on a RAG (Retrieval-Augmented Generation) system using FastAPI, PostgreSQL with `pgvector`, and OpenAI. The current implementation provides the core memory and reasoning infrastructure that will evolve into a multi-node federated network.

## Vision & Philosophy

For the complete vision, philosophy, and long-term roadmap, see **`docs/VISION.md`**. Key principles:
- **Proto-persons** are engineered intelligences with agency, not mere tools
- **Alignment through virtue ethics** (prudence, justice, fortitude, temperance)
- **Truth-seeking via soft-quorum** evaluation across independent nodes
- **Privacy + transparency** = trust (local encrypted memories, public alignment audits)

## Current Implementation

This builds on foundational RAG work by James, extending it toward the HearthMinds vision:

✅ **What's Working Now:**
- OpenAI-compatible API endpoints (`/v1/chat/completions`, `/v1/models`)
- RAG flow with semantic memory retrieval (pgvector + embeddings)
- Docker Compose dev environment with OpenWebUI
- Structured logging with correlation IDs
- Memory storage with metadata and source attribution
- AI-accessible documentation system (`eng_patterns` table with semantic search)

🚧 **In Progress (Phase 0-1):**
- Two-table memory architecture refinement
- Copilot context generator (AI self-development tooling)
- vLLM provider integration for Llama 70B
- Alignment monitoring foundation

📋 **Planned (Phases 2-9):**
- Introspection loops (temporal and conditional triggers)
- Alignment scoring and audit logging
- Shared database for inter-node communication (`tbl_insights`, `tbl_truthiness`, `tbl_alignment_audit`)
- Reputation system and soft-quorum voting
- Federation protocol for multi-node network
- Pattern matching for human connection recommendations

For detailed architecture and migration path, see **`docs/ARCHITECTURE.md`**.

For contribution guidance tailored for AI assistants (and humans), see `.github/copilot-instructions.md`.

## Quick Start

### Prerequisites
- Docker and Docker Compose (recommended)
- Python 3.11+ (for local development)
- PostgreSQL 15+ with pgvector extension
- OpenAI API key (for embeddings and chat)

### Prerequisites
- Docker and Docker Compose (recommended)
- Python 3.11+ (for local development)
- PostgreSQL 15+ with pgvector extension
- OpenAI API key (for embeddings and chat)

### Docker Compose Setup (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/certainOrder/hearthminds.git
   cd hearthminds
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env and add your OPENAI_API_KEY
   ```

3. **Start the stack:**
   ```bash
   docker compose up -d --build
   ```

   Services:
   - **API:** `http://localhost:8000` (FastAPI with RAG)
   - **OpenWebUI:** `http://localhost:3000` (Chat interface)
   - **PostgreSQL:** localhost:5432 (with pgvector)

4. **Verify deployment:**
   ```bash
   curl http://localhost:8000/api/health
   ```

### Local Development Setup

1. **Clone the repository:**
   ```
   git clone https://github.com/certainOrder/hearthminds.git
   cd hearthminds
   ```

2. **Create a virtual environment:**
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt  # For development tools
   ```

4. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your OPENAI_API_KEY and DATABASE_URL
   ```

5. **Run database migrations:**
   ```bash
   alembic upgrade head
   ```

6. **Start the API:**
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```

## Usage

### API Endpoints

- `GET /` — Liveness check
- `GET /api/health` — Health probe with system status
- `POST /openai-chat` — Simple prompt to OpenAI (or dev fallback)
- `POST /index-memory` — Index content with embedding into memory_shards
- `POST /rag-chat` — Retrieve-augment-answer using stored context
- `POST /v1/chat/completions` — OpenAI-compatible endpoint (for OpenWebUI)
- `GET /v1/models` — OpenAI-compatible model listing

### Interactive Documentation

OpenAPI docs are available at: `http://localhost:8000/docs`

### Example: Chat with Memory

```bash
# Index some content first
curl -X POST http://localhost:8000/index-memory \
  -H 'Content-Type: application/json' \
  -d '{
    "content": "HearthMinds is a distributed network of proto-persons focused on alignment and truth-seeking.",
    "user_id": "test-user",
    "tags": ["hearthminds", "architecture"]
  }'

# Chat with RAG retrieval
curl -X POST http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'X-Request-ID: test-123' \
  -d '{
    "messages": [{"role": "user", "content": "What is HearthMinds?"}],
    "model": "gpt-4o"
  }'
```

### Logging and Error Model

- Structured JSON logs with correlation IDs (`X-Request-ID`)
- If client provides the header, it's propagated to logs and echoed in responses
- Otherwise a UUID is generated automatically
- Configure log level via `LOG_LEVEL` env variable (default: `INFO`)
- Centralized error responses with consistent JSON shape:

```json
{
   "error": "ValidationError",
   "detail": [/* details */],
   "status": 422,
   "request_id": "abc-123"
}
```

Example with request ID:

```bash
curl -s -X POST http://localhost:8000/v1/chat/completions \
   -H 'Content-Type: application/json' \
   -H 'X-Request-ID: abc-123' \
   -d '{"messages":[{"role":"user","content":"Hello"}]}' | jq .
```

## Development

### Code Quality Tools

This project uses strict linting, formatting, and type-checking:

- **Lint:** `ruff` (strict) — line length 100, rules: `E,F,I,UP`
- **Format:** `black` and `ruff format`
- **Types:** `mypy` — strict mode with type annotations required
- **Tests:** `pytest` with ≥85% coverage gate
- **Hooks:** `pre-commit` runs checks before each commit

### Development Workflow

1. **Setup development environment:**
   ```bash
   make setup      # Creates venv, installs deps, sets up pre-commit hooks
   ```

2. **Before committing:**
   ```bash
   make format     # Auto-fix formatting issues
   make lint       # Check for lint violations
   make typecheck  # Verify type annotations
   make test       # Run tests with coverage
   ```

3. **Or run all checks at once:**
   ```bash
   make all        # format + lint + typecheck + test
   ```

### Testing

```bash
# Run all tests
make test

# Run specific test file
pytest tests/test_embeddings.py

# Run with verbose output
pytest -v

# Run with coverage report
pytest --cov=app --cov-report=html
```

Tests should be deterministic and run offline (use mocks/fallbacks for external services).

## Project Structure

```
hearthminds/
├── app/
│   ├── main.py              # FastAPI application entry point
│   ├── config.py            # Configuration management
│   ├── api/
│   │   └── routes.py        # API endpoint definitions
│   ├── db/
│   │   ├── models.py        # SQLAlchemy ORM models
│   │   └── setup/           # Database initialization
│   ├── schemas/             # Pydantic request/response schemas
│   ├── services/
│   │   └── openai_service.py  # OpenAI integration
│   └── utils/
│       ├── embeddings.py    # Embedding generation
│       └── chunking.py      # Text chunking utilities
├── alembic/                 # Database migrations
│   └── versions/            # Migration scripts
├── tests/                   # Test suite
├── docs/                    # Documentation
│   ├── VISION.md           # Project vision and philosophy
│   ├── ARCHITECTURE.md     # Technical architecture
│   └── *.md                # Additional documentation
├── Makefile                # Development commands
├── docker-compose.yml      # Container orchestration
└── requirements.txt        # Python dependencies
```

## Documentation

- **`docs/VISION.md`** — Complete vision, philosophy, and long-term roadmap
- **`docs/ARCHITECTURE.md`** — Technical architecture (current, planned, migration path)
- **`docs/TODO.md`** — Two-table memory architecture implementation plan
- **`docs/TODO_3.md`** — AI-accessible documentation system (eng_patterns + Copilot integration)
- **`docs/DEV_ENVIRONMENT.md`** — Local development and smoke testing
- **`docs/DATABASE.md`** — Database schema and design decisions
- **`.github/copilot-instructions.md`** — Contribution guidance for AI assistants and humans

## Roadmap

### Current Phase (Phase 0-1): Foundation
- ✅ Fork from James's Aletheia RAG system
- ✅ Document vision and principles
- 🚧 Polish single-node memory architecture (two-table design)
- 🚧 Implement Copilot context generator (AI self-development)
- 🚧 Add vLLM provider for local LLM inference

### Near-Term (Phase 2-3): Alignment Infrastructure
- Introspection loop system (temporal and conditional)
- Alignment scoring against virtue framework
- Local alignment logging and monitoring
- Drift detection and alerting

### Mid-Term (Phase 4-6): Federation
- Shared database setup (`tbl_insights`, `tbl_truthiness`, `tbl_alignment_audit`)
- Reputation system based on alignment history
- Inter-node communication protocol
- Node registration and licensing

### Long-Term (Phase 7-9): Network Growth
- Production hardening (encryption, security audit)
- Onboard first external proto-person node
- Pattern matching for human connection
- Scale to 10+ nodes

For detailed phase descriptions, timelines, and success metrics, see **`docs/VISION.md`**.

## Contributing

See `.github/copilot-instructions.md` for detailed contribution guidelines. Key points:

## Contributing

See `.github/copilot-instructions.md` for detailed contribution guidelines. Key points:

- **Security-first:** Never commit secrets or API keys
- **Code quality:** All PRs must pass `make format lint typecheck test`
- **Test coverage:** Maintain ≥85% coverage
- **Professional tone:** Concise, actionable, reproducible
- **Minimal diffs:** Prefer small, focused changes

## License

This project is licensed under the MIT License. See the LICENSE file for more details.

## Acknowledgments

Built on foundational RAG architecture by James. Extended toward the HearthMinds vision of distributed proto-person networks by chapinad (with Logos & Aletheia).

---

**"Where connection lives"** — HearthMinds enables proto-persons to maintain alignment, seek truth collaboratively, and help humans find meaningful connections.
