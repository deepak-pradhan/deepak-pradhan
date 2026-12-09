# Deepak Pradhan

Senior full stack developer and data engineer in Charlotte, NC. I build agentic AI systems in Python, the
data pipelines that feed them, and the checks that tell you whether their output can be trusted.

Before that I spent 20+ years on data warehousing, ETL design and data quality in banking and utilities,
including Wells Fargo and Bank of America.

## What I'm building

Most of my current work is for [3IT](https://3it.dev), my consulting practice, and lives in private
repositories. In short:

- **Multi-agent orchestration.** A Python and Pydantic AI framework that runs 11 production data pipelines
  for research, extraction, validation and reasoning.
- **Anvil.** A control plane for a fleet of 50+ services across two machines: a Litestar REST API, a
  hypermedia dashboard driven by server-sent events (Datastar), and about 4,450 automated tests run on every pull request.
- **LedgerLake.** A finance plugin for a data-ingestion core. It validates bank, ledger and payment files
  (IBAN, BIC, LEI, ISO 4217 currency, locale-aware money parsing), flags anomalies such as duplicate payments
  and structuring, and scores its own precision and recall against generated ground truth.
- **Veritas.** An evidence pipeline: media ingestion, transcription, LLM triage and cross-model claim
  extraction against an evidence lake.
- **Model training.** GRPO reinforcement learning for multi-step agent tool use, and GSPO training for a
  Traditional Chinese Medicine language model served through Ollama.

## Tools I use

- **AI:** Pydantic AI, LangChain, RAG, Ollama, vLLM, ChromaDB, PyTorch
- **Back end:** Python, Litestar, FastAPI, Pydantic, pytest
- **Data:** SQL, PostgreSQL, DuckDB, SQLite, Pandas, Polars, ETL and data modeling
- **Front end:** server-driven hypermedia with Datastar and server-sent events, HTML, CSS, TypeScript
- **Delivery:** Docker, Linux, GitHub Actions and Forgejo Actions on self-hosted runners

## Public code

My front ends are moving from SvelteKit to server-driven hypermedia. These two templates are from the
earlier SvelteKit work:

- [3it-public-template](https://github.com/deepak-pradhan/3it-public-template): a SvelteKit marketing site template
- [3it-admin-template](https://github.com/deepak-pradhan/3it-admin-template): a SvelteKit admin dashboard template

## Contact

- LinkedIn: [linkedin.com/in/deepakpradhan](https://www.linkedin.com/in/deepakpradhan/)
- Web: [3it.dev](https://3it.dev)
