# Enterprise IT Support Agentic RAG Copilot

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://enterprise-it-support-agentic-rag-copilot-ndxt.onrender.com/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agentic%20Workflow-1C3C3C?style=for-the-badge)](https://langchain-ai.github.io/langgraph/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

An end-to-end **Forward Deployed Engineer (FDE)** production application that transforms a traditional Retrieval-Augmented Generation (RAG) pipeline into a self-evaluating **Agentic RAG Copilot**. Built with **LangGraph**, **FastAPI**, **Pinecone**, **Google Gemini Embeddings**, **Groq LLM**, and **Tavily Web Search**, and deployed via **Docker** on **Render**.

**Live Application:** [https://enterprise-it-support-agentic-rag-copilot-ndxt.onrender.com/](https://enterprise-it-support-agentic-rag-copilot-ndxt.onrender.com/)

---

## 1. Business Problem & Solution

### The Problem
Internal IT teams maintain extensive documentation covering VPN setup, password reset rules, MFA policies, software installations, and service-desk runbooks. Standard RAG chatbots fail in real enterprise environments because:
* They retrieve irrelevant chunks and hallucinate confident answers when internal docs are incomplete.
* They cannot answer time-sensitive questions (e.g., live vendor outages) that do not exist in static company handbooks.
* They lack transparency into *where* an answer came from or *why* a decision was made.

### The Agentic RAG Solution
This Copilot enforces a **Private Knowledge First, Controlled Web Fallback Second** policy:
1. **Intent Routing:** Classifies casual greetings (`direct`) vs. technical/policy queries (`kb`).
2. **Private Knowledge Retrieval:** Queries Pinecone vector storage using 3072-dimensional Gemini embeddings.
3. **LLM Evidence Grading:** Evaluates whether retrieved internal chunks are sufficient (`good`) or insufficient (`weak`) before generating any answer.
4. **Web Search Fallback:** Triggers Tavily Search only when internal company documentation is weak or outdated.
5. **Query Rewriting & Retry Loop:** Rewrites ambiguous queries and retries retrieval up to `MAX_RETRIES` before safely declining with an IT help-desk escalation message.
6. **Live Execution Trace & Audit Logging:** Displays every LangGraph routing/grading step in real time alongside citations and SQLite audit logs.

---

## 2. System Architecture

```text
┌─────────────────────────────┐
│      Employee / User        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  HTML / CSS / JS Chat UI    │  (Fixed viewport, Markdown rendering,
│  + Live Agent Trace Panel   │   Admin Document Ingestion Modal)
└──────────────┬──────────────┘
               │ POST /api/chat  |  POST /api/ingest
               ▼
┌─────────────────────────────┐
│       FastAPI Backend       │  (+ SQLite Audit Logger)
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     LangGraph Workflow      │
│  Route → Retrieve → Grade   │
└──────┬───────────────┬──────┘
       │               │
       ▼               ▼
┌─────────────┐ ┌─────────────┐
│ Pinecone KB │ │ Tavily Web  │
│ (Gemini     │ │ Search      │
│  Embeddings)│ │ (Fallback)  │
└──────┬──────┘ └──────┬──────┘
       │               │
       └───────┬───────┘
               ▼
┌─────────────────────────────┐
│          Groq LLM           │
│  Grounded Answer + Sources  │
└─────────────────────────────┘
```

---

## 3. Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Agent Orchestration** | LangGraph & LangChain | Stateful graph routing, evidence grading, query rewriting, retry control |
| **LLM Inference** | Groq (`llama-3.3-70b-versatile`) | Ultra-fast structured JSON routing/grading and grounded answer generation |
| **Embeddings** | Google Gemini (`models/gemini-embedding-001`) | 3072-dimensional cloud embeddings (zero local RAM overhead) |
| **Vector Database** | Pinecone (Serverless AWS `us-east-1`) | Cloud storage and cosine similarity search for private IT documents |
| **External Web Search** | Tavily Search API | Real-time web fallback when internal KB evidence is weak |
| **Backend API** | FastAPI + Uvicorn | REST endpoints (`/api/chat`, `/api/ingest`, `/api/health`) |
| **Frontend UI** | HTML5, CSS3, Vanilla JS, Marked.js, DOMPurify | Fixed-viewport chat interface with formatted Markdown and live trace sidebar |
| **Audit & Storage** | SQLite | Logs query history, selected data sources, and LangGraph execution paths |
| **Deployment** | Docker + Render | Containerized CI/CD deployment from GitHub |

---

## 4. Project Structure

```text
Enterprise-IT-Support-Agentic-RAG-Copilot/
├── app/
│   ├── api/
│   │   └── routes.py           # /api/chat, /api/ingest, and /api/health endpoints
│   ├── core/
│   │   ├── config.py           # Pydantic BaseSettings environment configuration
│   │   └── logging.py          # Structured application logging
│   ├── rag/
│   │   ├── state.py            # LangGraph AgentState & Pydantic output schemas
│   │   ├── vectorstore.py      # Pinecone index management & Gemini embeddings
│   │   └── workflow.py         # Complete LangGraph nodes, conditional edges & graph
│   ├── services/
│   │   ├── audit.py            # SQLite audit trail writer
│   │   └── ingestion.py        # Multi-format loader (PDF, TXT, MD, DOCX) & chunker
│   └── main.py                 # FastAPI app initialization & static/template mounting
├── data/
│   └── sample_kb/
│       ├── company_it_handbook.md
│       └── service_desk_runbook.md
├── static/
│   ├── css/style.css           # Fixed-viewport dark UI & Markdown typography
│   └── js/app.js               # Chat handling, Markdown rendering, trace & upload modal
├── templates/
│   └── index.html              # Main web interface
├── uploads/                    # Staging directory for admin document uploads
├── Dockerfile                  # Production container definition
├── ingest_sample_kb.py         # CLI script to seed Pinecone with sample IT docs
├── requirements.txt            # Python dependencies
├── run.py                      # Local Uvicorn entry point
└── README.md
```

---

## 5. Local Setup & Installation

### Prerequisites
* Python 3.11+
* Free API keys from [Google AI Studio](https://aistudio.google.com/), [Groq](https://console.groq.com/), [Tavily](https://tavily.com/), and [Pinecone](https://www.pinecone.io/)

### Step 1: Clone the Repository
```bash
git clone https://github.com/Mrghostraj/Enterprise-IT-Support-Agentic-RAG-Copilot.git
cd Enterprise-IT-Support-Agentic-RAG-Copilot
```

### Step 2: Create Virtual Environment & Install Dependencies
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### Step 3: Configure Environment Variables
Create a `.env` file in the project root:
```env
# API Keys
GEMINI_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here

# Pinecone Configuration
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

# Model Configuration
EMBEDDING_MODEL=models/gemini-embedding-001
GROQ_MODEL=llama-3.3-70b-versatile

# Security & App Settings
ADMIN_API_KEY=change-me-in-production
APP_ENV=development
```

### Step 4: Ingest Sample Knowledge Base into Pinecone
Run the ingestion script once to create the `3072`-dimension Pinecone index and upload the sample company IT handbooks:
```bash
python ingest_sample_kb.py
```

### Step 5: Start the Application
```bash
python run.py
```
* **Web UI:** `[http://127.0.0.1:8000](http://127.0.0.1:8000)`
* **Interactive API Docs (Swagger):** `[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)`

---

## 6. Deployment (Docker + Render)

This repository includes a production `Dockerfile` configured for cloud deployment:

1. Push the repository to GitHub.
2. Create a new **Web Service** on [Render](https://render.com/) connected to your repository and select **Docker** as the runtime.
3. Add all environment variables from Step 3 (`GEMINI_API_KEY`, `GROQ_API_KEY`, `TAVILY_API_KEY`, `PINECONE_API_KEY`, `PINECONE_INDEX_NAME`, `PINECONE_NAMESPACE`, `EMBEDDING_MODEL`, `GROQ_MODEL`, `ADMIN_API_KEY`, and `PORT=8080`).
4. Deploy—any subsequent pushes to `main` automatically trigger a zero-config rebuild.

---

## 7. API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Renders the Enterprise Knowledge Copilot web UI |
| `GET` | `/api/health` | Health check returning service status |
| `POST` | `/api/chat` | Executes the LangGraph Agentic RAG workflow (`{"question": "..."}`) |
| `POST` | `/api/ingest` | Admin-protected (`X-Admin-Key` header) endpoint to upload & index PDF, TXT, MD, or DOCX files |

---

## 8. Example Test Scenarios

* **Private KB Hit:** *"What is our password reset policy?"* → Routes to Pinecone KB, passes evidence grading, and cites `company_it_handbook.md`.
* **External Web Fallback:** *"What is the latest Microsoft Teams outage guidance?"* → Grades private KB as `WEAK`, triggers Tavily web search, and returns external vendor guidance with source URLs.
* **Direct Conversation:** *"Hi, how are you?"* → Bypasses retrieval entirely (`DIRECT`) for immediate response.
* **Live Knowledge Expansion:** Click **+ Add Company Document** in the sidebar, enter your `ADMIN_API_KEY`, and upload a new policy file to index it directly into Pinecone.
