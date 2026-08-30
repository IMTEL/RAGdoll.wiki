# RAGdoll System Architecture

RAGdoll is a FastAPI-based RAG (Retrieval-Augmented Generation) system enabling intelligent, document-grounded conversations with configurable AI agents. This page details core architectural decisions, system components, data flows, quality attributes, and design patterns.

---

## Technology Stack

**Backend:**
- FastAPI 0.115.8, Uvicorn server, Python 3.11, Port 8000
- Async request handling with native asyncio support
- JWT authentication (15-min TTL), Fernet encryption (base64-encoded keys)

**Database & Storage:**
- MongoDB 4.11.1: Collections for agents, contexts, documents, users
- **FAISS (LOCAL-ONLY):** Per-agent vector indices at `/data/faiss_indices/agent_{uuid}.index`
  - IndexFlatL2: Euclidean L2 distance, L2-normalized vectors for cosine similarity
  - **CRITICAL:** FAISS is NOT cloud-based; indices are local to deployment only
  - Per-agent isolation: Each agent maintains independent index

**LLM & Embeddings:**
- **LLM Providers:** OpenAI (gpt-4o-mini default, gpt-4, gpt-4o), Gemini (gemini-2.0-flash, gemini-1.5-pro), NTNU Idun (custom HTTP), Mock (testing)
- **Embedding Models:** OpenAI text-embedding-3-small (384 dims), text-embedding-3-large (3072 dims), Google text-embedding-004 (768 dims)
- Batch processing for efficiency

**Audio & Processing:**
- Whisper: Base model (39M), 16 kHz mono, 25MB file limit
- unstructured[all-docs]: Document parsing (PDF, DOCX, XLSX, PPTX, TXT, MD, HTML)
- Auto 4000-char chunks with 200-char overlap

**Frontends:**
- RAGdollChat: Next.js 15.5.2, React 19.1.0, Port 3001 (user chat)
- RAGdollConfig: Next.js 15.5.2, React 19.1.0, Port 3000 (admin dashboard)

---

## Core Architectural Decisions

### 1. Agent-Based Encapsulation (CRITICAL)

**Decision:** Each AI agent is a first-class entity bundling:
- LLM configuration (provider, model, temperature, token limits)
- RAG parameters (hybrid_search_alpha: 0.75 default, chunk size, top_k results)
- Document access control via roles
- Custom system prompt

**Rationale:**
- Supports multi-tenant scenarios (multiple agents per deployment)
- Isolated configuration enables A/B testing, per-agent optimization
- Role-based access grants fine-grained control over document visibility

**Data Model:**
```
Agent {
  id: UUID
  name: string
  description: string
  prompt: string
  llm_provider: "openai" | "gemini" | "idun" | "mock"
  llm_model: string
  llm_temperature: float (0.0-2.0)
  llm_max_tokens: int
  embedding_model: string
  hybrid_search_alpha: float (0.75 default)
  roles: List[Role]
}

Role {
  name: string
  description: string
  document_access: List[document_uuid]
}
```

### 2. Separation of Concerns: MongoDB + FAISS + LLM (CRITICAL)

**Decision:** Store metadata & chunks separately from vectors, and keep LLM calls isolated.

**Components:**
- **MongoDB:** Document metadata, chunk text, user profiles, access control
  - Collections: agents, documents, contexts, users, api_keys
  - BM25 index on context.text for keyword search
  
- **FAISS:** Vector embeddings only, LOCAL per-agent
  - IndexFlatL2 for exact L2 distance (O(n) search)
  - A local `.npy` sidecar stores chunk metadata; contexts are also persisted in MongoDB
  - Path: `/data/faiss_indices/agent_{uuid}.index`
  
- **LLM API:** Stateless generation, no caching of results
  - Used for generating responses, not for retrieval
  - Providers swappable via Strategy pattern

**Rationale:**
- Decoupling enables independent scaling (e.g., increase MongoDB replicas for reads)
- FAISS stays local; no cloud dependency or latency
- Clear data flow: retrieve → synthesize → generate

### 3. Hybrid Search: Semantic + Keyword (Alpha-Weighted)

**Decision:** Blend FAISS semantic search (vector similarity) with MongoDB BM25 (keyword match) using weighted alpha.

**Implementation:**
```
score = alpha * faiss_score + (1 - alpha) * bm25_score
default alpha = 0.75  (75% semantic, 25% keyword)
```

**Rationale:**
- Semantic search finds conceptually similar chunks; keyword search handles exact matches
- Alpha tunable per agent for use-case optimization
- Hybrid approach reduces hallucination from purely semantic retrieval

**Example Flow:**
1. Query: "How do I reset my password?"
2. FAISS returns top-10 semantically similar chunks (alpha * score)
3. MongoDB BM25 ranks chunks with "password", "reset" keywords ((1-alpha) * score)
4. Merge and re-rank; top-k selected for prompt assembly

### 4. Role-Based Document Access Control

**Decision:** Documents assigned to roles; each chat session bound to active role → filters visible documents.

**Access Flow:**
```
User → Agent + Role → Document Access List → Retrieve from subset
```

**Rationale:**
- Multi-role agents (tier1_support vs. tier2_support) see different knowledge bases
- Auditable access: log which role accessed which documents
- Prevents accidental exposure of confidential data

**Example:**
```json
{
  "agent_id": "agent_uuid",
  "roles": [
    {
      "name": "tier1_support",
      "document_access": ["doc_1", "doc_2"]  // Public FAQs
    },
    {
      "name": "tier2_support",
      "document_access": ["doc_1", "doc_2", "doc_3", "doc_4"]  // + confidential docs
    }
  ]
}
```

### 5. Provider-Agnostic LLM Interface (Strategy Pattern)

**Decision:** Define LLM protocol; support OpenAI, Gemini, NTNU Idun, Mock without code changes.

**Protocol:**
```python
class LLM(Protocol):
  def generate(self, prompt: str, max_tokens: int | None = None,
         temperature: float | None = None) -> str:
        """Generate response from prompt."""
        ...

# Implementations: OpenAILLM, GeminiLLM, IdunLLM, MockLLM
llm = create_llm(provider="openai", model="gpt-4o-mini", api_key="...")
response = llm.generate(prompt)
```

**Rationale:**
- Swap providers at runtime by changing config
- Facilitates testing (MockLLM)
- Supports NTNU's custom Idun API for on-premise deployments

**Factory Pattern:**
```python
def create_llm(provider: str, model: str, api_key: str) -> LLM:
    if provider == "openai":
        return OpenAILLM(model, api_key)
    elif provider == "gemini":
        return GeminiLLM(model, api_key)
    elif provider == "idun":
        return IdunLLM(model, base_url)
    else:
        return MockLLM()
```

### 6. FAISS as Local Vector Store (NOT Cloud-Based - CRITICAL EMPHASIS)

**Decision:** Store embedding vectors locally in FAISS indices; never use cloud vector DBs.

**Storage:**
```
/data/faiss_indices/
├── agent_{uuid}.index          # FAISS IndexFlatL2 binary
└── agent_{uuid}_metadata.npy   # Chunk metadata for reverse lookup
```

**Lifecycle:**
1. Document upload → extract chunks → embed with OpenAI/Google
2. Store vectors in FAISS index for agent
3. Store contexts (text, metadata) in MongoDB
4. On query: embed query → search FAISS → fetch text from MongoDB

**Rationale:**
- Low latency: no network round-trip to cloud
- Cost: no API calls per search
- Privacy: embeddings never leave deployment
- Isolation: per-agent indices prevent cross-agent vector leakage

**Critical Constraint:** Backup FAISS indices as `.tar.gz`; restore from local snapshots only.

### 7. Embedding Model Flexibility

**Decision:** Support multiple embedding models; cache singleton instances.

**Models:**
- OpenAI text-embedding-3-small: 384 dims, fast, default
- OpenAI text-embedding-3-large: 3072 dims, high-quality
- Google text-embedding-004: 768 dims, multilingual

**Singleton Pattern:**
```python
_embedding_cache = {}

def get_embedding_model(provider: str, model: str):
    key = f"{provider}:{model}"
    if key not in _embedding_cache:
        _embedding_cache[key] = EmbeddingModel(provider, model)
    return _embedding_cache[key]
```

**Rationale:**
- Avoid loading same model multiple times
- Support multi-lingual deployments
- Allow per-agent model selection

---

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      Users / Clients                        │
│              (RAGdollChat, RAGdollConfig, API)              │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP/WebSocket
                         ↓
         ┌───────────────────────────────────┐
         │      FastAPI Backend (Port 8000)   │
         │  ┌─────────────────────────────┐  │
         │  │   Router Modules (8)        │  │
         │  │ • chat.py (ask, transcribe) │  │
         │  │ • agents.py (CRUD + roles)  │  │
         │  │ • upload.py (document ingestion)
         │  │ • auth.py (JWT, login)      │  │
         │  │ • api_keys.py (key mgmt)    │  │
         │  │ • providers.py (enum)       │  │
         │  │ • progress.py (upload status)
         │  │ • debug.py (dev endpoints)  │  │
         │  └─────────────────────────────┘  │
         │             │                      │
         │  ┌──────────┴──────────┬──────┐   │
         │  │                     │      │   │
         │  ↓                     ↓      ↓   │
         │ Pipeline          LLM Providers │
         │  (8 steps)         (Factory)    │
         │ 1. Generate Query  OpenAI       │
         │ 2. Embed           Gemini       │
         │ 3. Hybrid Search   NTNU Idun    │
         │ 4. Assemble Prompt Mock         │
         │ 5. Call LLM                     │
         │ 6. Parse Response               │
         │ 7. Format                       │
         │ 8. Stream                       │
         └───────────────────────────────────┘
             │                │                │
             ↓                ↓                ↓
    ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
    │  FAISS      │  │   MongoDB    │  │  LLM APIs    │
    │ (LOCAL)     │  │   4.11.1     │  │  (OpenAI,    │
    │ Per-Agent   │  │              │  │   Gemini,    │
    │ Indices     │  │ Collections: │  │   NTNU Idun) │
    │ IndexFlatL2 │  │ • agents     │  └──────────────┘
    │             │  │ • documents  │
    │ /data/faiss │  │ • contexts   │
    │ _indices/   │  │ • users      │
    │ agent_*.idx │  │ • api_keys   │
    └─────────────┘  └──────────────┘
```

---

## Chat Request Flow

The registered `POST /api/chat/ask` endpoint uses this synchronous request/response path:

1. **Authorize** - Load the agent, validate its access key, and validate the requested role.
2. **Build a retrieval query** - The configured LLM rewrites the current message using recent chat history unless `context_aware_retrieval` is disabled.
3. **Embed and retrieve** - Create an embedding, search local per-agent FAISS and local BM25 keyword results, then apply the agent's `hybrid_search_alpha`, `top_k`, and `similarity_threshold`.
4. **Assemble the prompt** - Combine chat history, agent prompt, role description, allowed functions, retrieved context, and game context.
5. **Generate and parse** - Call the configured LLM and parse either a plain response or supported function-call syntax.
6. **Return JSON** - Return `{"response": "..."}`. The standard endpoint does not stream tokens.

**Execution Flow:**
```
User Query
  ↓
Parse + validate (Pydantic)
  ↓
Embed query vector
  ↓
FAISS search (top-k) + MongoDB BM25 blend (alpha)
  ↓
Retrieve full context from MongoDB
  ↓
Build system prompt + contexts + chat history
  ↓
Call LLM provider
  ↓
Parse plain text or function-call response
  ↓
Return HTTP JSON response
```

---

## Deployment Architecture

**Docker Compose (Development & Staging):**
```
Services:
• backend-service: FastAPI + Python
• mongodb: Document store
• keycloak: OAuth2/OpenID provider
• nginx: Reverse proxy (SSL, load balancing)
• frontend-service: RAGdollConfig
• chat-service: RAGdollChat

Volumes:
/data/faiss_indices/      ← CRITICAL: Local FAISS indices
/data/mongodb_data/       ← Database persistence
/etc/nginx/conf.d/        ← Reverse proxy config
```

**Kubernetes:** Kubernetes manifests are not present in this repository. The Compose configuration is the documented deployment implementation; treat Kubernetes sizing and high-availability design as future work, not an existing capability.

**Configuration:** The implemented names include `MONGODB_URI`, `MONGODB_DATABASE`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `IDUN_API_BASE_URL`, `FERNET_KEY`, `JWT_SECRET`, `SESSION_TOKEN_TTL`, and `CORS_ALLOWED_ORIGINS`. FAISS uses the fixed local `/data/faiss_indices` directory rather than a `FAISS_INDEX_PATH` setting. See [Config-py.md](Config-py) for the current inventory.

---

## Quality Attributes

### Performance

No latency SLOs or benchmarks are defined in the repository. FAISS uses exact `IndexFlatL2` search, so search cost grows linearly with the number of vectors. Measure query latency with representative agent indexes before setting production targets.

### Scalability

FAISS stores are held in memory per backend process and persisted to a local Docker volume. The repository does not implement shared-index coordination, replication, or a distributed FAISS deployment; multiple writers against one shared index require a deliberate concurrency design.

### Reliability

- LLM and embedding errors are mapped to application errors where supported by provider clients.
- Retrieval exceptions are caught by the pipeline and result in an empty context set; the request can still continue to the LLM.
- This repository does not implement an LLM retry policy, circuit breaker, structured JSON logging, or automated FAISS backup.

### Security

- **JWT:** 15-min access token TTL, refresh token rotation
- **Encryption:** Fernet (symmetric) for sensitive fields
- **RBAC:** Roles filter document access; validated on every query
- **Input Validation:** Pydantic models enforce schemas
- **Secrets:** Environment variables for API keys (not in code)

### Maintainability

- **12 Design Patterns:** Factory, Singleton, DAO, DTO, Observer, Chain of Responsibility, Repository, Template Method, DI, Adapter, Decorator, Strategy (see [Design-Patterns.md](Design-Patterns))
- **Type Hints:** Full Python type annotations
- **Async/Await:** FastAPI request handlers are async, while the provider `generate` interface is synchronous
- **Modular Structure:** Clear separation (routes, pipeline, llm, rag_service, models, utils)

---

## Data Model Overview

### Agents
```json
{
  "_id": ObjectId,
  "id": "uuid",
  "name": "Customer Support Bot",
  "owner_id": "uuid",
  "llm_provider": "openai",
  "llm_model": "gpt-4o-mini",
  "temperature": 0.7,
  "system_prompt": "You are a helpful customer support agent...",
  "hybrid_search_alpha": 0.75,
  "roles": [
    {
      "name": "tier1",
      "description": "First-level support",
      "document_access": ["doc_uuid_1", "doc_uuid_2"]
    }
  ],
  "created_at": ISODate,
  "updated_at": ISODate
}
```

### Documents
```json
{
  "_id": ObjectId,
  "id": "uuid",
  "name": "FAQ.pdf",
  "agent_id": "uuid",
  "size_bytes": 102400,
  "chunk_count": 15,
  "created_at": ISODate
}
```

### Contexts (Chunks)
```json
{
  "_id": ObjectId,
  "agent_id": "uuid",
  "document_id": "uuid",
  "chunk_id": "uuid",
  "chunk_index": 0,
  "total_chunks": 15,
  "text": "This is the content of chunk 0...",
  "document_name": "FAQ.pdf"
}
```

### Users
```json
{
  "_id": ObjectId,
  "id": "uuid",
  "name": "John Doe",
  "email": "john@example.com",
  "owned_agents": ["agent_uuid_1"],
  "collaborating_agents": ["agent_uuid_2"],
  "api_keys": ["key_uuid_1"]
}
```

---

## Design Patterns Used

1. **Factory Pattern** - `create_llm()` function routes to correct LLM implementation
2. **Strategy Pattern** - LLM protocol with 4 implementations (OpenAI, Gemini, Idun, Mock)
3. **Singleton Pattern** - `FAISSVectorStoreManager`, `get_embedding_model()`, `get_whisper_model()`
4. **DAO Pattern** - `AgentDAO`, `DocumentDAO`, `ContextDAO`, `UserDAO` for persistence
5. **DTO Pattern** - Pydantic models (`Command`, `Message`, `Agent`, `Role`) for data transfer
6. **Observer Pattern** - Progress tracking with callbacks during upload
7. **Chain of Responsibility** - FastAPI middleware stack (auth, logging, error handling)
8. **Repository Pattern** - `HybridSearchRepository` blends FAISS + MongoDB queries
9. **Template Method Pattern** - Document processing pipeline (load → extract → chunk → embed → index)
10. **Dependency Injection** - FastAPI `Depends()` for auth, db connections
11. **Adapter Pattern** - Embedding model wrappers (OpenAI, Google) → unified interface
12. **Decorator Pattern** - `@retry_on_failure` for resilient API calls

See [Design-Patterns.md](Design-Patterns) for detailed code examples.

---

## Extension Points

**Adding New LLM Provider:**
1. Implement `LLM` protocol with `generate()` method
2. Add case in `create_llm()` factory
3. Configure API key in `.env`
4. Set `LLM_PROVIDER` and model name

**Adding New Embedding Model:**
1. Implement `Embedding` interface
2. Update `EMBEDDING_PROVIDER` config
3. FAISS indices remain compatible (vectors are opaque)

**Adding New Document Format:**
1. Register parser in `unstructured` library or extend chunker
2. Update `SUPPORTED_FORMATS` config
3. Test chunking on sample file

---

## Related Documentation

- [Config-py.md](Config-py) - All 60+ environment variables
- [API-Reference.md](API-Reference) - 45+ endpoint documentation
- [Routes.md](Routes) - 8 router modules in detail
- [RAG-Service.md](RAG-Service) - FAISS + hybrid search implementation
- [Pipeline.md](Pipeline) - 8-step chat pipeline orchestration
- [Design-Patterns.md](Design-Patterns) - 12 patterns with code examples
- [Diagrams.md](Diagrams) - System architecture, data flows, deployment
- [Deployment.md](Deployment) - Docker, Kubernetes, monitoring, backup

---

**Key Takeaway:** RAGdoll's architecture prioritizes agent-based encapsulation, local FAISS vector storage (NOT cloud), role-based access control, hybrid semantic+keyword search, and provider-agnostic LLM integration for maximum flexibility and cost efficiency.
