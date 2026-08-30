# API Reference

Complete API documentation for RAGdoll backend microservice (FastAPI). All endpoints run on the backend server (default: http://localhost:8000).

## Base Configuration

- **Base URL:** `http://localhost:8000` (or your deployment URL)
- **Authentication:** JWT tokens (Bearer token) or API access keys (per-agent)
- **Content-Type:** JSON for most endpoints; the transcription and upload endpoints use `multipart/form-data`.
- **Streaming:** The routes registered by `src/main.py` are HTTP endpoints. `streaming_ws.py` contains a WebSocket prototype, but it is not registered in the application.

---

## 1. Chat Endpoints

Primary endpoints for conversational AI and transcription. Defined in `src/routes/chat.py`.

### POST /api/chat/ask
Sends a text query to an agent and retrieves a response using RAG pipeline.

**Parameters:**
```json
{
  "agent_id": "string",
  "chat_log": [
    {"role": "user", "content": "string"},
    {"role": "assistant", "content": "string"}
  ],
  "active_role_id": "string (optional)",
  "access_key": "string (optional)"
}
```

**Response (200 OK):**
```json
{
  "response": "string"
}
```

**Errors:**
- 400: Invalid agent_id or malformed chat_log
- 401: Access key invalid or expired
- 402: LLM provider quota exceeded
- 403: Insufficient permissions for active_role
- 404: Agent or model not found
- 429: Rate limit exceeded
- 503: LLM service unavailable

---

### POST /api/chat/transcribe
Transcribes audio file to text using OpenAI Whisper.

**Parameters (multipart/form-data):**
- `audio`: Audio file (maximum 25MB; browser-recorded formats require ffmpeg in the backend container)
- `language`: (optional) Language code (e.g., "en", "no")

**Response (200 OK):**
```json
{
  "success": true,
  "transcription": "Transcribed audio text",
  "server_processed": true,
  "processing_time_seconds": 0.123,
  "processor": "Server-based Whisper"
}
```

**Errors:**
- 400: Invalid audio format
- 413: File exceeds 25MB limit
- 503: Whisper service unavailable

---

### POST /api/chat/askTranscribe
Combined endpoint: transcribes audio AND generates LLM response in single request.

**Parameters (multipart/form-data):**
- `file`: Audio file (.wav, .mp3, .m4a, .ogg - max 25MB)
- `agent_id`: string
- `chat_log`: JSON array of messages
- `active_role_id`: (optional) string
- `access_key`: (optional) string
- `language`: (optional) Language code

**Response (200 OK):**
```json
{
  "transcription": {
    "text": "User's spoken message",
    "language": "en"
  },
  "response": {
    "response": "LLM's response text",
    "context_used": [...],
    "function_call": {...}
  }
}
```

---

## 2. Agent Management Endpoints

CRUD operations for AI agents. Defined in `src/routes/agents.py`. All require JWT authentication.

### GET /api/agents/
Lists all agents owned or collaborated on by authenticated user.

**Authentication:** Bearer token (JWT)

**Response (200 OK):**
```json
{
  "agents": [
    {
      "id": "uuid",
      "name": "Agent Name",
      "description": "string",
      "prompt": "System prompt text",
      "llm_provider": "openai|gemini|idun",
      "llm_model": "gpt-4o-mini",
      "llm_temperature": 0.7,
      "llm_max_tokens": 2000,
      "embedding_model": "openai:text-embedding-3-small",
      "roles": [
        {
          "name": "role_id",
          "description": "Role description",
          "document_access": ["doc_id_1", "doc_id_2"]
        }
      ],
      "status": "active|inactive|archived",
      "response_format": "text|json|markdown",
      "top_k": 5,
      "similarity_threshold": 0.5,
      "hybrid_search_alpha": 0.75,
      "context_aware_retrieval": true,
      "last_updated": "2024-01-01T00:00:00Z",
      "access_key": [
        {
          "id": "uuid",
          "name": "Production Key",
          "expiry_date": "2025-01-01T00:00:00Z",
          "created": "2024-01-01T00:00:00Z",
          "last_use": "2024-01-15T10:30:00Z"
        }
      ]
    }
  ]
}
```

---

### POST /api/agents/
Creates a new agent.

**Parameters:**
```json
{
  "name": "string",
  "description": "string",
  "prompt": "string (system prompt)",
  "llm_provider": "openai|gemini|idun",
  "llm_model": "string",
  "llm_temperature": 0.7,
  "llm_max_tokens": 2000,
  "llm_api_key": "string",
  "embedding_model": "openai:text-embedding-3-small|gemini:text-embedding-004",
  "embedding_api_key": "string",
  "roles": [
    {
      "name": "string",
      "description": "string",
      "document_access": ["doc_id_1"]
    }
  ],
  "status": "active",
  "response_format": "text",
  "top_k": 5,
  "similarity_threshold": 0.5,
  "hybrid_search_alpha": 0.75,
  "context_aware_retrieval": true
}
```

**Response (201 Created):**
```json
{
  "id": "uuid",
  "name": "string",
  ...
}
```

---

### GET /api/agents/{agent_id}
Fetch single agent by ID.

**Response (200 OK):**
Returns single agent object (see GET /api/agents/)

---

### PUT /api/agents/{agent_id}
Updates an existing agent.

**Parameters:** Same as POST /api/agents/

**Response (200 OK):**
Returns updated agent object

---

### DELETE /api/agents/{agent_id}
Deletes an agent and all associated data.

**Response (204 No Content)** or **200 OK**

---

### POST /api/agents/{agent_id}/collaborators
Add user as collaborator to agent.

**Parameters:**
```json
{
  "user_id": "string",
  "permission": "view|edit|admin"
}
```

**Response (200 OK):**
```json
{
  "message": "Collaborator added",
  "agent_id": "string",
  "user_id": "string"
}
```

---

### DELETE /api/agents/{agent_id}/collaborators/{user_id}
Removes collaborator from agent.

**Response (204 No Content)**

---

## 3. Access Key Management

Endpoints for generating and managing agent access keys (for chat application authentication).

### POST /api/agents/{agent_id}/access-keys
Generates new access key for agent.

**Parameters:**
```json
{
  "name": "string (e.g., 'Production Key')",
  "expiry_date": "2025-01-01T00:00:00Z (optional)"
}
```

**Response (201 Created):**
```json
{
  "id": "uuid",
  "key": "string (hashed, shown once only)",
  "name": "string",
  "expiry_date": "2025-01-01T00:00:00Z",
  "created": "2024-01-01T00:00:00Z"
}
```

**Note:** Key is only returned once; store securely. Future retrievals show only the ID.

---

### GET /api/agents/{agent_id}/access-keys
Lists all access keys for agent.

**Response (200 OK):**
```json
{
  "access_keys": [
    {
      "id": "uuid",
      "name": "string",
      "expiry_date": "2025-01-01T00:00:00Z",
      "created": "2024-01-01T00:00:00Z",
      "last_use": "2024-01-15T10:30:00Z",
      "status": "active|revoked|expired"
    }
  ]
}
```

---

### DELETE /api/agents/{agent_id}/access-keys/{key_id}
Revokes (deletes) an access key.

**Response (204 No Content)**

---

## 4. Document Management Endpoints

Upload and manage knowledge base documents. Defined in `src/routes/upload.py` and `src/routes/documents.py`.

### POST /api/upload/agent/{agent_id}
Upload a document to agent's knowledge base.

**Parameters (multipart/form-data):**
- `file`: Document file (.pdf, .docx, .xlsx, .pptx, .txt, .md, .html - max 50MB)

**Query Parameters:**
- `agent_id`: Target agent ID

**Response (200 OK):**
```json
{
  "message": "Document uploaded successfully",
  "document_id": "uuid",
  "document_name": "filename.pdf",
  "size_bytes": 1024000,
  "chunks_created": 15,
  "estimated_tokens": 4500
}
```

**Errors:**
- 400: Unsupported file format
- 413: File exceeds size limit
- 500: Processing error

---

### GET /api/documents?agent_id={agent_id}
Lists all documents for an agent.

**Response (200 OK):**
```json
{
  "documents": [
    {
      "id": "uuid",
      "name": "filename.pdf",
      "agent_id": "uuid",
      "size_bytes": 1024000,
      "chunk_count": 15,
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

---

### DELETE /api/documents/{document_id}
Deletes a document and all associated vector embeddings.

**Response (204 No Content)**

---

### GET /api/upload-status?task_id={task_id}
Checks status of ongoing document upload.

**Response (200 OK):**
```json
{
  "status": "processing|completed|failed",
  "progress_percent": 75,
  "chunks_processed": 12,
  "total_chunks": 15,
  "error_message": null
}
```

---

## 5. Authentication Endpoints

User login and token management. Defined in `src/routes/auth.py`.

### POST /api/auth/login
Authenticates user and returns JWT token.

**Parameters:**
```json
{
  "token": "idp_token_string",
  "provider": "keycloak|google|demo"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "Bearer",
  "expires_in": 900
}
```

---

### POST /api/auth/refresh
Refreshes expired JWT token using refresh token.

**Parameters:**
```json
{
  "refresh_token": "string"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "Bearer",
  "expires_in": 900
}
```

---

### POST /api/auth/logout
Invalidates current session.

**Authentication:** Bearer token (JWT)

**Response (204 No Content)**

---

## 6. User Management Endpoints

Fetch and manage user profiles.

### GET /api/users/profile
Fetches authenticated user's profile.

**Authentication:** Bearer token (JWT)

**Response (200 OK):**
```json
{
  "id": "uuid",
  "auth_provider": "keycloak|google|demo",
  "provider_user_id": "string",
  "name": "string",
  "email": "string@example.com",
  "picture": "url",
  "owned_agents": ["agent_id_1", "agent_id_2"],
  "collaborating_agents": ["agent_id_3"],
  "api_keys": [
    {
      "provider": "openai|gemini",
      "model": "text-embedding-3-small",
      "key_id": "uuid"
    }
  ]
}
```

---

### GET /api/users/search?query={name_or_email}
Searches for users by name or email (for collaboration invites).

**Response (200 OK):**
```json
{
  "users": [
    {
      "id": "uuid",
      "name": "string",
      "email": "string@example.com",
      "picture": "url"
    }
  ]
}
```

---

## 7. Provider & Model Information Endpoints

Query available LLM providers and models.

### GET /api/providers/llm
Lists supported LLM providers.

**Response (200 OK):**
```json
{
  "providers": [
    {
      "id": "openai",
      "name": "OpenAI",
      "models": ["gpt-4", "gpt-4o-mini"],
      "requires_api_key": true,
      "url": "https://openai.com"
    },
    {
      "id": "gemini",
      "name": "Google Gemini",
      "models": ["gemini-2.0-flash-lite", "gemini-pro"],
      "requires_api_key": true,
      "url": "https://ai.google.dev"
    },
    {
      "id": "idun",
      "name": "Idun (NTNU)",
      "models": ["openai/gpt-oss-120b"],
      "requires_api_key": true,
      "url": "https://idun.hpc.ntnu.no"
    }
  ]
}
```

---

### GET /api/providers/embedding
Lists supported embedding providers.

**Response (200 OK):**
```json
{
  "providers": [
    {
      "id": "openai",
      "name": "OpenAI",
      "models": ["text-embedding-3-small", "text-embedding-3-large"],
      "dimensions": {"text-embedding-3-small": 384},
      "requires_api_key": true
    },
    {
      "id": "gemini",
      "name": "Google Gemini",
      "models": ["text-embedding-004"],
      "dimensions": {"text-embedding-004": 768},
      "requires_api_key": true
    }
  ]
}
```

---

### GET /api/models?provider={provider}&api_key={api_key}
Fetches available models for given provider (requires valid API key).

**Response (200 OK):**
```json
{
  "models": [
    {
      "id": "gpt-4o-mini",
      "name": "GPT-4 Mini",
      "type": "chat",
      "context_window": 128000,
      "cost_per_1k_input": 0.00015,
      "cost_per_1k_output": 0.0006
    }
  ]
}
```

---

## 8. Health & Debug Endpoints

### GET /ping
Health check endpoint.

**Response (200 OK):**
```json
{
  "status": "ok"
}
```

---

### GET /api/debug/logs
Returns in-memory progress and error logs (dev mode only).

**Response (200 OK):**
```json
{
  "progressLog": [...],
  "failureLog": [...]
}
```

---

## Authentication Methods

### JWT Bearer Token (RAGdollConfig)
Include in all admin endpoints:
```
Authorization: Bearer <access_token>
```

### Access Key (RAGdollChat)
Include in chat endpoints:
```json
{
  "agent_id": "...",
  "access_key": "<key_hash>",
  "chat_log": [...]
}
```

### Demo Mode
Set `DISABLE_AUTH=true` for development. All endpoints accept requests without authentication.

---

## Error Response Format

All errors return JSON with status code and detail:

```json
{
  "detail": "Error message explaining what went wrong"
}
```

**Common HTTP Status Codes:**
- 200 OK - Successful request
- 201 Created - Resource created
- 204 No Content - Successful deletion
- 400 Bad Request - Invalid parameters
- 401 Unauthorized - Invalid/missing token or access key
- 402 Payment Required - Insufficient quota/tokens
- 403 Forbidden - Insufficient permissions
- 404 Not Found - Resource not found
- 429 Too Many Requests - Rate limit exceeded
- 500 Internal Server Error - Server error
- 503 Service Unavailable - Dependency offline
