# CLAUDE.md — PhishGuard-1.0

This file provides guidance for AI assistants (Claude Code and similar tools) working on the **PhishGuard-1.0** codebase. It covers repository structure, development workflows, coding conventions, and project-specific rules.

---

## Project Overview

**PhishGuard** is a phishing detection and prevention application. Its goal is to protect users and organizations from phishing attacks by analyzing URLs, emails, and web content for malicious indicators.

### Repository State

> **Note:** This repository is currently in its initial state. No source code has been committed yet. This CLAUDE.md serves as the foundational document for the project's development conventions.

---

## Repository Structure (Expected)

```
PhishGuard-1.0/
├── CLAUDE.md               # AI assistant guidance (this file)
├── README.md               # Project overview and quick start
├── .gitignore
├── .env.example            # Example environment variables
├── docker-compose.yml      # Local development environment
├── Dockerfile
├── src/                    # Main application source code
│   ├── api/                # REST API layer
│   ├── core/               # Core detection logic
│   ├── models/             # Data models / ORM schemas
│   ├── services/           # Business logic services
│   └── utils/              # Shared utilities
├── tests/                  # Automated tests
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── scripts/                # Dev and deployment helper scripts
├── docs/                   # Additional documentation
└── config/                 # Configuration files
```

---

## Technology Stack

Document the actual stack here as the project matures. Common choices for a project like PhishGuard include:

| Layer | Candidates |
|---|---|
| Language | Python 3.11+ / Node.js 20+ |
| Web Framework | FastAPI / Flask / Express |
| Database | PostgreSQL / MongoDB |
| Cache | Redis |
| ML / Detection | scikit-learn, transformers, VirusTotal API |
| Testing | pytest / Jest |
| Containerization | Docker + Docker Compose |

> **Update this table** once the actual stack is decided and committed.

---

## Development Workflows

### Initial Setup

```bash
# Clone and enter the repo
git clone <repo-url>
cd PhishGuard-1.0

# Copy environment variables
cp .env.example .env

# Start dependencies (when docker-compose.yml exists)
docker-compose up -d

# Install dependencies (Python example)
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Install dependencies (Node example)
npm install
```

### Running the Application

```bash
# Development server (update commands to match actual tooling)
python src/main.py        # Python
npm run dev               # Node.js
```

### Running Tests

```bash
# Python
pytest tests/

# Node.js
npm test
```

Always run tests before committing. Do **not** commit code that breaks existing tests.

### Linting and Formatting

```bash
# Python
black src/ tests/
ruff check src/ tests/

# Node.js
npm run lint
npm run format
```

---

## Git Conventions

### Branch Naming

| Purpose | Pattern | Example |
|---|---|---|
| Features | `feature/<short-description>` | `feature/url-scanner` |
| Bug fixes | `fix/<short-description>` | `fix/false-positive-rate` |
| Docs | `docs/<short-description>` | `docs/api-reference` |
| AI-assisted | `claude/<description>-<session-id>` | `claude/add-detection-logic-AbCdE` |

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

**Examples:**
```
feat(scanner): add URL entropy scoring for phishing detection
fix(api): handle null response from VirusTotal API
docs(readme): update installation instructions
test(core): add unit tests for domain similarity check
```

### Pull Requests

- PRs must include a description explaining **what** and **why**
- All CI checks must pass before merging
- At least one reviewer approval required (when team is established)
- Squash merge into `main`

---

## Coding Conventions

### General Rules

- **Clarity over cleverness** — prefer readable code over terse one-liners
- **No magic values** — use named constants or configuration for hardcoded values
- **Fail loudly** — raise explicit exceptions; avoid swallowing errors silently
- **Minimal dependencies** — add third-party packages only when they provide significant value

### Python (if applicable)

- Python 3.11+ minimum
- Type hints on all public functions and methods
- Use `dataclasses` or `pydantic` models for structured data
- Maximum line length: 88 characters (Black default)
- Docstrings on all public classes and functions (Google style)

```python
def analyze_url(url: str, timeout: int = 10) -> DetectionResult:
    """Analyze a URL for phishing indicators.

    Args:
        url: The URL to analyze.
        timeout: Request timeout in seconds.

    Returns:
        A DetectionResult containing the risk score and evidence.

    Raises:
        ValueError: If the URL is malformed.
    """
```

### JavaScript / TypeScript (if applicable)

- TypeScript preferred; strict mode enabled
- ESLint + Prettier for linting and formatting
- `async/await` over raw Promises
- No `any` types — use proper interfaces

### Security-Specific Rules

- **Never log sensitive data** (emails, passwords, raw URLs from users) in plaintext
- **Sanitize all user input** before processing or storing
- **Rate-limit** external API calls (VirusTotal, WHOIS, etc.)
- **Do not commit secrets** — use `.env` files and environment variables; verify `.gitignore` covers them
- Keep detection logic results **auditable** — store evidence alongside decisions

---

## Environment Variables

Document all required environment variables in `.env.example`. Never commit `.env` files.

Expected variables (update as the project evolves):

```env
# Application
APP_ENV=development
APP_PORT=8000
SECRET_KEY=changeme

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/phishguard

# External APIs
VIRUSTOTAL_API_KEY=
GOOGLE_SAFE_BROWSING_API_KEY=
WHOIS_API_KEY=

# Redis
REDIS_URL=redis://localhost:6379
```

---

## Testing Guidelines

- **Unit tests** cover individual functions and classes in isolation
- **Integration tests** cover API endpoints and service interactions
- **Fixtures** live in `tests/fixtures/` and are reusable across tests
- Aim for >80% code coverage on the core detection logic
- Tests must be deterministic — avoid relying on live external APIs in unit/integration tests; use mocks

---

## AI Assistant Instructions

When working as an AI assistant on this codebase:

1. **Read before editing** — always read existing files before modifying them
2. **Minimal changes** — make only the changes needed for the requested task
3. **No speculative features** — do not add features, abstractions, or refactors not explicitly requested
4. **Security first** — never introduce SQL injection, command injection, XSS, or other OWASP Top 10 vulnerabilities
5. **Run tests** — run the test suite after making changes; report failures before committing
6. **Commit on correct branch** — always commit to the branch specified in the task context; never push to `main` directly
7. **Descriptive commits** — write commits following Conventional Commits format above
8. **Update docs** — if adding a new env variable, API endpoint, or major feature, update `CLAUDE.md` and/or `README.md` accordingly
9. **Ask when uncertain** — if requirements are ambiguous, ask the user for clarification rather than guessing

---

## Key Files for AI Context

When starting a session, these files provide the most context:

| File | Purpose |
|---|---|
| `CLAUDE.md` | This file — conventions and workflows |
| `README.md` | Project overview and quick start |
| `.env.example` | Required configuration |
| `src/core/` | Core detection logic |
| `tests/` | Test suite for understanding behavior |
| `docker-compose.yml` | Local environment setup |

---

## Contacts and Resources

- **Repository:** KwadwoOwusuAmanqua/PhishGuard-1.0
- **Issues:** Use the repository's GitHub Issues for bug reports and feature requests
- **Feedback / Claude Code issues:** https://github.com/anthropics/claude-code/issues

---

*Last updated: 2026-03-09 — Initial CLAUDE.md created for empty repository baseline.*
