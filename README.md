# FinGenie AI

A financial document question-answering application designed around retrieval-augmented generation (RAG), a local language model and a Python API.

> **Repository status:** Initial scaffold. The public repository currently contains a backend startup script; the RAG pipeline, API endpoints and user interface have not yet been uploaded.

## Problem

Financial documents can be lengthy and difficult to navigate. The goal is to make relevant information easier to find through natural-language questions, while grounding responses in retrieved document content.

## Target architecture

```mermaid
flowchart LR
    A[Financial documents] --> B[Text processing]
    B --> C[Embeddings and retrieval]
    U[User question] --> D[FastAPI]
    D --> C
    C --> E[Local LLM via Ollama]
    E --> F[Grounded answer]
    F --> G[Streamlit interface]
```

The diagram describes the intended architecture, not features available in the current public code.

## Technology stack

- Python
- FastAPI — planned API layer
- Ollama — planned local LLM inference
- RAG — planned document retrieval workflow
- Streamlit — planned user interface

## Getting started

Clone the repository and verify the current scaffold:

```bash
git clone https://github.com/botnikhil17/FinGenie-AI.git
cd FinGenie-AI
python backend/main.py
```

This command prints a startup message; it does not serve an API or execute RAG.

## Project layout

```text
FinGenie-AI/
├── backend/
│   └── main.py
├── .gitignore
└── README.md
```

## Publication checklist

- [ ] Publish the document ingestion and retrieval implementation.
- [ ] Publish the FastAPI endpoints and Streamlit interface.
- [ ] Document the embedding model, storage and Ollama setup.
- [ ] Add a permitted sample document, test queries and screenshots.
- [ ] Evaluate retrieval quality and answer grounding.
- [ ] Add a reproducible dependency file.

This is an educational AI application, not a financial advice service.
