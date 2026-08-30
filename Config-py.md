# Configuration (config.py)

The `src/config.py` file manages settings read at process startup and exposes them through a Singleton `Config` class. Agent-specific LLM, embedding, and retrieval settings are stored on the `Agent` model, rather than in environment variables. The source code is authoritative: do not add variables to deployment manifests unless `Config` or the consuming component reads them.

## Environment Setup

### Development Mode

For local development, create a `.env` file in the `RAGdoll/` directory:

```bash
# Copy template
cp .env.example .env

# Edit with your settings
nano .env
```

In development mode (`ENV=dev`), `RAG_DATABASE_SYSTEM` and `MONGODB_URI` are read from `MOCK_RAG_DATABASE_SYSTEM` and `MOCK_MONGODB_URI`, respectively. Other settings retain their normal names:

```bash
ENV=dev
MOCK_MONGODB_URI=mongodb://localhost:27017
```

### Production Mode

For production, set environment variables directly:

```bash
export ENV=prod
export MONGODB_URI=mongodb://prod-server:27017
export OPENAI_API_KEY=sk-...
```

---

## Configuration Parameters

### General Settings

| Variable | Default | Type | Description |
|----------|---------|------|-------------|
| `ENV` | "dev" | string | Environment mode: "dev" or "prod" |
| `RUNNING_TESTS` | "false" | bool | Set by pytest; forces `ENV` to `dev` |
| `RAGDOLL_CONFIG_API_URL` | `http://localhost:3000` | URL | Allowed RAGdollConfig origin |
| `RAGDOLL_CHAT_API_URL` | `http://localhost:3001` | URL | Allowed RAGdollChat origin |
| `CORS_ALLOWED_ORIGINS` | empty | comma-separated URLs | Additional allowed CORS origins |

---

### LLM Provider Configuration

#### Default Model Selection

| Variable | Default | Options | Description |
|----------|---------|---------|-------------|
| `MODEL` | "idun" | "openai", "gemini", "idun", "mock" | Default LLM provider |
| `GPT_MODEL` | "gpt-4o-mini" | "gpt-4", "gpt-4o", "gpt-4o-mini", etc. | OpenAI model name |
| `GEMINI_MODEL` | "gemini-2.0-flash-lite" | "gemini-pro", "gemini-pro-vision", etc. | Google model name |
| `IDUN_MODEL` | "openai/gpt-oss-120b" | See NTNU Idun docs | Idun model identifier |

#### API Keys & Endpoints

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `OPENAI_API_KEY` | - | For OpenAI models | OpenAI API authentication key |
| `GEMINI_API_KEY` | - | For Google models | Google AI API key |
| `IDUN_API_KEY` | "secret_secret" | For Idun models | Idun cluster authentication |
| `IDUN_API_BASE_URL` | `https://llm.hpc.ntnu.no/v1` | For Idun models | Base URL for the Idun API |
| `IDUN_API_URL` | `<IDUN_API_BASE_URL>/chat/completions` | For Idun models | Idun chat-completions endpoint |

#### Agent-Level Model Parameters

`llm_temperature` (default `0.7`) and `llm_max_tokens` (default `1000`) belong to each `Agent`. They are not environment variables.

---

### Embedding Model Configuration

`embedding_model` and `embedding_api_key` are required agent fields, not `Config` environment variables. The current factory supports provider-qualified model names such as `openai:text-embedding-3-small` and `gemini:text-embedding-004`.

**Model Details:**

| Model | Dimensions | Default | Provider |
|-------|-----------|---------|----------|
| text-embedding-3-small | 384 | ✓ | OpenAI |
| text-embedding-3-large | 3072 | | OpenAI |
| text-embedding-004 | 768 | | Google |

---

### Database Configuration

#### MongoDB Connection

| Variable | Default | Example | Description |
|----------|---------|---------|-------------|
| `MONGODB_URI` | "mongodb://localhost:27017" | "mongodb+srv://user:pass@cluster.mongodb.net" | MongoDB connection string |
| `MONGODB_DATABASE` | "test_database" | "ragdoll_prod" | Database name |

#### Collection Names

| Variable | Default | Description |
|----------|---------|-------------|
| `MONGODB_DOCUMENTS_COLLECTION` | "documents" | Document metadata collection |
| `MONGODB_CONTEXT_COLLECTION` | "contexts" | Document chunks collection |
| `MONGODB_AGENT_COLLECTION` | "agents" | Agent configuration collection |
| `MONGODB_USER_COLLECTION` | "users" | User profile collection |

---

### FAISS Vector Store Configuration

There is no `FAISS_INDEX_PATH` or `FAISS_DIMENSION` environment variable. `src/rag_service/dao/context/faiss_vector_store.py` uses the fixed local path `/data/faiss_indices`. The embedding dimension is selected when the per-agent store is created (default `384`) and must match the selected embedding output.

**File Structure:**

```
/data/faiss_indices/
├── agent_<uuid>.index          # FAISS IndexFlatL2
└── agent_<uuid>_metadata.npy   # Chunk metadata
```

---

### RAG Pipeline Configuration

`RAG_DATABASE_SYSTEM` is read by `Config` (default `mongodb`; `MOCK_RAG_DATABASE_SYSTEM` in development). Retrieval settings are agent fields: `top_k` defaults to `5`, `similarity_threshold` to `0.5`, `hybrid_search_alpha` to `0.75`, and `context_aware_retrieval` to `true`.

---

### Authentication & Security

#### JWT Configuration

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `JWT_TOKEN_SECRET` | - | ✓ | Secret key for signing JWT tokens |
| `JWT_SECRET` | - | ✓ | Secret key for verifying JWT tokens |
| `SESSION_TOKEN_TTL` | "15" | int (minutes) | Access token lifetime |
| `REFRESH_TOKEN_TTL` | "14" | int (days) | Refresh token lifetime |

**JWT Example:**

```bash
export JWT_TOKEN_SECRET=$(python -c "import secrets; print(secrets.token_urlsafe(32))")
export JWT_SECRET=$JWT_TOKEN_SECRET
export SESSION_TOKEN_TTL=15
export REFRESH_TOKEN_TTL=14
```

#### Encryption

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `FERNET_KEY` | - | ✓ | Encryption key for storing API keys (base64-encoded) |

**Generate Fernet Key:**

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Store output in `FERNET_KEY` environment variable.

---

### Keycloak Configuration (SSO for RAGdollConfig)

| Variable | Default | Description |
|----------|---------|-------------|
| `KEYCLOAK_BASE_URL` | "http://localhost:8080" | Keycloak server URL |
| `KEYCLOAK_REALM` | "ragdoll" | Keycloak realm name |
| `KEYCLOAK_CLIENT_ID` | "ragdoll-config" | OAuth2 client ID |
| `KEYCLOAK_CLIENT_SECRET` | - | OAuth2 client secret (if needed) |
| `KEYCLOAK_ADMIN_USER` | - | Keycloak admin username (for user management) |
| `KEYCLOAK_ADMIN_PASSWORD` | - | Keycloak admin password (for user management) |

**Keycloak Setup:**

1. Create realm: "ragdoll"
2. Create client: "ragdoll-config"
3. Set client authentication to "Confidential"
4. Set redirect URIs: `http://localhost:3000/api/auth/callback`, `http://prod:3000/api/auth/callback`
5. Copy client secret to `KEYCLOAK_CLIENT_SECRET`

---

### File Upload Configuration

| Variable | Default | Type | Description |
|----------|---------|------|-------------|
| `MAX_UPLOAD_SIZE_MB` | 50 | int | Maximum file upload size in MB |
| `UPLOAD_TEMP_DIR` | "/tmp/ragdoll" | string | Temporary directory for processing |
| `CHUNK_SIZE_CHARS` | 4000 | int | Document chunk size in characters |
| `CHUNK_OVERLAP_CHARS` | 200 | int | Chunk overlap for context continuity |

**Supported Formats:**

PDF, DOCX, XLSX, PPTX, TXT, MD, HTML (via `unstructured[all-docs]`)

---

### Transcription Configuration

| Variable | Default | Type | Description |
|----------|---------|------|-------------|
| `WHISPER_MODEL` | "base" | "tiny", "base", "small", "medium", "large" | Whisper model size |
| `WHISPER_LANGUAGE` | "en" | ISO 639-1 code | Default transcription language |
| `WHISPER_MAX_FILE_SIZE_MB` | 25 | int | Maximum audio file size |

**Supported Formats:**

MP3, WAV, M4A, OGG, FLAC (via OpenAI Whisper)

---

### Service Ports & CORS

| Variable | Default | Description |
|----------|---------|-------------|
| `BACKEND_PORT` | 8000 | RAGdoll backend service port |
| `RAGDOLL_CONFIG_UI` | "http://localhost:3000" | RAGdollConfig UI URL (for CORS) |
| `RAGDOLL_CHAT_UI` | "http://localhost:3001" | RAGdollChat UI URL (for CORS) |

**CORS Configuration:**

Backend automatically adds CORS headers for above UI URLs. For production, set environment variables:

```bash
export RAGDOLL_CONFIG_UI=https://config.example.com
export RAGDOLL_CHAT_UI=https://chat.example.com
```

---

### Access Control Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `ACCESS_SERVICE` | "service" | Access control provider: "service" for production, "mock" for testing |
| `AUTH_SERVICE` | "service" | Authentication provider: "service" for production, "demo" for development |

---

### Logging Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | "INFO" | Logging level: DEBUG, INFO, WARNING, ERROR, CRITICAL |
| `LOG_FORMAT` | "%(asctime)s - %(name)s - %(levelname)s - %(message)s" | Log message format |

---

## Complete .env Template

```bash
ENV=dev

# Development data source names are prefixed with MOCK_
MOCK_RAG_DATABASE_SYSTEM=mongodb
MOCK_MONGODB_URI=mongodb://localhost:27017

# LLM Providers
MODEL=idun
GPT_MODEL=gpt-4o-mini
GEMINI_MODEL=gemini-2.0-flash-lite
IDUN_MODEL=openai/gpt-oss-120b
IDUN_API_BASE_URL=https://llm.hpc.ntnu.no/v1

# API Keys
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=...
IDUN_API_KEY=...

# MongoDB
MONGODB_DATABASE=ragdoll_dev
MONGODB_DOCUMENTS_COLLECTION=documents
MONGODB_CONTEXT_COLLECTION=contexts
MONGODB_AGENT_COLLECTION=agents
MONGODB_USER_COLLECTION=users

# Security
JWT_SECRET=your_secret_key_here
SESSION_TOKEN_TTL=15
REFRESH_TOKEN_TTL=14
FERNET_KEY=base64_encoded_fernet_key_here

# Keycloak
KEYCLOAK_BASE_URL=http://localhost:8080
KEYCLOAK_REALM=ragdoll
KEYCLOAK_CLIENT_ID=ragdoll-config
ACCESS_SERVICE=service
AUTH_SERVICE=service
```

---

## Development vs. Production

### Development (`ENV=dev`)

- `MOCK_RAG_DATABASE_SYSTEM` and `MOCK_MONGODB_URI` override their production equivalents.
- The remaining settings retain their normal names.
- `DISABLE_AUTH=true` is recognized by selected router/access-service code, not `Config` itself.

**Example:**

```bash
ENV=dev
DISABLE_AUTH=true
MOCK_MONGODB_URI=mongodb://localhost:27017
```

### Production (`ENV=prod`)

- `RAG_DATABASE_SYSTEM` and `MONGODB_URI` are used without the `MOCK_` prefix.
- Set `CORS_ALLOWED_ORIGINS` to additional trusted origins when needed.
- Provide non-default `FERNET_KEY` and `JWT_SECRET` values.

**Example:**

```bash
ENV=prod
DISABLE_AUTH=false
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net
JWT_TOKEN_SECRET=<secure_random_key>
```

---

## Configuration Access in Code

All configuration is accessed via the `Config` singleton:

```python
from src.config import Config

config = Config()
print(config.MONGODB_URI)
print(config.OPENAI_API_KEY)
print(config.SESSION_TOKEN_TTL)
```

Configuration is loaded once at application startup and cached in memory.

---

## Troubleshooting

**Error: "FERNET_KEY not set"**

Solution: Generate and export encryption key:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
export FERNET_KEY=<output>
```

**Error: "No API key found for provider"**

Solution: Ensure correct variable name is set:
- OpenAI: `OPENAI_API_KEY`
- Google: `GEMINI_API_KEY`
- Idun: `IDUN_API_KEY`

**Error: "MongoDB connection timeout"**

Solution: Verify `MONGODB_URI` is correct and MongoDB is running:

```bash
mongosh "mongodb://localhost:27017"
```

**Error: "Embedding dimension mismatch"**

Solution: Ensure `FAISS_DIMENSION` matches embedding model:
- text-embedding-3-small → 384
- text-embedding-3-large → 3072
- text-embedding-004 → 768

---

For more details, see [Deployment](Deployment) and [Setup-and-Installation](Setup-and-Installation).