# RAG-from-Scratch: A Modular Agentic RAG Framework

**RAG-from-Scratch is a modular, agent-based Retrieval-Augmented Generation framework designed for small language models (SLMs) with limited context windows.**

The entire system is built around composable agents and tools that feed outputs directly into one another, automatically correct malformed inputs, and keep the main agent's context footprint to a minimum. Every component is optimized to run on small, slow, or locally hosted LLMs.

---

> **Bring Your Own Data, Vocabulary, and LLM**
>
> This repository includes MedRxiv publications as a sample dataset, but you can connect the framework to any database, terminology set, or document collection — just adjust the system prompt and database connection. Any LLM backend is supported. Indexing utilities live in [`scripts/`](scripts/). See "Customization" below for details.

---

## Architecture Overview

The framework follows an agentic design where specialized agents handle distinct responsibilities — database queries, document retrieval, natural-language-to-SQL translation, data visualization, and conversation management — all coordinated through a central orchestrator.

### Key Capabilities

- **Research-Focused Conversational Agent** — Ask detailed research questions and receive precise, cited answers drawn from your document corpus and vocabulary.
- **Context-Aware PDF Highlights** — View documents with automatically highlighted passages that are contextually relevant to your query.
- **Natural Language Data Visualization** — Generate trend charts and publication graphs from plain-language requests via agent-tool chaining.
- **End-to-End Agent Orchestration** — Observe how the system chains together SQL, RAG, and PDF tools to answer complex technical questions step by step.

---

## Document Ingestion & Indexing

- **Semi-Structured Extraction:**  
  - Leverages NLM Ingestor and Apache Tika with automatic data-type detection and tree-structure preservation.
  - Applies localization rules and regex-based patterns for extracting structured content segments.
  - Outputs a structured representation with fields for type, parent, child, and positional metadata.

- **Full-Text Search Indexing:**  
  - Built on PostgreSQL TSVector (French) to deliver efficient, scalable full-text search with built-in tokenization and stemming.
  - No embedding vectors required by default — keeping the system lightweight, scalable, and ready for on-premise model deployment.
  - Delivers strong retrieval performance, particularly for domain-specific technical queries.

---

## Feature Summary

- Agentic RAG pipeline with modular agents handling database queries and document lookup.
- Interactive PDF viewer with intelligent contextual highlighting.
- Natural-language-to-SQL and chart generation, coordinated through a central agent.
- Conversation history tracking, user feedback collection, and content moderation.
- Docker Compose and standalone Python deployment options.

---

## Quick Start

### Running with Python

```sh
# Configure environment variables (see .env.example for available options)

# Install dependencies (uv recommended)
pip install uv
uv sync --frozen
source .venv/bin/activate

# Start the backend service
python src/run_service.py

# In a separate terminal
source .venv/bin/activate
streamlit run src/streamlit-app.py
```

---

## Database Setup

To get started quickly with realistic sample data, you can restore the demo database dump:

**[Download the demo database dump (Google Drive)](https://drive.google.com/file/d/1sN6-1vx18vGjRGosKPJtoLiocb_ulP56/view?usp=sharing)**

This dump contains metadata and processed PDFs from medRxiv (first half of 2025), allowing you to reproduce the demo environment immediately.

Restore with:
```sh
pg_restore -d your_database_name -U your_user -h your_host -p your_port /path/to/dump_file
```

---

## Configuration

All settings are managed through environment variables in a `.env` file (see `.env.example` for the complete list). Key options include:

- `OPENAI_API_KEY`, `AZURE_OPENAI_API_KEY`, `DEEPSEEK_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `GROQ_API_KEY`: API credentials for supported LLM providers.
- `USE_AWS_BEDROCK`: Enable Amazon Bedrock integration (`true`/`false`).
- `AWS_KB_ID`: Amazon Bedrock Knowledge Base ID.
- `DATABASE_URL`: PostgreSQL connection string.
- `SCHEMA_APP_DATA`: Application data schema name (default: `document_data`).
- `LANGUAGE`: Full-text search language (default: `english`).
- `NLM_INGESTOR_API`: NLM Ingestor service endpoint.
- `UPLOADED_PDF_PARSER`: PDF parsing backend (`pypdf`, `nlm-ingestor`, etc.).
- `DISPLAY_TEXTS_JSON_PATH`: Path to the display texts JSON file.
- `SYSTEM_PROMPT_PATH`: Path to the system prompt file.
- `NO_AUTH`: Disable authentication (set to `True` for local development only).

Copy `.env.example` to `.env` and populate the values for your environment.

---

## Customization: Connect Your Own Data, Vocabulary, and LLM

The framework is designed to be easily adapted to your specific use case — across any domain, database, or document set. The included MedRxiv configuration is simply a demonstration.

**To use it with your own data:**

1. **Database Connection:**  
   - Update the `DATABASE_URL` in your `.env` file to target your own PostgreSQL (or compatible) database.
   - Adjust schema and table names in the configuration as needed.

2. **System Prompt:**  
   - Customize the system prompt file (referenced by `SYSTEM_PROMPT_PATH` in `.env`) to reflect your domain, vocabulary, and user instructions.

3. **Document Indexing:**  
   - Use the scripts in [`scripts/`](scripts/) to index your documents:
     - `index-folder-script.py` — Index files from a local directory.
     - `index-urls-script.py` — Index documents from a list of URLs.
     - `scrape_arxiv.py`, `scrape_medrxiv.py` — Example scrapers for academic sources.
   - You can write custom indexing scripts following these templates for other data sources.

4. **LLM Backend:**  
   - The framework is backend-agnostic. Set the relevant API key(s) in `.env` to use OpenAI, Mistral, DeepSeek, Anthropic, Google, Groq, or a local LLM.

5. **Display Texts & Instructions:**  
   - Tailor user-facing messages and guidance by editing the files referenced in `.env` (e.g., `DISPLAY_TEXTS_JSON_PATH`, `instructions.md`).

**For deeper customization, explore the `src/` directory and adapt agents, tools, or workflows as needed.**
