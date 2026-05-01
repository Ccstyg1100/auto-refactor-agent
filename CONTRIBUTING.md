# Contributing to Auto Refactor Agent

Thank you for considering a contribution! This repository is purposely tiny so
that it can serve as a **reference implementation** for the MiMo token‑plan
assessment.  Below are the recommended steps to keep the project aligned with
the evaluation criteria.

## How to contribute

1. **Fork the repository** on GitHub.
2. **Create a feature branch** (`git checkout -b feature/your‑idea`).
3. Make your changes – preferably **single‑purpose commits** (e.g., "Add linting step").
4. Run the CI locally (`git push && gh workflow run CI`) to ensure the linter
   passes.
5. Open a Pull Request targeting the `main` branch of the upstream repo.

## Areas that improve token‑plan evaluation

* **New comment markers** – support `# FIXME`, `# NOTE` or language‑specific tags.
* **Parallel scanning** – use `concurrent.futures` to scan many files at once;
  this reduces runtime for large monorepos and demonstrates scalability.
* **Test suite** – add unit tests for `_find_todos` and `_generate_patch`
  (mock the LLM call).  A solid test coverage signals production readiness.
* **Metrics reporting** – emit a JSON summary (`tokens_used`, `todos_fixed`)
  after each run; the summary can be uploaded as an artifact in the CI workflow.

## Development setup

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r auto_refactor_agent/requirements.txt
pip install ruff           # Linting
```

## License

This project is licensed under the MIT License – see the `LICENSE` file.
