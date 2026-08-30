# API Routes (routes/)

The `src/routes/` directory organizes FastAPI routers into modules by responsibility. For full endpoint details with schemas, see [API-Reference.md](API-Reference).

## Router Organization

**File Structure:**
```
src/routes/
├── __init__.py
├── chat.py          # Chat interaction (ask, transcribe, askTranscribe)
├── agents.py        # Agent CRUD + collaboration
├── upload.py        # Document upload + ingestion
├── auth.py          # Login, refresh, logout
├── api_keys.py      # API key management
├── providers.py     # LLM/embedding provider listing
├── debug.py         # Debug logs (development)
└── progress.py      # Upload progress tracking
```

**Registration (main.py):**
```python
from fastapi import FastAPI
from src.routes import chat, agents, upload, auth, api_keys, providers, debug, progress

app = FastAPI()
app.include_router(chat.router, prefix="/api/chat", tags=["chat"])
app.include_router(agents.router, prefix="/api/agents", tags=["agents"])
app.include_router(upload.router, prefix="/api/upload", tags=["upload"])
app.include_router(auth.router, prefix="/api", tags=["auth"])
# ... etc
```

---

## Route Modules

### 1. chat.py - Chat Interaction

**Responsibility:** Chat with agents (text + audio + combined)

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/chat/ask` | Text chat with agent |
| POST | `/api/chat/transcribe` | Transcribe audio to text only |
| POST | `/api/chat/askTranscribe` | Speech + chat combined |

**Request/Response:**

```python
# POST /api/chat/ask
Request: {
  "agent_id": "uuid",
  "active_role_id": "uuid",
  "chat_log": [{"role": "user", "content": "..."}, ...],
  "access_key": "optional-api-key"
}

Response: {
  "id": "msg_uuid",
  "agent_id": "uuid",
  "active_role": "Engineer",
  "context_used": [
    {"document_name": "manual.pdf", "chunk_index": 0, "content": "..."}
  ],
  "response": "The laser fires 50 rounds...",
  "function_call": {"function_name": "activate", "function_parameters": [...]}
}
```

**Key Functions:**
- `chat_ask(command: Command)` - Main chat orchestration
- `transcribe_audio(file: UploadFile)` - Audio → text
- `ask_transcribe(file: UploadFile, command: Command)` - Combined

**Authentication:** JWT token or access_key in request body

**Error Handling:**
- 400: Invalid agent or role
- 401: Unauthorized (bad JWT/key)
- 500: LLM API failure

---

### 2. agents.py - Agent Management

**Responsibility:** Agent lifecycle (CRUD) + collaboration

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/agents` | List user's agents |
| POST | `/api/agents` | Create new agent |
| GET | `/api/agents/{agent_id}` | Get agent details |
| PATCH | `/api/agents/{agent_id}` | Update agent config |
| DELETE | `/api/agents/{agent_id}` | Delete agent |
| POST | `/api/agents/{agent_id}/copy` | Clone agent |
| GET | `/api/agents/{agent_id}/collaborators` | List collaborators |
| POST | `/api/agents/{agent_id}/collaborators` | Add collaborator |
| DELETE | `/api/agents/{agent_id}/collaborators/{user_id}` | Remove collaborator |

**Request/Response:**

```python
# POST /api/agents (Create)
Request: {
  "name": "Technical Officer",
  "prompt": "You are an experienced laser technician...",
  "llm_provider": "openai",
  "llm_model": "gpt-4o-mini",
  "llm_temperature": 0.7,
  "llm_max_tokens": 2000,
  "embedding_model": "gemini:text-embedding-004",
  "top_k": 5,
  "similarity_threshold": 0.7,
  "hybrid_search_alpha": 0.75,
  "roles": [
    {
      "name": "Engineer",
      "description": "Technical expert",
      "document_access": ["doc_uuid1", "doc_uuid2"]
    }
  ]
}

Response: {
  "id": "agent_uuid",
  "name": "Technical Officer",
  "owner_id": "user_uuid",
  "created_at": "2024-01-15T10:30:00Z",
  "roles": [...],
  "llm_config": {...}
}
```

**Key Functions:**
- `list_agents()` - User's agents
- `create_agent(req: CreateAgentRequest)` - New agent
- `update_agent(agent_id, updates: dict)` - Modify config
- `clone_agent(agent_id)` - Duplicate + rename
- `get_collaborators(agent_id)` - Collaboration list
- `add_collaborator(agent_id, user_id, access_level)` - Invite

**Authentication:** JWT required (user_id from token)

**Authorization:**
- User must own agent to modify/delete
- Collaborators can view/chat but not modify
- Owner can adjust role access

---

### 3. upload.py - Document Upload

**Responsibility:** Ingest documents into RAG system

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/upload/agent/{agent_id}` | Upload + chunk + embed document |
| GET | `/api/documents` | List agent's documents |
| DELETE | `/api/documents/{doc_id}` | Delete document + remove from FAISS |

**Request/Response:**

```python
# POST /api/upload/agent/{agent_id}
Request: {
  file: <binary>,
  role_id: "uuid"
}

Response: {
  "document_id": "doc_uuid",
  "filename": "laser_manual.pdf",
  "chunks_created": 42,
  "tokens_estimated": 12340,
  "size_bytes": 245632,
  "status": "success"
}
```

**Key Functions:**
- `upload_document_for_agent(agent_id, role_id, file)` - Main upload
- `list_documents(agent_id)` - List by agent
- `delete_document(doc_id)` - Remove + cleanup

**File Processing:**
1. Parse file (PDF, DOCX, etc.)
2. Chunk text (4000 char chunks, 200 overlap)
3. Generate embeddings (OpenAI/Gemini)
4. Store in MongoDB (contexts collection)
5. Index in FAISS (`/data/faiss_indices/agent_{uuid}.index`)

**Authentication:** JWT required

**Error Handling:**
- 400: Unsupported format
- 413: File > 50 MB
- 500: Parsing/embedding failure

---

### 4. auth.py - Authentication

**Responsibility:** JWT token lifecycle

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/login` | Get JWT token |
| POST | `/api/refresh` | Refresh expiring token |
| POST | `/api/logout` | Invalidate token |

**Request/Response:**

```python
# POST /api/login
Request: {
  "provider": "keycloak" | "google" | "github",
  "code": "auth-code",
  "redirect_uri": "http://localhost:3000/callback"
}

Response: {
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 900,  // 15 minutes
  "user": {
    "id": "user_uuid",
    "name": "Alice",
    "email": "alice@example.com"
  }
}
```

**OAuth Flow:**
1. Frontend redirects to Keycloak login page
2. User authenticates (OIDC, SAML, etc.)
3. Keycloak redirects back with auth code
4. Frontend sends code to `/api/login`
5. Backend exchanges code for access token
6. Returns JWT for subsequent requests

**JWT Structure:**
```
Header: {"alg": "HS256", "typ": "JWT"}
Payload: {
  "sub": "user_uuid",
  "email": "alice@example.com",
  "exp": 1705340400,  // Expiry (15 min from issue)
  "iat": 1705339500   // Issued at
}
Signature: HS256(secret)
```

**Token TTL:** 15 minutes (configurable: SESSION_TOKEN_TTL)

---

### 5. api_keys.py - API Key Management

**Responsibility:** User API key CRUD (for programmatic access)

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api-keys` | List user's API keys |
| POST | `/api-keys` | Create new key |
| DELETE | `/api-keys/{key_id}` | Revoke key |

**Request/Response:**

```python
# POST /api-keys
Request: {
  "name": "Production API Key"
}

Response: {
  "id": "key_uuid",
  "name": "Production API Key",
  "key": "ragdoll_sk_1a2b3c...",  // Returned only once
  "created_at": "2024-01-15T10:30:00Z",
  "expiry_date": "2025-01-15T10:30:00Z",
  "last_used": null
}
```

**Usage:** Pass `access_key` in chat request body (alternative to JWT)

```python
POST /api/chat/ask
{
  "agent_id": "...",
  "chat_log": [...],
  "access_key": "ragdoll_sk_1a2b3c..."
}
```

**Security:**
- Keys hashed in database (Fernet encryption + SHA-256)
- Full key shown only at creation (no recovery)
- Can set expiry date for rotation

---

### 6. providers.py - Provider Configuration

**Responsibility:** List available LLM/embedding providers

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/providers/llm` | Available LLM models |
| GET | `/api/providers/embedding` | Embedding models |

**Response:**

```python
# GET /api/providers/llm
{
  "providers": [
    {
      "name": "openai",
      "models": [
        {
          "id": "gpt-4o-mini",
          "label": "GPT-4o Mini",
          "cost_per_1m_tokens": 0.15,
          "context_window": 128000
        },
        {
          "id": "gpt-4",
          "label": "GPT-4",
          "cost_per_1m_tokens": 30.0,
          "context_window": 8192
        }
      ]
    },
    {
      "name": "gemini",
      "models": [
        {
          "id": "gemini-2.0-flash",
          "label": "Gemini 2.0 Flash",
          "cost_per_1m_tokens": 0.075,
          "context_window": 1000000
        }
      ]
    }
  ]
}
```

**Use:** Frontend uses to populate LLM dropdown when creating agent

---

### 7. debug.py - Debug Logging (Development)

**Responsibility:** Inspect logs for debugging

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/debug/logs` | Retrieve in-memory logs |
| DELETE | `/debug/logs` | Clear logs |

**Response:**

```python
{
  "logs": [
    {
      "timestamp": "2024-01-15T10:30:00Z",
      "level": "INFO",
      "message": "Chat request from user_123",
      "context": {"agent_id": "...", "model": "gpt-4o-mini"}
    }
  ]
}
```

**Availability:** Development only (disabled in production if DEBUG=false)

---

### 8. progress.py - Upload Progress

**Responsibility:** Track long-running upload operations

**Endpoints:**

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/progress/{task_id}` | Poll upload progress |

**Response:**

```python
{
  "task_id": "task_uuid",
  "status": "processing",  // queued, processing, completed, failed
  "progress_percent": 45,
  "current_step": "Generating embeddings (2/42 chunks)",
  "chunks_processed": 2,
  "total_chunks": 42,
  "errors": []
}
```

**Use:** Frontend polls this endpoint to show progress bar during large uploads

---

## Error Response Format

**All Errors:**
```json
{
  "detail": "Human-readable error message",
  "error_code": "INVALID_AGENT",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**HTTP Status Codes:**

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Validation error (bad input) |
| 401 | Unauthorized (missing/bad token) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not found (agent doesn't exist) |
| 413 | Payload too large (file > limit) |
| 429 | Rate limited (API quota exceeded) |
| 500 | Server error (LLM failure, DB error) |
| 503 | Service unavailable (external service down) |

---

## Authentication & Authorization

**JWT Token Flow:**
1. User logs in via Keycloak → get JWT
2. Include `Authorization: Bearer <token>` in headers
3. Middleware validates token
4. Extracts user_id from token claims
5. Checks user has permission for resource

**API Key Alternative:**
- Pass `access_key` in request body instead of JWT
- Same permissions as user

**Role-Based Access Control:**
- Agent owner: Full access (read, write, delete, share)
- Collaborator (viewer): Can chat + view documents
- Collaborator (editor): Can also modify agent config

---

## Development Best Practices

**Router Structure:**
```python
from fastapi import APIRouter, Depends, HTTPException
from src.models import Agent
from src.auth import get_current_user

router = APIRouter()

@router.get("/{agent_id}")
async def get_agent(
    agent_id: str,
    current_user = Depends(get_current_user)
):
    """Get agent by ID. User must own agent."""
    agent = await agent_dao.get_by_id(agent_id)
    if not agent or agent.owner_id != current_user.id:
        raise HTTPException(status_code=403, detail="Forbidden")
    return agent
```

**Error Handling:**
- Use FastAPI HTTPException for errors
- Include specific error_code for frontend handling
- Log full traceback for debugging
- Return 500 only for unexpected errors

**Async/Await:**
- All I/O (DB, LLM API) should be awaited
- Use asyncio.gather() for parallel operations

---

See [API-Reference.md](API-Reference) for request/response schemas. See [Pipeline.md](Pipeline) for chat flow orchestration. See [Codebase-Architecture.md](Codebase-Architecture) for module details.