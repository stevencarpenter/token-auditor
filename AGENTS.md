# token-auditor

token-auditor is a Python CLI that prints token counts and estimated USD cost for one local Codex, Claude Code, or OpenCode session. It reads Codex rollout JSONL files, Claude project JSONL files, or the OpenCode SQLite database, and prices each turn from the rate tables in `src/token_auditor/core/constants.py`. `README.md` describes the flags, session discovery, the output schema, and the token semantics of each provider. Read it before you change parsing or output.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only. CI fails when the symlink is missing or wrong.

## Commands

    uv sync --group dev        # install the dev tools
    uv run ruff check .        # lint
    uv run ruff format .       # format; CI runs ruff format --check
    uv run ty check .          # type check
    uv run pytest -v           # tests; fails below 100% branch coverage
    uv run token-auditor --provider claude --cwd "$PWD"   # audit the latest local session

CI (`.github/workflows/ci.yml`) runs the four checks and `--help` for `token-auditor` and `codax`. `ruff check --fix` does not format.

## Layout

- `src/token_auditor/core/`: pure logic. `codex.py`, `claude.py`, and `opencode.py` parse one provider each. `pricing.py` resolves a model to a rate and computes costs. `constants.py` holds every rate table and alias. `render.py` formats text and JSON. `types.py` holds the record types.
- `src/token_auditor/shell/io_adapters.py`: filesystem, environment, and terminal access.
- `src/token_auditor/main.py`: CLI arguments and orchestration. `token-auditor` and `codax` both call `main`.
- `tests/`: one test file per core module, plus `test_cli_integration.py`. Tests build session files and SQLite databases in `tmp_path`.

## Pricing changes

Most changes add or correct a model rate. Rates are USD per 1M tokens.

- Add the rate to `TOKEN_PRICING_USD_PER_1M` under its provider. A Claude model can also need a `[1m]` entry in `MODEL_PRICING_ALIASES`, a prefix in `MODEL_PRICING_PREFIX_ALIASES`, and rows in `LONG_CONTEXT_PRICING_USD_PER_1M` and `FAST_MODE_PRICING_USD_PER_1M`. A Codex model can need rows in `CODEX_FAST_MODE_MULTIPLIER` and `CODEX_ULTRAFAST_MODE_MULTIPLIER`.
- Put a longer prefix before a shorter one in `MODEL_PRICING_PREFIX_ALIASES`. `resolve_pricing_model` returns the first match. If `claude-opus-5` came first, a dated Opus 5.5 ID such as `claude-opus-5-5-<date>` would price at Opus 5 rates.
- Cite the vendor pricing page in a comment next to a new or changed rate.
- Keep the rates of retired models. Old session logs still name them. Mark them retired in a comment.
- Add a test in `tests/test_pricing.py` or the provider test file that asserts the new cost.
- Update the bare aliases (`opus`, `sonnet`, `haiku`, `fable`) only when the vendor changes what the alias resolves to.

## Rules

- Keep `core/` free of I/O. Put filesystem, environment, and terminal access in `shell/io_adapters.py`.
- The package has no runtime dependencies (`dependencies = []` in `pyproject.toml`). Use the standard library.
- Do not commit real session logs, prompts, or credentials. Build test data in `tmp_path`.
- Update `README.md` when a flag, an exit code, or an output field changes.
- Do not edit the version by hand. Each PR merged to `main` makes `.github/workflows/release.yml` write a UTC date version (`YYYY.MM.DD`, then `.postN`) into `pyproject.toml` and `src/token_auditor/__init__.py`, tag it, and publish a GitHub Release.

## Code style

Python 3.14 and `uv`. Ruff line length is 180. Write Google-style docstrings with typed `Args:` and `Returns:` sections, and a `Raises:` section when an exception is part of the behavior. No tool checks the docstrings.
