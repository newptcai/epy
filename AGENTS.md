# Repository Guidelines

## Project Structure & Module Organization
The Python package lives under `src/epy_reader`, with feature-specific modules grouped under `ebooks/`, `speakers/`, and `tools/`. The CLI entry point resolves through `epy_reader.__main__`, and shared helpers sit in `epy_reader/utils.py`. End-to-end behavior is verified in `tests/`, which mirrors reader utilities and text parsing logic. Generated assets land in `build/` when packaging; keep long-lived resources such as screenshots in the repository root.

## Build, Test, and Development Commands
- `make dev` — install Poetry-managed dependencies for local work.
- `make check` — run `mypy` on `src/` (skips `tools/`) to keep types aligned.
- `make tests` — execute `pytest -vv` across the suite.
- `make format` — apply `isort` then `black` (100-char lines) to `src/`.
- `make coverage` — collect HTML coverage via `coverage run` and serve it under `htmlcov/`.
- `poetry run epy <book.epub>` — launch the reader using the current checkout.

## Coding Style & Naming Conventions
Use four-space indentation and keep modules, functions, and files in `snake_case`. Follow Black’s defaults (100-column wrap) and run `isort` before `black` to maintain import order. Favor explicit type hints; new code should satisfy the strict-optional `mypy` configuration. Avoid editing files inside `src/epy_reader/tools/` unless you understand their build-time role—the linters intentionally skip that directory.

## Testing Guidelines
Prefer descriptive test names like `test_parsing_handles_html_breaks`. When extending functionality, add targeted pytest cases under `tests/` close to related modules. Run `make tests` locally before submitting and confirm new logic appears in coverage (`make coverage`). Commit any supporting fixtures alongside their tests and keep them lightweight.

## Commit & Pull Request Guidelines
Follow the repository’s GitHub-style commit subjects, e.g., `✨ (cli): Add progress banner`. Keep subjects (≤72 chars) imperative and group related script updates. For PRs, describe the purpose, list the commands used to verify changes (`make check`, `make tests`), and link issues or drop screenshots when UI behavior changes. Note external dependencies (e.g., `mpv`, `pico2wave`) so reviewers can replicate results.
