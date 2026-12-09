# Deepak Pradhan

Senior full stack developer and data engineer in Charlotte, NC. I build agentic AI systems in Python, the
data pipelines that feed them, and the checks that tell you whether their output can be trusted.

Before that I spent 20+ years in banking and utilities on the operations side of enterprise systems: ERP,
integrations and automation, then data warehousing, ETL design and data quality, at companies including
Wells Fargo, Bank of America and IBM/Xcel Energy.

## What I'm building

Most of my current work is for [3IT](https://3it.dev), my consulting practice, and lives in private
repositories. In short:

### Data platforms

- **OKDump.** An industry-agnostic data lake core. Drop CSV, TSV or Excel files into a folder and it detects
  the format, cleans the columns, loads them into DuckDB and bridges them to a unified schema. Domain
  knowledge arrives as plugins. It is the substrate I am building Blue and LedgerLake on; that approach is
  still being proven.
- **Blue.** A data pipeline platform that moves data from raw sources to governed products through bronze,
  silver and gold layers, with automated quality gates and provenance tracking. It has two applications:
  **BlueLake**, a healthcare and census data lake, and **BlueAgri**, for agricultural field data.
- **LedgerLake.** The finance instance of OKDump. It validates bank, ledger and payment files (IBAN, BIC,
  LEI, ISO 4217 currency, locale-aware money parsing), flags anomalies such as duplicate payments and
  structuring, and scores its own precision and recall against generated ground truth.
- **Lake and Phyto.** Lake is an earlier data lake framework and UI; Phyto is a separate drug
  discovery and ethnobotany platform. Both may move to the BlueLake approach, which has produced fewer
  errors so far.

### Evidence and claims

- **Veritas.** An evidence pipeline: media ingestion, transcription, LLM triage and cross-model claim
  extraction against an evidence lake.
- **ClaimReview.** A review tool for auditing extracted claims. For each claim it runs a compound identity
  check (InChIKey, PubChem lookup, name and stereochemistry comparison) and streams the results to the page.
- **Claim Evidence.** A pipeline that gathers and documents the evidence for a single plant and compound claim.
- **Attesta.** A compliance-evidence platform.

### Agents, operations and tools

- **Multi-agent orchestration.** A Python and Pydantic AI framework that runs 11 production data pipelines
  for research, extraction, validation and reasoning.
- **Anvil.** A control plane for a fleet of 50+ services across two machines: a Litestar REST API, a
  hypermedia dashboard driven by server-sent events (Datastar), and about 4,450 automated tests run on
  every pull request.
- **My Terminal.** A multi-pane terminal in the browser, written in Rust and backed by persistent tmux
  sessions.
- **Model training.** GRPO reinforcement learning for multi-step agent tool use, and GSPO training for a
  Traditional Chinese Medicine language model served through Ollama.

## Tools I use

- **AI:** Pydantic AI, LangChain, RAG, Ollama, vLLM, ChromaDB, PyTorch
- **Back end:** Python, Litestar, FastAPI, Pydantic, pytest, Rust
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
