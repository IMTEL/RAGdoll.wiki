# Codebase Architecture

Detailed breakdown of RAGdoll's source code structure, components, and their interactions. For high-level architecture, see [Architecture.md](Architecture).

## Directory Structure

```
RAGdoll/
├── src/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app initialization
│   ├── config.py                # 60+ environment variables
│   ├── constants.py             # Global constants
│   ├── globals.py               # Global singletons
│   ├── pipeline.py              # Chat orchestration (8-step pipeline)
│   ├── llm.py                   # LLM provider abstraction (4 implementations)
│   ├── transcribe.py            # Audio-to-text (Whisper)
│   ├── whisper_model.py         # Whisper model caching
│   ├── context_upload.py        # Document upload + chunking + embedding
│   ├── streaming_ws.py          # WebSocket real-time streaming
│   │
│   ├── routes/                  # 8 endpoint router modules
│   │   ├── chat.py              # /api/chat/* (ask, transcribe, askTranscribe)
│   │   ├── agents.py            # /api/agents/* (CRUD + collab)
│   │   ├── upload.py            # /api/upload/* (document ingestion)
│   │   ├── auth.py              # /api/auth/* (login, refresh, logout)
│   │   ├── api_keys.py          # /api-keys/* (API key management)
│   │   ├── providers.py         # /api/providers (LLM/embedding listing)
│   │   ├── debug.py             # Development endpoints
│   │   └── progress.py          # Upload progress tracking
│   │
│   ├── models/                  # Pydantic data models
│   │   ├── agent.py             # Agent (LLM config, roles, RAG params)
│   │   ├── command.py           # Chat request (chat_log, role_id)
│   │   ├── context.py           # Retrieved document chunk
│   │   ├── document.py          # Document metadata
│   │   ├── message.py           # Chat message (role + content)
│   │   ├── user.py              # User profile + API keys
│   │   └── ...
│   │
│   ├── auth/                    # Authentication & authorization
│   │   ├── jwt_handler.py       # JWT token generation/validation
│   │   ├── crypto_utils.py      # Fernet key encryption
│   │   └── access_service.py    # Role-based access control
│   │
│   ├── rag_service/             # RAG orchestration
│   │   ├── __init__.py
│   │   ├── vector_store.py      # FAISS index management
│   │   ├── embedding.py         # Embedding model wrappers
│   │   ├── hybrid_search.py     # Vector + keyword search blending
│   │   │
│   │   └── dao/                 # Data access objects (DAO pattern)
│   │       ├── agent_dao.py     # MongoDB: agents collection
│   │       ├── document_dao.py  # MongoDB: documents collection
│   │       ├── context_dao.py   # MongoDB: contexts + hybrid search
│   │       └── user_dao.py      # MongoDB: users collection
│   │
│   ├── graph/                   # (Optional) Knowledge graph
│   ├── scraper_service/         # (Optional) Web scraping
│   └── utils/                   # Utility functions
│
├── tests/                       # Pytest test suite
│   ├── conftest.py              # Shared fixtures
│   ├── test_*.py                # Test modules
│   └── dao/                     # DAO layer tests
│
├── docker-compose.yml           # Local dev: backend + mongo + redis
├── Dockerfile                   # Backend container
└── pyproject.toml               # Dependencies (FastAPI, Pydantic, etc.)
```

---

## Core Modules

### 1. main.py - FastAPI App Initialization

**Responsibilities:**
- Create FastAPI application
- Register all route modules
- Configure CORS and middleware
- Initialize global singletons (Whisper, FAISS manager, DAO factory)
- Define startup/shutdown hooks

**Key Exports:**
```python
app: FastAPI  # Main application instance
```

**Initialization Order:**
1. Load config from environment
2. Create FastAPI(title="RAGdoll", ...)
3. Register auth middleware
4. Register routes: chat, agents, upload, auth, etc.
5. Initialize singletons: get_whisper_model(), FAISSVectorStoreManager.instance()
6. Start event loop (async)

---

### 2. pipeline.py - Chat Orchestration (8-Step Pipeline)

**Responsibilities:**
- Orchestrate full chat request processing
- Coordinate LLM, embedding, and retrieval services
- Assemble system prompts with agent config and document contexts
- Parse LLM responses for function calls

**Main Functions:**

```python
def generate_retrieval_query(
    command: Command,
    agent: Agent,
    role_prompt: str = None
) -> str:
    """Rewrite user message for better retrieval."""
    # Uses LLM to make query standalone
    # Replaces pronouns with explicit references

def assemble_prompt_with_agent(
    command: Command,
    agent: Agent
) -> dict:
    """Full orchestration: embedding → retrieval → prompt assembly → LLM → parse"""
    # 1. Generate retrieval query
    # 2. Embed query
    # 3. Hybrid search (FAISS + BM25)
    # 4. Assemble full prompt
    # 5. Call LLM
    # 6. Parse function calls
    # Returns: {"response": str, "contexts_used": [Context, ...], ...}

def chat_history_prompt_section(
    command: Command,
    limit: int = 100
) -> str:
    """Format last N messages as prompt section."""
```

**Integration Points:**
- Calls: `llm.generate()` for query rewriting + main response
- Calls: `embedding_model.get_embedding()` for query vector
- Calls: `rag_service.hybrid_search()` for context retrieval
- Returns: Full response dict with contexts and function calls

---

### 3. llm.py - Provider Abstraction (Strategy Pattern)

**Responsibilities:**
- Define LLM interface
- Implement 4 LLM providers (OpenAI, Gemini, Idun, Mock)
- Handle authentication and API calls
- Classify errors (recoverable vs fatal)

**Interface:**
```python
class LLM:
    def generate(
        self,
        prompt: str,
        max_tokens: int = 2000,
        temperature: float = 0.7
    ) -> str:
        """Generate text response."""

class OpenAILLM(LLM): ...  # gpt-4o-mini, gpt-4, gpt-4o
class GeminiLLM(LLM): ...  # gemini-2.0-flash, gemini-1.5-pro
class IdunLLM(LLM): ...    # Custom HTTP endpoint (NTNU)
class MockLLM(LLM): ...    # Testing + offline
```

**Error Handling:**
```python
class LLMAPIError(Exception):
    """Recoverable: auth, quota, model not found"""
    http_code: int  # 401, 429, 404, etc.

class LLMGenerationError(Exception):
    """Unrecoverable: network, malformed response"""
```

**Factory:**
```python
def create_llm(provider: str, model: str, api_key: str) -> LLM:
    if provider == "openai":
        return OpenAILLM(model, api_key)
    elif provider == "gemini":
        return GeminiLLM(model, api_key)
    ...
```

---

### 4. config.py - Environment Variables (60+)

**Organization:**
```
General (4)          ENV, RUNNING_TESTS, DEBUG, DISABLE_AUTH
LLM Provider (10)    MODEL, GPT_MODEL, GEMINI_MODEL, IDUN_MODEL, ...
Embedding (2)        EMBEDDING_MODEL, EMBEDDING_API_KEY
MongoDB (6)          MONGODB_URI, MONGODB_DATABASE, collection names
FAISS (2)            FAISS_INDEX_PATH, FAISS_DIMENSION
RAG (5)              RAG_DATABASE_SYSTEM, RETRIEVAL_TOP_K, ...
JWT & Security (7)   JWT_TOKEN_SECRET, SESSION_TOKEN_TTL, ...
Keycloak (6)         KEYCLOAK_BASE_URL, KEYCLOAK_REALM, ...
Upload (4)           MAX_UPLOAD_SIZE_MB, CHUNK_SIZE_CHARS, ...
Transcription (3)    WHISPER_MODEL, WHISPER_LANGUAGE, ...
Service Ports (3)    BACKEND_PORT, RAGDOLL_CONFIG_UI, RAGDOLL_CHAT_UI
Access Control (2)   ACCESS_SERVICE, AUTH_SERVICE
Logging (2)          LOG_LEVEL, LOG_FORMAT
```

**Type:** Pydantic `BaseSettings` with environment variable loading

**Access Pattern:**
```python
from src.config import settings
print(settings.MONGODB_URI)          # "mongodb://localhost:27017"
print(settings.RETRIEVAL_TOP_K)      # 5
print(settings.JWT_TOKEN_SECRET)     # Loaded from env
```

---

### 5. models/ - Data Models (Pydantic)

**Core Models:**

| Model | Purpose | Fields |
|-------|---------|--------|
| `Agent` | LLM config + RAG params + roles | id, name, llm_provider, llm_model, roles[], prompt, top_k, similarity_threshold, hybrid_search_alpha |
| `Role` | Document access control | name, description, document_access[] (doc UUIDs) |
| `Command` | Chat request | agent_id, active_role_id, chat_log[], access_key |
| `Message` | Single chat turn | role ("user"/"assistant"/"system"), content |
| `Context` | Retrieved document chunk | text, document_id, document_name, chunk_index, chunk_id, total_chunks |
| `Document` | Document metadata | id, name, agent_id, size_bytes, created_at, role_id |
| `User` | User profile | id, auth_provider, provider_user_id, name, email, owned_agents[], collaborating_agents[], api_keys[] |
| `AccessKey` | API key for user | id, key (hashed), name, expiry_date, created, last_use |

**Validation:**
- All models use Pydantic v2 for validation
- Config classes define extra field handling, JSON schema generation
- Circular dependencies handled via forward references

---

### 6. rag_service/ - Retrieval Augmented Generation

**Submodules:**

**embedding.py:**
- `OpenAIEmbedding(model_name, api_key)` - text-embedding-3-{small,large}
- `GoogleEmbedding(model_name, api_key)` - text-embedding-004
- Interface: `get_embedding(text: str) -> np.ndarray`

**vector_store.py (FAISS):**
- `FAISSVectorStore` - Wraps IndexFlatL2, handles add/search
- `FAISSVectorStoreManager` (Singleton) - Per-agent index management
  - `get_store(agent_id, dim)` - Get or create store
  - `add_vector(agent_id, vector)` - Add embedding
  - Methods handle persistence to `/data/faiss_indices/agent_{uuid}.index`

**hybrid_search.py:**
- `hybrid_search(...)` - Blends FAISS + MongoDB BM25
  - Parameters: agent_id, query_embedding, query_text, alpha, top_k, threshold
  - Returns: Sorted list of Context with combined_score

**dao/ (Data Access Layer):**
- `AgentDAO` - CRUD for agents (create, read, delete, list by user)
- `DocumentDAO` - Create, read, list documents per agent
- `ContextDAO` - Retrieve chunks for agent (hybrid search logic)
- `UserDAO` - User profile management
- Factory pattern: `get_dao(type)` switches on config.RAG_DATABASE_SYSTEM

---

### 7. routes/ - API Endpoints (8 Modules)

**chat.py** (3 endpoints):
```
POST /api/chat/ask             - Chat with agent
POST /api/chat/transcribe      - Transcribe audio
POST /api/chat/askTranscribe   - Speech + chat
```

**agents.py** (15+ endpoints):
```
GET    /api/agents             - List agents for user
POST   /api/agents             - Create new agent
GET    /api/agents/{id}        - Get agent details
PATCH  /api/agents/{id}        - Update agent config
DELETE /api/agents/{id}        - Delete agent
POST   /api/agents/{id}/copy   - Duplicate agent

GET    /api/agents/{id}/collaborators      - List collaborators
POST   /api/agents/{id}/collaborators      - Add collaborator
DELETE /api/agents/{id}/collaborators/{uid} - Remove
```

**upload.py**:
```
POST   /api/upload/agent/{agent_id}  - Upload document + chunk + embed
GET    /api/documents?agent_id={id}  - List agent's documents
DELETE /api/documents/{doc_id}       - Delete document
```

**auth.py**:
```
POST   /api/login              - JWT token exchange
POST   /api/refresh            - Refresh expired token
POST   /api/logout             - Invalidate token
```

**api_keys.py**:
```
GET    /api-keys               - List user's API keys
POST   /api-keys               - Create new key
DELETE /api-keys/{key_id}      - Delete key
```

**providers.py**:
```
GET    /api/providers/llm      - Available LLM models + pricing
GET    /api/providers/embedding - Embedding models
```

---

### 8. auth/ - Authentication & Authorization

**jwt_handler.py:**
- `create_token(user_id, ttl=15min) -> str` - Generate JWT
- `decode_token(token: str) -> dict` - Validate + extract claims
- TTL: 15 minutes (SESSION_TOKEN_TTL)

**crypto_utils.py:**
- `encrypt_key(key: str, master_key: str) -> str` - Fernet encryption
- `decrypt_key(encrypted: str, master_key: str) -> str`
- Used for: API keys, LLM credentials

**access_service.py:**
- Role-based access control (RBAC)
- `can_access_document(user_id, doc_id, role_id) -> bool`
- Checks: User owns agent → Agent has role → Role accesses document

---

## Data Flow: Document Upload

```
User Uploads File (UI)
    ↓
POST /api/upload/agent/{agent_id} (routes/upload.py)
    ↓
process_file_and_store(file, agent_id, role_id) [context_upload.py]
    ├─ Parse file (PDF/DOCX/etc)
    ├─ Chunk text (4000 char chunks, 200 char overlap)
    ├─ Generate embeddings via embedding_model.get_embedding()
    │   └─ OpenAI (384 dims) or Gemini (768 dims)
    ├─ Store in MongoDB via DocumentDAO + ContextDAO
    ├─ Store vectors in FAISS via FAISSVectorStoreManager
    └─ Return document_id + chunk_count
    ↓
Response to client
```

---

## Singleton Pattern (globals.py)

**Why?** Some objects expensive to create (Whisper model, FAISS manager):

```python
# First call: Initialize
whisper_model = get_whisper_model()  # Downloads + loads (~30s)

# Subsequent calls: Cached
whisper_model = get_whisper_model()  # Returns cached (<1ms)

# Same for FAISS:
faiss_mgr = FAISSVectorStoreManager.instance()  # Singleton
```

---

## Testing Strategy

**Test Organization:**
- `test_auth*` - JWT and access control
- `test_config*` - Configuration loading
- `test_chat*` - Chat pipeline (mocked LLM)
- `test_upload*` - Document ingestion
- `test_*_dao` - DAO layer (MongoDB mocked)

**Fixtures:**
- `conftest.py` - Shared fixtures (mock DB, test agent, etc.)
- FastAPI TestClient for endpoint testing

**CI/CD:**
- `pytest` runs all tests
- Coverage tracked for core modules

---

See [Pipeline.md](Pipeline) for pipeline details. See [Config-py.md](Config-py) for configuration. See [Routes.md](Routes) for API reference.