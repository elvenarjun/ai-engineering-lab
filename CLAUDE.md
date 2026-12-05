# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **public** AI engineering portfolio for a senior integration engineer (Java/Spring, SAP, AWS EKS) moving into AI engineering. Everything committed here is visible to anyone: keep it portfolio-quality and never commit personal details beyond what is already in `README.md`.

## Layout

The repo is a collection of independent learning projects, not one application:

- `01-claude-api-basics/`: Claude Messages API, prompting, streaming, tool calls
- `02-mcp-server/`: an MCP server exposing an integration-style backend to Claude
- `03-rag/`: ingestion, embeddings, retrieval pipeline
- `04-tool-agent/`: an agent that calls tools in a loop, with guardrails

Conventions:
- New projects use the next `NN-kebab-topic` folder name and start with a `README.md` stating the goal, what is being learned, and the stack.
- Each project is self-contained: it has its own dependency manifest (`pyproject.toml` for Python, `pom.xml` for Java). Nothing is shared between projects through imports.
- When a project is added or its status changes, update the projects table in the root `README.md`.
- The root `README.md` also holds the learning roadmap (Anthropic Academy + AWS fundamentals → AWS GenAI Developer Pro → TOGAF); keep project work aligned with it.

## Configuration and secrets

Configuration is read from environment variables loaded from a local `.env`, which is gitignored. Any new variable must also be added to `.env.example` with an empty or placeholder value.

## Linting

Python is linted with ruff, using one root `ruff.toml` for all projects. CI (`.github/workflows/lint.yml`) runs on pushes and PRs to `main`:

```bash
ruff check .            # lint
ruff check . --fix      # autofix
ruff format .           # format (CI runs `ruff format --check .`)
```

## Commits

Use conventional commit messages (`feat:`, `fix:`, `docs:`, `chore:`), with the project folder as the scope when the change touches only one project, e.g. `feat(03-rag): add chunking`.
