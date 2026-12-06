# Offline Multi-Agent AI Assistant with RAG, Local LLM Inference, and Real-Time Streaming

**Tech Stack:** `Llama 3.1` · `llama.cpp` · `LangGraph` · `Python` · `FastAPI` · `React.js` · `TypeScript` · `PostgreSQL` · `SQLAlchemy` · `pgvector` · `BGE-M3` · **2026**

> **Portfolio Showcase Repository**
> This public repository presents the architecture, engineering design, features, and live demonstration of my **Offline Multi-Agent AI Assistant**, a full-stack, 100% local AI workspace I designed and built from scratch.
> **Note on Source Code:** To protect proprietary work, the application source code is maintained in a private repository and is not published here. Recruiters and hiring managers can request a private walkthrough or live demo at any time.

![Offline AI Assistant Screenshot](./Screenshot%202026-11-29%20172255.png)

---

## Project Overview

**Offline AI Assistant** is an end-to-end, privacy-first conversational AI and Retrieval-Augmented Generation (RAG) platform that runs **completely offline on local hardware**—with zero cloud APIs, zero external telemetry, and full local ownership of conversations, uploaded documents, vector embeddings, and model weights.

I built this project to solve real-world engineering challenges around running quantized open-weight LLMs locally under strict context-window constraints: intelligent agent routing, layout-aware document parsing (including complex PDF tables and multi-row headers), token-exact chunking, iterative self-correcting retrieval, and multi-stage prompt budget compression.

---

## Live Demo & Walkthrough

A complete end-to-end video demonstration is included in this repository:

https://github.com/user-attachments/assets/589dfd7b-442f-439d-a6d0-fe1d01e4d89d


- **Demo Video:** [`offline llm demo.mp4`](./offline%20llm%20demo.mp4)

### What the Video Demonstrates
1. **One-Click Local Stack Startup:** Launching the automated startup script (`start_application.bat`) from the command prompt to spin up all four local services—`llama.cpp` LLM inference server, `llama.cpp` BGE-M3 embedding server, FastAPI backend, and React/Vite frontend—with automated port checks and health polling until the web app is live at `http://127.0.0.1:5173`.
2. **General Conversational Chat:** Creating a conversation and interacting with the locally hosted Llama 3.1 8B model via Server-Sent Events (SSE) with Markdown rendering and persistent PostgreSQL history.
3. **PDF Upload & Document-Grounded RAG Chat:** Uploading a PDF document directly into the workspace, extracting structured text and tables, generating 1024-dimensional `bge-m3` embeddings into `pgvector`, and asking document-specific questions—showing agentic routing to the RAG pipeline, grounded answers, clickable chunk previews, and inline PDF viewing.

---

## Key Features Built

### 1. 100% Local Inference & Embedding Stack
- **Zero Cloud Dependencies:** All LLM generation and vector embedding happen locally via `llama.cpp` (`llama-server.exe`) with CUDA GPU offloading (`-ngl 99`) and quantized KV cache (`q8_0`).
- **Local Models:**
  - **Chat & Reasoning:** `Llama-3.1-8B-UltraLong-4M-Instruct` (`Q4_K_M` GGUF, 8,192-token active context window).
  - **Embeddings:** `bge-m3` (`Q5_K_M` GGUF, 1024-dimensional dense vectors).
- **Local Persistence:** PostgreSQL with the `pgvector` extension stores conversations, message history, document metadata, and vector-indexed chunks.

### 2. LangGraph Multi-Agent Architecture, Routing & Self-Correcting RAG
- **Intelligent Request Routing:** A LangGraph `StateGraph` (`router` -> `general_chat` | `rag`) uses the local LLM to classify each request as structured JSON and route it to either the **General Chat Agent** or the **RAG Agent**, with deterministic fallback routing.
- **Iterative Evidence Evaluation & Relevance Filtering:**
  - Queries PostgreSQL/`pgvector` using cosine similarity for the top-10 relevant chunks scoped to the active conversation and shared document library.
  - Runs LLM-based **evidence sufficiency evaluation**—if initial chunks are insufficient, the RAG agent generates a refined retrieval query and runs a second retrieval pass (`MAX_RETRIEVAL_ATTEMPTS = 2`).
  - Includes a dedicated **Context Manager** (`context_manager.py`) for grouping adjacent document chunks, LLM-based relevance scoring/filtering, and selective low-relevance summarization within token budgets.
- **Anti-Hallucination & Prompt-Injection Guardrails:** Retrieved excerpts are injected separately from user instructions as untrusted document data; the assistant cites source filenames and explicitly states when evidence is missing rather than fabricating details.

### 3. Layout-Aware Multi-Format Document Ingestion
Supports uploads up to **25 MB** across **6 formats**: `.pdf`, `.docx`, `.txt`, `.csv`, `.xlsx`, and `.md` (supporting both conversation-scoped attachments and global library documents):
- **Two-Pass PDF Extraction (`PyMuPDF`):**
  - Detects and strips repeated headers, footers, standalone page numbers, and publisher/DOI margin text across pages.
  - Identifies section headings via font-size statistics, bold weights, and numbered subsection patterns (`e.g., 2.1.3`).
  - Preserves figure/table caption continuations and academic reference boundaries.
  - Detects PDF tables (`find_tables()`), preserves merged cell spans across rows/columns, formats rows cleanly, and prevents duplicate extraction of table text in surrounding body lines.
- **Structured Office & Tabular Parsing:** Extracts styled headings and table rows from `.docx`, multi-sheet headers/rows from `.xlsx`, row records from `.csv`, and heading hierarchies from `.md`.
- **Token-Exact Chunking:** Enforces page and section boundaries while validating every chunk against the live `bge-m3` `/tokenize` endpoint (`EMBEDDING_TOKEN_LIMIT = 256`, `EMBEDDING_CHUNK_SIZE = 220`), with sentence/word fallback splitting and weighted vector averaging for oversized inputs.

### 4. Token Budgeting, Map-Reduce & Context Compression Engine
Engineered to prevent context overflow and physical batch failures on local 8B inference:
- **Exact Token Accounting:** Uses `llama.cpp`'s `/apply-template` and `/tokenize` endpoints for exact prompt-size verification before generation.
- **Oversized Prompt Map-Reduce:** Automatically segments huge user prompts (> 600 tokens), extracts structured notes per segment, and runs bounded map-reduce summarization (up to 6 rounds) into a faithful task brief.
- **Large Paste Auto-Upload:** Pasted prompts exceeding 8,000 characters in the React UI are automatically saved and uploaded as `.txt` prompt files, keeping the chat database compact while processing the full prompt in memory.
- **Progressive Context Reduction:** If a request exceeds context or physical batch limits, the backend progressively summarizes prior conversation history, compresses retrieved RAG evidence (with bounded continuation handling on `finish_reason == "length"`), shrinks history summaries, and preserves critical RAG evidence.

### 5. Modern Full-Stack Web UI (React + TypeScript)
- **Conversation Workspace:** Sidebar for creating (`+ New Chat`), switching, renaming, and deleting conversations (with cascading PostgreSQL cleanup).
- **Streaming Responses:** Real-time SSE response handling with GitHub-Flavored Markdown (`react-markdown` + `remark-gfm`) rendering.
- **Source Citations & PDF Viewer:**
  - Assistant RAG responses display grouped source documents and retrieved chunk badges.
  - **Source Preview Modal:** Inspect extracted chunk text, chunk index, and document ID with one-click clipboard copy.
  - **Inline Original File Viewer:** Stream original PDFs directly from FastAPI (`/api/documents/{document_id}/file`) with path-traversal protection and conversation scope enforcement.

### 6. Operations, Debugging & Model Evaluation
- **Service Orchestration Scripts:** Windows batch scripts (`start_application.bat`, `stop_application.bat`, `console_start_for_debugging.bat`) manage all 4 local processes, verify port availability (`5173`, `8000`, `8180`, `8181`), poll readiness endpoints, track PIDs, and capture per-service logs.
- **Benchmarking & Evaluation:** Includes an evaluation harness (`scripts/evaluate_model.py`) testing factual, coding, reasoning, uncertainty-handling, and stack-context prompts across multiple temperatures (`0.4`, `0.7`) and exporting CSV reports.

---

## System Architecture

```mermaid
flowchart LR
    User["User Browser (React + TypeScript :5173)"] -->|REST & SSE| API["FastAPI Backend (:8000)"]
    API -->|Conversation & Vector Queries| DB[("PostgreSQL + pgvector")]
    API -->|Agent Orchestration| Graph["LangGraph Router"]
    Graph -->|General Query| General["General Chat Node"]
    Graph -->|Document Query| RAG["RAG Agent Node (Retrieve -> Evaluate -> Refine)"]
    RAG -->|Cosine Similarity Search| DB
    API -->|Document Parsing & Chunking| Parser["PyMuPDF / DOCX / XLSX / CSV / MD"]
    Parser -->|Tokenize & Embed| Embed["llama.cpp BGE-M3 Server (:8181)"]
    General -->|Prompt Budgeting & Streaming| LLM["llama.cpp Llama 3.1 8B Server (:8180)"]
    RAG -->|Evidence Evaluation & Grounded Answer| LLM
```

---

## Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, `react-markdown`, `remark-gfm`, Server-Sent Events (SSE) |
| **Backend API** | Python, FastAPI, Uvicorn, Pydantic, `httpx` (async streaming & tokenization) |
| **Agent Orchestration** | LangGraph (`StateGraph` conditional routing & stateful RAG loop) |
| **Local AI Runtime** | `llama.cpp` (`llama-server.exe` with CUDA), Llama 3.1 8B Instruct (`Q4_K_M`), BGE-M3 (`Q5_K_M`) |
| **Database & Vector Store** | PostgreSQL, SQLAlchemy 2, `psycopg` 3, `pgvector` (1024-dim cosine similarity) |
| **Document Processing** | PyMuPDF (`pymupdf`), `python-docx`, `openpyxl`, `csv`, custom layout/table parser |
| **Tooling & Ops** | Windows Batch + PowerShell service orchestration, Oxlint, CSV evaluation runner |

---

## Project Ownership & Contact

This application was **individually designed, architected, and implemented** end-to-end—covering database schema design, document extraction pipelines, vector retrieval, LangGraph agent orchestration, token-budget management, FastAPI endpoints, React UI, and local deployment scripts.

- **Year:** 2026
- **Status:** Complete & Running Locally (Private Source Code)
- **Recruiters & Hiring Managers:** Interested in discussing the architecture, reviewing code privately, or scheduling a live walkthrough? Feel free to connect via LinkedIn or email.
