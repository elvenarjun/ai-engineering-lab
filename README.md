# AI Engineering Lab

My hands-on portfolio for moving from enterprise integration engineering into AI engineering.

## About me

I'm a senior integration engineer. I've spent years building and running enterprise integrations with **Java/Spring**, **SAP** and **AWS EKS**. Now I'm applying that background to AI engineering: connecting LLMs to real systems reliably, securely and at scale.

<!-- TODO: add LinkedIn link -->

## Goals

- Build production-style AI systems: LLM APIs, MCP servers, RAG pipelines and tool-using agents.
- Bring integration engineering discipline (contracts, observability, error handling, security) to AI workloads.
- Earn certifications that validate cloud GenAI and architecture skills.

## Learning roadmap

| Period | Focus | Outcome |
|---|---|---|
| Dec 2026 | Anthropic Academy + AWS fundamentals | Claude API / MCP foundations, AWS refresh |
| Jan – Mar 2027 | AWS Certified Generative AI Developer – Professional | Certification |
| Apr – Jun 2027 | TOGAF | Enterprise architecture certification |

## Projects

| # | Project | Goal | Stack | Status |
|---|---|---|---|---|
| 01 | [Claude API basics](01-claude-api-basics/) | Messages API, prompting, streaming, tool calls | Python, Anthropic SDK | 🚧 Planned |
| 02 | [MCP server](02-mcp-server/) | Expose an integration-style backend to Claude via MCP | Python, MCP SDK | 🚧 Planned |
| 03 | [RAG](03-rag/) | Ingestion, embeddings and retrieval over documents | Python, vector store, AWS | 🚧 Planned |
| 04 | [Tool agent](04-tool-agent/) | Agent that calls tools in a loop, with guardrails | Python, Anthropic SDK | 🚧 Planned |

## Flagship project

**[NZ Power Market Analyst](https://github.com/elvenarjun/nz-power-analyst)** lives in its own repo: an AI assistant over public NZ electricity market data, built in stages (EMI ingestion, MCP server, agent, RAG, evals, AWS deployment). This repo stays for smaller learning exercises.

## Repo conventions

See [CLAUDE.md](CLAUDE.md). Each project is self-contained, with its own README and dependencies. Configuration comes from `.env` (see `.env.example`). Python is linted with ruff in CI.
