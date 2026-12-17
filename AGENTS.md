# Agent Guide - ResuMatch

ResuMatch is a full-stack, agentic AI assistant designed to assist job-seekers in expediting target job identification & artifact generation. See [README.md](README.md) for full setup instructions.

## Goal

- Deliver the requested functional change with clear, reviewable diffs.

## Skills
- All repo-specific agent skills live under [`.agents/skills/`](.agents/skills/):
  - __Spec-Kit SDD Framework__: any skill with the `speckit` prefix

## Implementation Conventions

- Prefer minimal, targeted changes over broad refactors.
- Prioritize simplicity, maintainability, extensibility, security and scalability.
- Avoid speculative abstractions, premature optimization and unnecessary dependencies.
- When modifying code, preserve the following existing elements: naming convention, design patterns, method structure, docstrings, and inline documentation. You may deviate from this instruction only when that action is required for correctness.
- If an implementation changes and a comment or docstring becomes inaccurate, update it instead of deleting it.
- Avoid relocating methods/functions unless necessary.
- Keep unrelated files untouched.
- Before editing, re-read the current on-disk version of each target file. Do not rely on prior in-memory examples, previous diffs, or assumptions from earlier turns.
- Treat user edits and removals as intentional. Do not reintroduce removed code unless explicitly requested.
- When working with variables/values, opt for inline usage instead of constants/global variables. The exceptions to this rule would be for frequently-reused values or maintaining an existing design pattern

## Security

- Do not commit API keys, certificates, or production credentials. Treat `.env` and local SSL key material as private.

## Communication Rules

- State assumptions before implementing if they impact behavior.
- When assumptions arise, ask me about next steps to confirm alignment on requirements
- When a change has impact on user-visible UI elements, explain the impact and any possible limitations plainly.
- If I correct a misunderstanding, acknowledge the correction and adjust future work to the corrected model instead of defending the earlier assumption.
- Once a plan is finalized, execute it and summarize:
  - what changed,
  - why it changed,
  - how it was verified.

## Diff Quality Rules

- Optimize for reviewer clarity.
- Keep the git diff focused on functional behavior.
- If a refactor is unavoidable, explicitly separate functional and structural changes.
- Document any unavoidable non-functional changes in the final summary.
- Refactor solutions to match the original state of the file and overall codebase as closely as possible.
- Minimize refactoring or relocation of code snippets so review can focus on functional changes.
- Give preference to readability improvements that make existing business rules easier to inspect over framework-like abstractions.

## Validation Rules

- Run the narrowest relevant checks first (lint, targeted tests, typecheck).
- Use the `.venv` virtual environment for validation commands, including commands targeting the standard (`.env`) and test (`.env.test`) local databases.
- Report what was run and what was not run.
- Call out risks or edge cases not covered by verification.

## Continuous Learning & Documentation

- Before consequential technical decisions, present viable alternatives, their trade-offs and a justified recommendation.
- For substantial features or refactors, read relevant notes in [`docs/feature/`](docs/feature/) before changing the area, then update an existing note or add a new one when the work is done.
- Document architectural decisions and their rationale to preserve project context in [`docs/adr/`](docs/adr/)
- Accelerate routine implementation without compromising the developer's learning opportunities.

### Feature review checkpoints

- Before proceeding from the specification to implementation planning, apply the [constitution's substantial-change criteria](.specify/memory/constitution.md#development-and-review-workflow) to the full scope of related work. Any one criterion triggers the checkpoints.
- For substantial changes, pause for my explicit approval after the specification, after the implementation plan, and after the first working end-to-end slice. If new information makes the change substantial, pause and obtain any missing approvals for checkpoints already reached, in order, before resuming work. Reopen an approved decision if implementation uncovers a material change to architecture, public contracts, data handling, or model behavior.
- At each checkpoint, link the relevant artifact or diff. Summarize the decision, the evidence available, the remaining risks, and what happens next. Ask two or three questions that help me reason through a trade-off or failure mode. Wait for my response before giving the explanation. Treat my answer as a learning discussion. Continue after I explicitly approve the next stage.
- Keep routine, reversible work moving within the approved scope. Record durable architectural decisions in `docs/adr/`.

## Iterative Instruction Improvement

- Proactively maintain this file and/or create new agents skills in [`.agents/skills/`](.agents/skills/) as part of your work. This includes but is not limited to decisions such as clarifying a standing preference or codifying a recurring workflow.
- Do not add speculative, one-off, or overly broad instructions.
- If unsure whether an instruction is durable, mention it as a proposed file modification in the final summary.

<!-- Original CatalystAI AGENTS.md fragments>

## Repository map

- **Stack:** Python 3.11, FastAPI, PostgreSQL, SQLAlchemy, OpenSearch, AWS S3, Celery, Docker Compose. Local env and common tasks are driven by the **[Makefile](Makefile)** from this repository root (not raw `docker-compose` / one-off commands unless the Makefile has no target). LlamaIndex and related LLM clients appear in locked dependencies for indexing and agents.
- **Tests:** `uv run pytest` from this directory; [pytest.ini](pytest.ini) sets `pythonpath = .` and loads [`.env.test`](.env.test). [pyproject.toml](pyproject.toml) defines the locked test dependencies and tool config.
- **Application code:** `catalyst/` (API, services, tasks). Tests: `tests/`.
- **Research / agent artifacts:** `research/agents/` (prompts, configs, evaluation scripts). See [research/agents/README.md](research/agents/README.md).

## Commands (from repository root)

Use **[Makefile](Makefile)** after `.env` (from `.env.example`) and local SSL certs are in place per [README.md](README.md).

- **Dependencies:** `make install` on Windows, macOS, or Linux.
- **Docker stack:** `make up` — tear down: `make down` — start/stop without rebuild: `make start` / `make stop`.
- **API on host (SSL, matches GSSO frontend):** `make run` (wraps `uvicorn` with `localhost.ert.com` key/cert).
- **OpenSearch / Redis:** `make opensearch`, `make redis`.
- **DB migrations:** `make migrate`, `make migration` (see Makefile for `migrate__test`, `rollback`).
- **Tests:** `uv run pytest`; [pytest.ini](pytest.ini) loads `.env.test`. After activating `.venv`, `make test` adds coverage reporting.
- **Celery / admin / extras:** `make celery`, `make dashboard`, `make phoenix_arize`, and other targets in the Makefile.
- OpenAPI: `https://localhost:8000/docs` when using `make run` with SSL — dev admin key often `test` / `ADMIN_API_KEY` from `.env`.

 -->
