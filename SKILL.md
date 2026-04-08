---
name: uv
description: Use uv for Python package, environment, script, project, tool, and Python-version workflows. Trigger when Codex needs to run Python commands, install or manage Python dependencies, create or sync Python virtual environments, execute one-off Python scripts with dependencies, run Python CLI tools, replace direct pip/pipx/virtualenv/pyenv usage, or work in uv-managed projects with pyproject.toml and uv.lock.
---

# uv

## Overview

Prefer `uv` for Python tooling when it is available. It is a fast Python package and project manager that can replace common `pip`, `pipx`, `virtualenv`, `pip-tools`, `pyenv`, and `twine` workflows.

## Command Selection

Use the smallest uv workflow that matches the task:

- Existing uv project: run commands with `uv run ...`; add dependencies with `uv add ...`; sync from lock state with `uv sync`; refresh the lockfile with `uv lock`.
- New project: use `uv init <name>` or `uv init` in the target directory, then `uv add ...` and `uv run ...`.
- One-off script: prefer `uv run --with <package> script.py` for temporary dependencies, or `uv add --script script.py <package>` when dependencies should be stored in inline script metadata.
- Python CLI tool: use `uvx <tool> ...` for one-shot execution; use `uv tool install <tool>` only when the executable should persist across sessions.
- Virtual environment compatibility: use `uv venv` and `uv pip ...` when a task explicitly needs a pip-compatible venv flow or when existing project conventions are based on requirements files.
- Python version management: use `uv python install <version>` and `uv python pin <version>` when the task requires a specific interpreter version.

## Working Rules

- Check whether `uv` is installed with `command -v uv` or `uv --version`. If it is missing, either use the repository's existing tooling or install uv only when installation is appropriate for the environment and the user has not constrained tooling.
- Respect existing repository conventions. If a repo already has `uv.lock`, `.python-version`, or uv settings in `pyproject.toml`, stay within uv unless there is a specific reason not to.
- Do not run bare `pip install` for ad hoc tooling when `uvx`, `uv run --with`, or `uv pip install` is suitable.
- Avoid mutating project metadata for throwaway work. Use `uv run --with` or `uvx` when dependencies are only needed for a single command.
- Do not activate virtual environments in long-lived shell state. Prefer explicit commands such as `uv run pytest` or `uv pip install --python .venv ...`.
- Before changing dependency files, inspect `pyproject.toml`, `uv.lock`, `requirements*.txt`, and project docs to choose the least surprising command.

## Common Commands

```bash
uv run python script.py
uv run --with requests python script.py
uv add --script script.py requests
uvx ruff check .
uv add httpx
uv add --dev pytest
uv sync
uv lock
uv venv
uv pip install -r requirements.txt
uv pip sync requirements.txt
uv python install 3.12
uv python pin 3.12
```

## Troubleshooting

- If `uv run` cannot find a command, confirm the dependency is in the project or pass it with `--with`.
- If a dependency resolution fails, read the unsatisfiable package/version message before changing constraints.
- If an environment is stale, run `uv sync` in uv projects instead of deleting `.venv` first.
- If using requirements files, prefer `uv pip compile` and `uv pip sync` for reproducible pip-compatible workflows.
