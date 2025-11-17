# Copilot/LMM Contributor Instructions

This document sets expectations for AI assistants (and humans) contributing to this repository. The goals are: professionalism, security, maintainability, and a consistent developer experience.

## Operating Principles
- Be explicit: state assumptions briefly when details are missing; prefer safe defaults.
- Professional tone: concise, actionable, reproducible steps.
- Security-first: never commit secrets or call external services unless explicitly required.
- Least-change: prefer minimal diffs that satisfy the requirement and preserve style.
- Reproducible: ensure changes build, lint, typecheck, and test before submitting.

## Code Quality Gates
- Lint: `ruff` (strict) — line length 100, rules: `E,F,I,UP`.
- Format: `black` and `ruff format`.
- Types: `mypy` — strictish; ignore missing imports is allowed.
- Tests: `pytest` with coverage gate (≥85%).
- Hooks: pre-commit must pass locally.

Use the Makefile:
```bash
make setup      # venv + dev deps + hooks
make format     # ruff --fix + ruff format + black
make lint       # ruff check
make typecheck  # mypy
make test       # pytest with coverage gate
```

## Project Conventions
- Language: Python 3.11.
- Framework: FastAPI + SQLAlchemy 2.0 typed ORM + pgvector.
- Config via `.env` (do not commit real secrets). See `.env.example`.
- DEV fallbacks: keep deterministic fallbacks for embeddings/chat to enable offline tests.
- SQLAlchemy models: use `Mapped[...]` annotations and `DeclarativeBase`.
- Public APIs: avoid breaking changes; document behavior in `README.md` and docs.

## Security & Secrets
- Never commit API keys, tokens, or credentials.
- Respect `.gitignore`; do not add secret files.
- For examples, use placeholders and document required env variables.
- No network calls in tests unless explicitly requested; prefer mocks/fallbacks.

## Testing Guidance
- Tests should be deterministic, isolated, and run offline.
- Use dependency overrides and dummy sessions for DB access.
- Cover happy paths and 1–2 edge cases; keep tests fast.
- Ensure total coverage ≥85% and that tests pass locally before committing.

## Development Philosophy: TDD & SOLID Principles

This project follows Test-Driven Development (TDD) and SOLID design principles. When implementing new features or refactoring:

### Test-Driven Development (TDD)
1. **Write tests first** — Before implementing functionality, write failing tests that define expected behavior
2. **Implement minimally** — Write just enough code to make tests pass
3. **Refactor** — Clean up implementation while keeping tests green
4. **Iterate** — Repeat cycle for each new piece of functionality

### SOLID Principles
- **Single Responsibility** — Each class/function should have one clear purpose
- **Open/Closed** — Open for extension, closed for modification
- **Liskov Substitution** — Subtypes must be substitutable for base types
- **Interface Segregation** — Many specific interfaces better than one general
- **Dependency Inversion** — Depend on abstractions, not concretions

### Boolean-Based Validation Testing Pattern

A core pattern used throughout this codebase for idempotent operations with clear success/failure indicators:

**Pattern Structure:**
```python
def action_x():
    """Perform action, validate result, return boolean success indicator."""
    # 1. Perform action
    do_thing()
    # 2. Validate result independently
    success = validate_thing_done()
    # 3. Log result
    log_result("action_x", success)
    return success
```

**Key Principles:**
1. **Separation of Concerns**
   - Action: Performs the operation
   - Validation: Checks the result independently (hard validation, no retries)
   - Logging: Documents the outcome

2. **Clear Boolean Results**
   - Every operation returns `True` or `False`
   - No ambiguous states or partial successes
   - Fail fast, fail hard

3. **Independent Validation**
   - Validation methods should be deterministic
   - Each validation checks one specific thing
   - No mixing action and validation logic

**Implementation Example:**
```python
def validate_postgres_stopped(self) -> bool:
    """Check if PostgreSQL service is stopped."""
    result = self.executor.run_command(
        "/usr/bin/systemctl is-active postgresql",
        use_sudo=True
    )
    return result.stdout.strip() in ["inactive", "unknown"]

def stop_postgres(self) -> bool:
    """Stop PostgreSQL service."""
    logger.info("Stopping PostgreSQL service...")
    # Perform action
    result = self.executor.run_command(
        "/usr/bin/systemctl stop postgresql",
        use_sudo=True
    )
    # Validate result
    success = self.validate_postgres_stopped()
    # Log result
    logger.info(f"PostgreSQL service stop {'succeeded' if success else 'failed'}")
    return success
```

**Benefits:**
- **Clarity:** Each operation has clear success/failure state
- **Testability:** Easy to verify outcomes without mocks
- **Debugging:** Failures are immediately apparent
- **Independence:** Validation is separate from action

**When to Use:**
- System administration tasks
- Database operations
- Infrastructure setup
- Configuration management
- Any idempotent operation

**Anti-Patterns to Avoid:**
- ❌ Mixing action and validation
- ❌ Retrying in validation methods
- ❌ Returning non-boolean results
- ❌ Skipping validation steps
- ❌ Validating multiple things at once

**Remember:** If you can't clearly validate the result, rethink the action's scope.

*Note: This pattern is stored in the `eng_patterns` database table and will be available via semantic search once the Copilot context generator is implemented (see FEATURE_002_AI-Accessible_Documentation_System.md).*

## Branching & Commits
- Use feature branches; keep commits scoped and messages descriptive.
- Reference the feature or fix in the commit message.
- After edits: run `make format lint typecheck test`.

## Docker & Dev Env
- For full stack use:
```bash
cp .env.example .env
make compose-up      # start db, api, openwebui
make compose-logs    # tail logs
make compose-down    # stop and clean volumes
```

## File/Folder Hygiene
- Do not create top-level clutter; place docs under `docs/`.
- Tests under `tests/`, not mixed with app code.
- Prefer small, well-named modules and functions.

## Acceptable Dependencies
- Keep dependencies minimal and pinned via `requirements.txt` and `requirements-dev.txt`.
- Before adding a dep, justify the need and consider stdlib alternatives.

## When Details Are Missing
- Make 1–2 reasonable assumptions; note them in the PR description.
- Prefer reversible changes; avoid large refactors without prior plan/docs.

## PR Checklist (must pass)
- [ ] Code compiles; no syntax/type errors
- [ ] `make format lint typecheck test` all pass locally
- [ ] No secrets or hardcoded credentials
- [ ] Updated docs/tests as needed
- [ ] Minimal, focused diff; aligned with repo conventions

## Out of Scope / Do Not Do
- No speculative features without a plan
- No disabling/relaxing lints or coverage gates to pass checks
- No pushing broken builds

## Contacts
- Repository: this doc + `README.md` + `docs/` are the source of truth
- For ambiguity, prefer comments/docs and minimal, reversible changes
