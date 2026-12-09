# AI-Powered IT Help Desk Ticket Analysis (RAG)

An AI assistant that helps employees solve common IT problems (VPN, WiFi, network, account lockout, password reset). It uses Retrieval-Augmented Generation (RAG): IT documents are stored in a vector database, and when an employee describes a problem, the system retrieves the most relevant documents and an LLM writes the assessment.

## Features
- Answers only from company documents, and shows the source files
- Returns category, priority (P1-P4), likely cause, fix steps, and confidence
- Escalates to a human IT agent when the documents do not cover the issue

## Architecture
Documents -> Chunks -> Embeddings -> ChromaDB -> Retrieval -> LLM (Groq) -> FastAPI -> Streamlit

## Tech stack
Python, sentence-transformers, ChromaDB, Groq API, FastAPI, Streamlit

## Setup
```bash
git clone https://github.com/saranya149/helpdesk-rag.git
cd helpdesk-rag
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```
Copy `.env.example` to `.env` and add your Groq API key.

## Run
```bash
python -m src.ingest            # build the vector database (once)
uvicorn src.api:app --reload    # terminal 1: backend API
streamlit run app.py            # terminal 2: web page
python test_questions.py        # optional: run the tests
```

## Test results
10 test questions: 10/10 passed (8 covered topics answered correctly, 2 uncovered topics escalated).

## Project structure
- `data/` - sample IT troubleshooting documents
- `src/ingest.py` - load, chunk, embed, store
- `src/retriever.py` - vector search
- `src/assess.py` - LLM assessment
- `src/api.py` - FastAPI backend
- `app.py` - Streamlit frontend
- `test_questions.py` - automatic tests
- `docs/` - full project documentation (PDF)
