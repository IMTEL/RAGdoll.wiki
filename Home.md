# Welcome to RAGdoll

RAGdoll is an open-source AI platform for building agent-based conversational applications with Retrieval Augmented Generation (RAG). The system consists of a powerful backend microservice, administrative configuration interface, and user-facing chat application.

**Quick Start:** See [Setup-and-Installation](Setup-and-Installation) to get started!

---

## System Overview

RAGdoll consists of three integrated components:

### Backend: RAGdoll Service (Python FastAPI)
**Port:** 8000 | **Repository:** RAGdoll/

The core microservice providing:
- **Multi-Agent System:** Create and manage multiple AI agents with distinct personalities, system prompts, and document access
- **Transcription:** Convert spoken audio to text using OpenAI Whisper (25MB limit, 16 kHz mono)
- **LLM Integration:** Support for OpenAI (GPT-4), Google Gemini, and custom providers (Idun)
- **RAG Pipeline:** Hybrid semantic+keyword search with FAISS local vector store and MongoDB document indexing
- **Role-Based Access Control:** Granular document access permissions through agent roles
- **WebSocket Streaming:** Real-time audio transcription and LLM token streaming
- **JWT Authentication:** Secure API access with 15-minute session tokens and refresh token rotation

See [Architecture](Architecture), [API-Reference](API-Reference), and [Codebase-Architecture](Codebase-Architecture) for detailed backend documentation.

### Frontend: RAGdollConfig (Next.js + React)
**Port:** 3000 | **Repository:** RAGdollConfig/

Administrative interface for managing the system:
- Agent configuration and LLM model selection
- Document upload and knowledge base management
- API key management for LLM providers
- User and team collaboration
- Access key generation for chat application
- Agent testing and validation

See RAGdollConfig README for setup instructions. Configuration features are integrated with the backend via `/api/*` endpoints.

### Frontend: RAGdollChat (Next.js + React)
**Port:** 3001 | **Repository:** RAGdollChat/

User-facing conversational interface:
- Multi-role agent conversations
- Context attribution (shows which documents informed responses)
- Chat history persistence
- Real-time streaming responses
- Access key-based authentication (no sign-up required)

See RAGdollChat README for setup instructions. Chat interface communicates with backend via `/api/chat/*` endpoints.

---

## Core Features

### Agent-Centric Architecture
- **Agents:** Autonomous entities with custom system prompts, LLM configurations, and document access
- **Roles:** Fine-grained permissions within agents; each role can access specific documents
- **Access Keys:** Stateless API authentication for chat application; tokens are hashed and immutable

### Retrieval Augmented Generation
- **Embedding Models:** OpenAI text-embedding-3-small (384 dims) or Google text-embedding-004 (768 dims)
- **Vector Store:** Local FAISS indices per agent for efficient cosine similarity search
- **Keyword Search:** MongoDB BM25 text search integration
- **Hybrid Search:** Configurable alpha parameter blends semantic and keyword relevance
- **Document Chunking:** Automatic 4000-character chunks with 200-character overlap for optimal retrieval

### Multi-Provider LLM Support
- **OpenAI:** GPT-4, GPT-4o-mini, with token-based rate limiting
- **Google Gemini:** Gemini 2.0 flash, native function calling support
- **Idun:** NTNU high-performance LLM cluster for research workloads
- **Provider Abstraction:** Unified interface for adding new LLM backends

### Document Management
- **Format Support:** PDF, DOCX, XLSX, PPTX, TXT, MD, HTML
- **Automatic Chunking:** Intelligent text splitting with configurable parameters
- **Per-Agent Isolation:** Documents are namespaced to agents and roles
- **Metadata Tracking:** Document creation date, size, chunk count preserved

### Security Features
- **JWT Token Management:** 15-minute session TTL, configurable refresh tokens
- **API Key Encryption:** Fernet-based encryption for LLM provider API keys
- **Role-Based Access Control:** Document access filtered by active user role
- **Keycloak Integration:** Optional SSO via Keycloak for RAGdollConfig
- **Rate Limiting:** Provider-level rate limit handling and quota tracking

---

## Architecture Highlights

```
┌─────────────────────────────────────────────────────────────┐
│                    RAGdoll System Architecture              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  RAGdollChat (3001)         RAGdollConfig (3000)            │
│  User Chat Interface        Admin Configuration UI          │
│  └──────────────────────────┬──────────────────────┘        │
│                             │ Access Keys / JWT             │
│                             ▼                               │
│                  RAGdoll Backend (8000)                     │
│                 FastAPI + MongoDB + FAISS                   │
│  ┌──────────────────────────────────────────────────┐       │
│  │ Routers:                                         │       │
│  │ • /api/chat/* (ask, transcribe, askTranscribe)   │       │
│  │ • /api/agents/* (CRUD operations)                │       │
│  │ • /api/upload/* (document ingestion)             │       │
│  │ • /api/auth/* (JWT token lifecycle)              │       │
│  │ • /api-keys/* (access key management)            │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │ Core Pipeline:                                   │       │
│  │ 1. Query Rewriting (LLM generates search query)  │       │
│  │ 2. Embedding (OpenAI / Google Gemini)            │       │
│  │ 3. Hybrid Search (FAISS + MongoDB BM25)          │       │
│  │ 4. Prompt Assembly (context + history + query)   │       │
│  │ 5. LLM Generation (OpenAI / Gemini / Idun)       │       │
│  │ 6. Function Call Parsing (optional)              │       │
│  └──────────────────────────────────────────────────┘       │
│  ┌──────────────────────────────────────────────────┐       │
│  │ Data Layer:                                      │       │
│  │ • MongoDB: agents, users, documents, contexts    │       │
│  │ • FAISS: per-agent vector indices (local)        │       │
│  │ • Keycloak: Optional SSO (RAGdollConfig)         │       │
│  └──────────────────────────────────────────────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

**Backend:**
- Python 3.11-3.12, FastAPI 0.115, Uvicorn
- MongoDB 4.11 (agents, users, documents, contexts)
- FAISS CPU (local vector search)
- OpenAI, Google Generative AI, Whisper SDKs
- PyJWT, cryptography (security)

**Frontend:**
- Next.js 15.5.2, React 19.1.0
- Radix UI (headless components)
- Tailwind CSS 4, PostCSS
- Axios, TanStack Query, React Hook Form

---

## Documentation Navigation

- **[Setup-and-Installation](Setup-and-Installation)** - Get RAGdoll running locally or in production
- **[API-Reference](API-Reference)** - Complete endpoint documentation with examples
- **[Architecture](Architecture)** - System design and component relationships
- **[Codebase-Architecture](Codebase-Architecture)** - Module breakdown and code organization
- **[RAG-Service](RAG-Service)** - FAISS vector store and retrieval pipeline
- **[LLM-Integration](LLM-Integration)** - Multi-provider LLM setup and configuration
- **[Transcription-Service](Transcription-Service)** - Audio processing and Whisper integration
- **[Config-py](Config-py)** - Environment variable reference (60+ configuration options)
- **[Routes](Routes)** - API router definitions and endpoint groups
- **[Design-Patterns](Design-Patterns)** - Architectural patterns and best practices
- **[Deployment](Deployment)** - Docker, Kubernetes, and cloud deployment guides

---

## Key Concepts

**Agent:** An autonomous AI entity with a system prompt, LLM provider configuration, embedding model, and role-based document access. Agents are multi-tenant safe; each agent has isolated FAISS vector indices.

**Role:** Permission layer within an agent that controls which documents are accessible during RAG retrieval. Users can switch roles mid-conversation to change context access.

**Access Key:** Stateless API token for chat application authentication. Hashed and stored per-agent; supports optional expiry dates.

**Context:** A chunk of text (4000 chars by default) from a source document. Retrieved during RAG pipeline and passed to LLM. Includes metadata: document name, chunk index, total chunks.

**Hybrid Search:** Combines FAISS vector similarity (semantic) with MongoDB BM25 (keyword) via configurable alpha parameter. Alpha=0.75 means 75% vector + 25% keyword weight.

---

*For questions, issues, or contributions, please refer to [Contributing](Contributing).*
