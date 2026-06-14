#  DevDocsAI — AI Software Intelligence Platform

> **Understand any codebase instantly. Chat, analyze, and generate documentation with AI.**

DevDocsAI is a comprehensive, AI-powered documentation and codebase intelligence platform. It transforms static GitHub repositories into interactive knowledge bases. By simply pasting a GitHub URL, developers can instantly chat with their codebase, visualize architecture through auto-generated diagrams, and utilize a suite of 8 AI generators to automate tedious documentation and refactoring tasks.

Built with a modern stack prioritizing speed and scalable architecture, DevDocsAI utilizes a hybrid RAG (Retrieval-Augmented Generation) engine combining semantic vector search and exact keyword matching for highly accurate, hallucination-resistant code understanding.

---

##  Core Capabilities

###  Codebase Intelligence
- **Automated Analysis Pipeline** — A robust ingestion engine that clones, parses (via Tree-sitter), builds AST dependency graphs, and generates dense vector embeddings in a single pass.
- **Semantic Code Search** — Lightning-fast Cmd+K search across functions, classes, and file contents.
- **Architecture Visualization** — Auto-generated, interactive Mermaid dependency graphs mapping out complex system architectures.
- **Interactive File Explorer** — Deep drill-down capabilities into files, exposing functions, classes, and their immediate dependencies.

###  Context-Aware AI Chat Engine
- **Streaming Responses** — Real-time, token-by-token generation powered by advanced LLMs (defaulting to DeepSeek V3).
- **Hybrid RAG Retrieval** — Combines BM25 keyword search with ChromaDB vector search, fused using Reciprocal Rank Fusion (RRF) for unparalleled context retrieval accuracy.
- **Graph Enrichment** — Injects AST graph context into the LLM prompt to maintain architectural awareness during conversations.
- **Source Citations** — Every generated answer provides exact file paths and line number citations.

###  AI Generator Suite
A collection of 8 standalone, production-ready AI tools designed to automate developer workflows:

1. **Code Comment Generator** — Auto-authors comprehensive JSDoc, Google, and Sphinx docstrings.
2. **Unit Test Generator** — Scaffolds complete, edge-case-aware test suites for Jest, pytest, and JUnit.
3. **UML Diagram Generator** — Instantly generates Mermaid class, sequence, and component diagrams from code snippets.
4. **Code Language Converter** — Idiomatically translates logic between Python, JavaScript/TypeScript, and Go.
5. **Code Optimizer** — Provides AI-driven refactoring suggestions, categorized by performance and security severity.
6. **Swagger/OpenAPI Docs** — Converts raw JSON/YAML specs into polished, human-readable markdown reference documentation.
7. **Release Notes Generator** — Parses raw git commit history into structured, categorized changelogs.
8. **Tree Documentation** — Builds annotated directory trees with AI-inferred folder descriptions.

---

##  System Architecture

DevDocsAI employs a decoupled, highly scalable architecture separating the heavy lifting of code analysis from the responsive frontend experience.

```text
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React + Vite)              │
│  Glassmorphic UI, Dashboard, Repo Detail, Generator Hub │
└──────────────────────┬──────────────────────────────────┘
                       │ REST API + Server-Sent Events (SSE)
┌──────────────────────▼──────────────────────────────────┐
│                    BACKEND (FastAPI)                    │
│  ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌──────────┐    │
│  │Analysis │ │  Chat /  │ │  Search   │ │ AI Tools │    │
│  │Pipeline │ │   RAG    │ │   API     │ │          │    │
│  └────┬────┘ └──────────┘ └───────────┘ └──────────┘    │
│       │                                                 │
│  ┌────▼──────────────────────────────────────────────┐  │
│  │  PostgreSQL/SQLite │ ChromaDB │ NetworkX Graph    │  │
│  └──────────────────────────────────────────────────-┘  │
└─────────────────────────────────────────────────────────┘
                       │
                  ┌────▼────┐
                  │   LLM   │  ← OpenAI-compatible API
                  │ Engine  │    (DeepSeek V3, GPT-4, etc.)
                  └─────────┘
```

---

##  Technology Stack

DevDocsAI was engineered using industry-standard tools for maximum performance and maintainability.

**Backend Architecture:**
- **Framework:** FastAPI (Python 3.12+)
- **Task Queue:** Celery (for async repo processing)
- **Database (Relational):** SQLAlchemy with SQLite (local) / PostgreSQL (production)
- **Database (Vector):** ChromaDB
- **Graph Processing:** NetworkX
- **Code Parsing:** Tree-sitter (AST generation)

**AI & Information Retrieval:**
- **LLM Integration:** LangChain
- **Embeddings:** `BAAI/bge-large-en-v1.5` (via sentence-transformers)
- **Lexical Search:** rank-bm25
- **Retrieval Strategy:** Hybrid Search with Reciprocal Rank Fusion (RRF)

**Frontend Architecture:**
- **Core:** React 18, Vite, TypeScript
- **Styling & UI:** Tailwind CSS, Framer Motion (glassmorphic design system)
- **State Management:** Zustand
- **Visualization:** Mermaid.js, React Markdown

---

##  Getting Started (Local Development)

### Prerequisites
- Python 3.12+
- Node.js 20+
- Git

### 1. Backend Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/DevDocsAI.git
cd DevDocsAI/backend

# Set up virtual environment
python -m venv venv
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Environment Configuration
cp .env.example .env
# Open .env and add your LLM API Key (e.g., DeepSeek, OpenAI)

# Start the FastAPI server
uvicorn main:app --reload --port 8000
# The API will be available at http://localhost:8000
# Swagger documentation at http://localhost:8000/docs
```

### 2. Frontend Setup

```bash
# Open a new terminal instance
cd DevDocsAI/frontend

# Install dependencies
npm install

# Environment Configuration
echo "VITE_API_URL=http://localhost:8000" > .env.local

# Start the Vite development server
npm run dev
# The application will be available at http://localhost:5173
```

---

##  Production Deployment

DevDocsAI is configured for seamless deployment to modern cloud providers.

| Service Component | Recommended Provider | Configuration File |
|---|---|---|
| **Frontend Application** | Vercel | `frontend/vercel.json` |
| **Backend API Service** | Render.com | `render.yaml` (Blueprint) |
| **Relational Database** | Supabase (PostgreSQL)| Environment Variable |

Please see the comprehensive [Deployment Guide](docs/README_DEPLOYMENT.md) for detailed instructions on setting up the production environment.

---

## Roadmap & Future Enhancements

While DevDocsAI currently offers a complete suite of code intelligence and generation tools, active development continues:

- [ ] **Authentication Integration:** GitHub OAuth for personalized user accounts and private repository access.
- [ ] **Workspace Organization:** Implementation of Spaces and Folders for managing multiple projects.
- [ ] **Real-time Collaboration:** Multiplayer features for team-based codebase exploration.
- [ ] **Developer API:** API key management for programmatic access to the DevDocsAI engine.
- [ ] **Workflow Integrations:** Webhooks and MCP support for connecting with CI/CD pipelines and tools like n8n.

---

##  License

This project is licensed under the MIT License — see the LICENSE file for details.
