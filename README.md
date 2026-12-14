# Codetoreum

Codetoreum runs specialized AI coding agents against a software project's GitHub issues: it picks up work items, runs Claude Code in containers to do each step, and records every step as an event you can inspect. It is for developers experimenting with agent-driven development workflows who want to see, test and replay what the agents did, and it is the successor to [Switchyard](https://github.com/tinkermonkey/switchyard), rebuilt around ports and adapters so the whole workflow can run in simulation.

It is an experiment, not a finished product: expect rough edges.

## Overview

Codetoreum is built with a hexagonal (ports and adapters) architecture and event sourcing, aiming for:
- **Testability**: Full end-to-end testing without external services via simulation mode
- **Observability**: Event sourcing provides complete audit trail
- **Extensibility**: Plugin architecture for ticket systems and LLM providers
- **Ease of Configuration**: Web-based UI with database storage

## Architecture

The system follows **Hexagonal Architecture** (Ports and Adapters) with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Primary Adapters                     │
│          (Web API, CLI, WebSocket, Webhooks)           │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                    Input Ports                          │
│    (IWorkflowService, IExecutionService, etc.)         │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│               Application Services                      │
│  (WorkflowOrchestrator, AgentScheduler, etc.)          │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                  Domain Models                          │
│  (WorkItem, Agent, Workflow, PipelineStage, etc.)      │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                   Output Ports                          │
│  (ITicketSystem, ICodingAgent, IContainer, etc.)       │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                 Secondary Adapters                      │
│  (GitHubAdapter, ClaudeCodeAdapter, DockerAdapter)     │
└─────────────────────────────────────────────────────────┘
```

## Project Structure

```
codetoreum/
├── src/
│   └── codetoreum/
│       ├── domain/          # Core business logic (pure, no dependencies)
│       ├── application/     # Application services (orchestration)
│       ├── ports/           # Port interfaces (contracts)
│       │   ├── input/       # Inbound port interfaces
│       │   └── output/      # Outbound port interfaces
│       ├── adapters/        # Adapter implementations
│       │   ├── primary/     # Inbound adapters (API, CLI, webhooks)
│       │   ├── secondary/   # Outbound adapters (GitHub, Docker, Claude Code)
│       │   └── testing/     # In-memory/mock adapters for simulation
│       └── infrastructure/  # Cross-cutting concerns (logging, events, resilience)
├── tests/
│   ├── unit/               # Unit tests (domain models)
│   ├── integration/        # Integration tests (with mock adapters)
│   └── simulation/         # Full workflow simulation tests
├── frontend/               # Web dashboard (React, Vite)
├── scenarios/              # Simulation scenarios
└── documentation/          # Design documentation
    ├── architecture/       # Architecture specifications
    ├── implementations/    # Implementation guides and production bootstrap
    └── templates/          # Documentation templates
```

## Quick Start

### Prerequisites

- Python 3.11+
- Poetry (dependency management)
- Docker (for containerized agent execution)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/tinkermonkey/codetoreum.git
   cd codetoreum
   ```

2. **Install dependencies**:
   ```bash
   poetry install
   ```

3. **Set up pre-commit hooks**:
   ```bash
   poetry run pre-commit install
   ```

4. **Run tests**:
   ```bash
   poetry run pytest
   ```

### Configuration

1. **Copy environment configuration**:
   ```bash
   cp .env.example .env
   ```

2. **Configure environment variables**:

   Edit `.env` and set the required values:

   **IMPORTANT for Production**: Generate a secure secret key for JWT authentication:
   ```bash
   python -c 'import secrets; print(secrets.token_urlsafe(64))'
   ```

   Then set in your `.env` file:
   ```bash
   CODETOREUM_SECRET_KEY=<generated-secret-key>
   CODETOREUM_ENV=production
   ```

   Without a persistent secret key in production, all JWT tokens will be invalidated on server restart.

   `.env.production.example` documents every variable a production deployment needs (GitHub token or GitHub App, Claude credentials). Check them with:
   ```bash
   poetry run codetoreum validate-credentials
   ```

### Run it

**In simulation** (no GitHub, Claude or Docker needed): mock adapters stand in for them, so you can watch a whole workflow run.
```bash
poetry run codetoreum simulation-server --scenario demo --port 8000
```
`codetoreum simulation-server --help` lists the scenarios and options.

**Against real services**, with Docker Compose (the orchestrator on port 8000, plus PostgreSQL, Redis, Elasticsearch and an OpenTelemetry collector):
```bash
docker-compose up -d
```
or the server alone, with those services already running:
```bash
poetry run codetoreum-server --host 127.0.0.1 --port 8000
```
The REST API takes a JWT bearer token (`Authorization: Bearer <token>`). Deployment details are in `documentation/deployment/README.md`, and GitHub App setup in `documentation/deployment/GITHUB_APP_SETUP.md`.

**The web dashboard**, against an API on `http://localhost:8000`:
```bash
cd frontend
npm install
npm run dev    # http://localhost:3010
```

### Development Setup

1. **Activate virtual environment**:
   ```bash
   poetry shell
   ```

2. **Run linters**:
   ```bash
   # Format code
   poetry run black .

   # Lint with ruff
   poetry run ruff check .

   # Type check with mypy
   poetry run mypy src/
   ```

3. **Run tests with coverage**:
   ```bash
   poetry run pytest --cov=src --cov-report=html
   ```

## Development Workflow

### Code Quality Standards

- **Domain Layer**: 100% test coverage required
- **Application Layer**: 90% test coverage target
- **Overall Project**: 80% minimum coverage

### Linting and Formatting

This project uses:
- **Black**: Code formatting (line length: 100)
- **Ruff**: Fast Python linter with multiple rule sets
- **MyPy**: Static type checking
- **Pre-commit**: Automated checks before commits

All tools are configured in `pyproject.toml`.

### Testing

```bash
# Run all tests
poetry run pytest

# Run specific test categories
poetry run pytest -m unit
poetry run pytest -m integration
poetry run pytest -m simulation

# Run with coverage report
poetry run pytest --cov=src --cov-report=term-missing
```

### Test Markers

- `@pytest.mark.unit`: Unit tests for isolated components
- `@pytest.mark.integration`: Integration tests with external dependencies
- `@pytest.mark.simulation`: Full workflow simulation tests
- `@pytest.mark.slow`: Tests that take significant time
- `@pytest.mark.contract`: Contract tests for adapter implementations

## Key Design Principles

### 1. Hexagonal Architecture
- **Domain layer** contains pure business logic with no external dependencies
- All external interactions go through **port interfaces**
- **Adapters** are swappable implementations

### 2. Event Sourcing
- All state changes emit domain events
- Complete audit trail for debugging and replay
- Events stored in Elasticsearch; Redis carries the event bus and locks

### 3. Testability
- **Simulation mode** allows full end-to-end testing without external services
- Mock adapters for ticket systems, LLMs, containers
- Time manipulation for fast-forwarding simulations

### 4. Security Model
Containerized agents have:
- ✅ Internet access
- ✅ Mounted project files (read/write or read-only)
- ✅ Project-level environment variables
- ❌ No git credentials or SSH keys
- ❌ No GitHub credentials
- ❌ No Docker socket access

**Implication**: The orchestrator handles all git operations (clone, commit, push).

## Documentation

See `documentation/` for complete architecture and implementation documentation:

- **Architecture Documentation**: `documentation/architecture/overview.md` - Complete system design
- **Domain Models**: `documentation/architecture/domain/models.md` - Domain model specifications
- **Port Specifications**: `documentation/architecture/ports/` - Input and output port interfaces
- **Production Bootstrap**: `documentation/implementations/production-bootstrap.md` - Production bootstrap wiring guide
- **Simulation Framework**: `documentation/implementations/simulation/` - Simulation and testing documentation

## Technology Stack

- **Language**: Python 3.11+
- **Web Framework**: FastAPI
- **ORM**: SQLAlchemy
- **Databases**: PostgreSQL (config), Elasticsearch (event store), Redis (event bus and locks)
- **Container Runtime**: Docker
- **Testing**: pytest, pytest-asyncio, testcontainers
- **Linting**: ruff, black, mypy
- **Dependency Management**: Poetry

## Contributing

Issues and pull requests are welcome at [tinkermonkey/codetoreum](https://github.com/tinkermonkey/codetoreum/issues). For a change:

1. Create a feature branch
2. Write tests first (TDD approach)
3. Implement functionality
4. Ensure all tests pass and coverage meets standards
5. Run linters and formatters
6. Submit pull request

## License

MIT. See [LICENSE](LICENSE).
