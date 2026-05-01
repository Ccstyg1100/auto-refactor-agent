# Auto Refactor Agent

An **OpenCode‑compatible** autonomous agent that scans a Python codebase for
`# TODO` comments, generates a refactoring suggestion using a language model,
creates a new Git branch, applies the changes and opens a Pull Request.

The project is deliberately small so you can run it locally with the
provided `main.py` entry point.

## Features

* **Repository scanning** – walks the repository and collects TODO items.
* **LLM‑driven suggestion** – uses the `openai` API (or any compatible model)
  to generate a concrete code change for each TODO.
* **Git automation** – creates a branch, applies the edits via `git apply`
  and pushes the branch.
* **PR creation** – optional integration with the `gh` CLI to open a PR.

## Quick start

```bash
# 1. Clone the repo (or copy the files into your own project)
git clone <your-repo>

# 2. Create a virtual environment
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set your OpenAI (or compatible) API key
export OPENAI_API_KEY=sk-...   # Windows: set OPENAI_API_KEY=sk-...

# 5. Run the agent on the current directory
python main.py .
```

The script will output a summary of found TODOs, the generated patches and the
Git commands it executed.  Adjust the `MAX_TOKENS` constant in `agent.py` if
you need longer completions.

## Configuration

* `OPENAI_API_KEY` – required for LLM calls.
* `BASE_BRANCH` – the branch you want to branch off of (default `main`).
* `PR_TITLE` – default title for the generated PR.

The agent can be extended to handle other comment markers, run tests before
creating a PR, or integrate with alternative LLM providers.
