# kri-local-rag

Ask questions about your local PDFs with Ollama and Weaviate, offline after the first model download.

For one person on their own machine: there is no login and no multi-user setup. Status: maintained, with dependency updates from Renovate and Dependabot.

[![CI](https://github.com/KristjanHS/kri-local-rag/actions/workflows/python-lint-test.yml/badge.svg?branch=main)](https://github.com/KristjanHS/kri-local-rag/actions/workflows/python-lint-test.yml)
[![Security scans](https://github.com/KristjanHS/kri-local-rag/actions/workflows/security_scans.yml/badge.svg?branch=main)](https://github.com/KristjanHS/kri-local-rag/actions/workflows/security_scans.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/KristjanHS/kri-local-rag/blob/main/LICENSE)

## Quick start

Prerequisites: Docker with Docker Compose, GNU Make, and an NVIDIA GPU with the NVIDIA Container Toolkit, on Linux or WSL2. The compose file reserves every NVIDIA GPU for the Ollama container, so the stack does not start without one. About 16 GB of RAM: one question peaked at 8.4 GiB across the three containers (see Limits), and WSL2 gives Docker half the host's RAM by default.

```bash
git clone https://github.com/KristjanHS/kri-local-rag.git && cd kri-local-rag
make stack-up                                  # type "yes" at the prompt
make ingest INGEST_SRC=./example_data
```

Open `http://localhost:8501` and ask what year the Juniper Point lighthouse was built. The first `make stack-up` builds the app image and pulls the Weaviate image, the Ollama image and the default LLM.

## What it does

- Ingests PDF and Markdown files into a local Weaviate index. `make ingest` reads `./data` by default; `INGEST_SRC` can point it at another folder under `data/` or `example_data/`, the only two document folders mounted into the app container.
- Answers questions in a Streamlit web UI, or in a CLI (`make cli`, `make ask`) that runs from the local Python setup in the dev docs.
- Streams the answer token by token from a local Ollama model.

## How it works

1. Ingest splits each document into 800-character chunks with 100 characters of overlap.
2. The app embeds each chunk with `sentence-transformers/all-MiniLM-L6-v2` and stores text and vector in Weaviate.
3. A question is embedded the same way. Weaviate runs a hybrid search (BM25 keywords and vector similarity, weighted 50/50) and returns 60 candidates.
4. A cross-encoder (`cross-encoder/ms-marco-MiniLM-L-6-v2`) re-scores the 60 and keeps the top 3.
5. Those 3 chunks go into the prompt for the Ollama LLM (`gemma4:e4b-it-qat` by default).

Weaviate runs with its vectorizer module off. The app computes every vector itself, which keeps ingest and query on the same embedding model and leaves Weaviate with no model to load.

Service operations and troubleshooting: [docs/operate/docker-management.md](docs/operate/docker-management.md).

## How it was built

Coding agents wrote the code; I reviewed it and steered. The agents changed over time: Cursor (`.cursor/rules/`), Codex (`.codex/`), Gemini CLI and Gemini Code Assist (`gemini.md`, `.gemini/`), Continue with open-weight models (`Continue_AI_coder/`) and Claude Code (`CLAUDE.md`, `.claude/rules/`), with `AGENTS.md` as the shared brief. Their config files stay tracked as they were used. One agent change I reverted: a Claude Code session deleted these configs as retired ([`a049f09`](https://github.com/KristjanHS/kri-local-rag/commit/a049f09)), and I restored them ([`a8a86a8`](https://github.com/KristjanHS/kri-local-rag/commit/a8a86a8)) because they record how the project was built. Bigger changes began as a written plan. The plans are in [docs/plans/](docs/plans/), with finished ones under `archive/`. The method that grew out of this project is published, cleaned up, as [claudeconf](https://github.com/KristjanHS/claudeconf).

## Tests

```bash
make uv-sync-test SYNC_EXTRA="--extra cpu"     # once: creates .venv, needs uv
make unit
```

Tests per suite (`pytest --collect-only`): unit 52, integration 10, E2E 2, UI 1.

CI runs Ruff lint, Pyright, the unit tests and Deptry on pull requests to `main` or `dev`, on pushes to `main`, and weekly. Every pull request also runs CodeQL and Semgrep. `uv audit` and Trivy run weekly and on pull requests that touch dependencies or Docker files. Setup, suites and the CI flow: [docs/dev_test_CI/README.md](docs/dev_test_CI/README.md).

## Limits

- One question peaked at 8.4 GiB of RAM across the three containers, 7.7 GiB of it Ollama with the model on an NVIDIA GPU (`docker stats`). The app container itself runs on CPU only.
- After the first `make stack-up`, the images take 10.8 GB of disk and the model 6.1 GB (`docker image ls`, `ollama list`). Of the 10.8 GB, 8.6 GB is the pulled Ollama and Weaviate images and 2.2 GB the app image, built locally.
- The embedding and re-ranking models download from Hugging Face once, into the `hf_cache` Docker volume, so the first ingest and the first question need network access.
- The LLM context window defaults to 8,192 tokens (`OLLAMA_CONTEXT_TOKENS` in `backend/config.py`).
- Integration, E2E and UI tests (13 of 65) run only locally, never on GitHub CI. The two E2E tests and three of the integration tests need Weaviate or Ollama running.

## License

MIT, see `LICENSE`.
