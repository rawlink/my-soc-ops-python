# Project Guidelines

## Development Checklist

Before committing any changes, ensure:

- [ ] `uv run ruff check .` passes with no errors
- [ ] `uv run pytest` passes
- [ ] Code follows Python conventions (snake_case, type hints)
- [ ] No unused variables or imports

## Overview

**Soc Ops** is a Social Bingo game built with Python (FastAPI + Jinja2 + HTMX). Players find people who match questions to mark squares and get 5 in a row.

## Architecture

- `game_logic.py` — pure functions (board generation, bingo detection) — no side effects
- `game_service.py` — `GameSession` state machine (START → PLAYING → BINGO)
- `main.py` — thin FastAPI routes returning HTMX partials from `templates/components/`
- `models.py` — frozen Pydantic models (`ConfigDict(frozen=True)`)
- Session state: server-side dict + signed cookies (SessionMiddleware)

## Conventions

- Python 3.13+, type hints on all signatures, snake_case everywhere
- Ruff: line-length 88, rules `E, F, I, N, W, ANN, ARG` (see `pyproject.toml`)
- CSS: custom utilities in `app/static/css/app.css` — see `.github/instructions/css-utilities.instructions.md`
- No external CSS/JS frameworks beyond HTMX
