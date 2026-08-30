# Application Entry Point (main.py)

`src/main.py` initializes and configures the FastAPI application. This is the root of the RAGdoll service.

---

## Startup Sequence

```
1. Import dependencies
   ├─ FastAPI framework
   ├─ route modules (chat, agents, upload, ...)
   ├─ middleware (auth, error handling, CORS)
   └─ global singletons (Whisper, FAISS manager, DAO factory)

2. Create FastAPI app
   └─ app = FastAPI(
        title="RAGdoll",
        description="RAG chatbot with configurable agents",
        version="1.0.0"
      )

3. Load configuration
   └─ settings = Settings()  # From .env file

4. Configure middleware
   ├─ CORSMiddleware (frontend access)
   ├─ AuthMiddleware (JWT validation)
   ├─ ErrorHandler (exception formatting)
   └─ RequestLogger (debug logging)

5. Register route modules
   ├─ app.include_router(chat.router, prefix="/api/chat", tags=["chat"])
   ├─ app.include_router(agents.router, prefix="/api/agents", tags=["agents"])
   ├─ app.include_router(upload.router, prefix="/api/upload", tags=["upload"])
   ├─ app.include_router(auth.router, prefix="/api", tags=["auth"])
   ├─ app.include_router(api_keys.router, prefix="/api-keys", tags=["api_keys"])
   ├─ app.include_router(providers.router, prefix="/api/providers", tags=["providers"])
   ├─ app.include_router(debug.router, prefix="/debug", tags=["debug"])
   └─ app.include_router(progress.router, prefix="/api/progress", tags=["progress"])

6. Register event handlers
   ├─ @app.on_event("startup") → Initialize singletons
   └─ @app.on_event("shutdown") → Cleanup connections

7. Start server
   └─ uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## FastAPI Application Object

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from src.config import settings

# Create app with metadata
app = FastAPI(
    title="RAGdoll",
    description="Retrieval-Augmented Generation chatbot with configurable AI agents",
    version="1.0.0",
    docs_url="/docs",              # Swagger UI
    openapi_url="/openapi.json",   # OpenAPI spec
    redoc_url="/redoc"             # ReDoc UI
)
```

**Exposed URLs:**
- `/docs` - Swagger UI (interactive API explorer)
- `/openapi.json` - OpenAPI specification (for SDK generation)
- `/redoc` - ReDoc documentation

---

## Route Registration

### Pattern

```python
from fastapi import APIRouter
from src.routes import chat, agents, upload, auth, api_keys, providers, debug, progress

# Each router module defines its own router
# Example from src/routes/chat.py:
# router = APIRouter()
# @router.post("/ask")
# async def chat_ask(command: Command): ...

app.include_router(
    chat.router,
    prefix="/api/chat",
    tags=["chat"],
    responses={
        200: {"description": "Success"},
        401: {"description": "Unauthorized"}
    }
)
```

### All Registered Routers

| Module | Prefix | Purpose | Endpoints |
|--------|--------|---------|-----------|
| `chat.py` | `/api/chat` | Chat interaction | ask, transcribe, askTranscribe |
| `agents.py` | `/api/agents` | Agent CRUD | list, create, update, delete, copy, collaborators |
| `upload.py` | `/api/upload` | Document ingestion | upload, list, delete |
| `auth.py` | `/api` | Authentication | login, refresh, logout |
| `api_keys.py` | `/api-keys` | Key management | list, create, delete |
| `providers.py` | `/api/providers` | Provider config | llm, embedding |
| `debug.py` | `/debug` | Debugging | logs |
| `progress.py` | `/api/progress` | Upload tracking | status |

### Endpoint Path Resolution

```
Registered: router.post("/ask") with prefix="/api/chat"
→ Final path: POST /api/chat/ask

Registered: router.get("/{agent_id}") with prefix="/api/agents"
→ Final path: GET /api/agents/{agent_id}
```

---

## Middleware Configuration

### CORS (Cross-Origin Resource Sharing)

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",      # RAGdollConfig (admin UI)
        "http://localhost:3001",      # RAGdollChat (user UI)
        os.getenv("FRONTEND_URL")     # Production frontend
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Purpose:** Allow frontend (different origin) to call backend API

**Alternative (Development Only):**
```python
allow_origins=["*"]  # Allow all origins (insecure!)
```

### Authentication Middleware

```python
from fastapi.security import HTTPBearer, HTTPAuthCredentials

async def verify_token(credentials: HTTPAuthCredentials) -> dict:
    """Verify JWT token in Authorization header."""
    token = credentials.credentials
    payload = jwt.decode(token, settings.JWT_TOKEN_SECRET)
    return payload

# Applied to protected routes via Depends()
@router.get("/protected")
async def protected_endpoint(user = Depends(verify_token)):
    return {"user_id": user["sub"]}
```

### Error Handling Middleware

```python
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    return JSONResponse(
        status_code=500,
        content={
            "detail": "Internal server error",
            "error_code": "INTERNAL_ERROR",
            "timestamp": datetime.utcnow().isoformat()
        }
    )

@app.exception_handler(HTTPException)
async def http_exception_handler(request: Request, exc: HTTPException):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "detail": exc.detail,
            "error_code": "HTTP_ERROR",
            "timestamp": datetime.utcnow().isoformat()
        }
    )
```

---

## Startup & Shutdown Events

### Startup Hook

```python
from src.rag_service.vector_store import FAISSVectorStoreManager
from src.whisper_model import get_whisper_model

@app.on_event("startup")
async def startup_event():
    """Initialize singletons and validate configuration."""
    
    logger.info("RAGdoll startup sequence starting...")
    
    # 1. Validate configuration
    if not settings.JWT_TOKEN_SECRET:
        raise RuntimeError("JWT_TOKEN_SECRET not configured!")
    if not settings.MONGODB_URI:
        raise RuntimeError("MONGODB_URI not configured!")
    if not settings.FAISS_INDEX_PATH:
        raise RuntimeError("FAISS_INDEX_PATH not configured!")
    
    # 2. Initialize FAISS manager
    faiss_mgr = FAISSVectorStoreManager.instance()
    logger.info("FAISS manager initialized")
    
    # 3. Load Whisper model (takes ~30 seconds)
    whisper = get_whisper_model()
    logger.info(f"Whisper model loaded: {settings.WHISPER_MODEL}")
    
    # 4. Test MongoDB connection
    try:
        db_client = MongoClient(settings.MONGODB_URI)
        db_client.admin.command('ping')
        logger.info("MongoDB connection successful")
    except Exception as e:
        logger.error(f"MongoDB connection failed: {e}")
        raise
    
    logger.info("RAGdoll startup complete!")
```

**Startup Order:**
1. Config validation (fail fast if misconfigured)
2. FAISS manager init (requires FAISS_INDEX_PATH)
3. Whisper model load (slow - background ideal)
4. Database connection validation

### Shutdown Hook

```python
@app.on_event("shutdown")
async def shutdown_event():
    """Cleanup resources on shutdown."""
    
    logger.info("RAGdoll shutdown sequence starting...")
    
    # Close FAISS manager
    FAISSVectorStoreManager.cleanup()
    
    # Close database connections
    # (Usually handled by connection pooling)
    
    logger.info("RAGdoll shutdown complete!")
```

---

## Health Check Endpoint

```python
@app.get("/health")
async def health_check():
    """
    Health check endpoint for load balancers/orchestrators.
    
    Returns: 200 OK if service is healthy
    """
    return {
        "status": "ok",
        "service": "RAGdoll",
        "version": "1.0.0",
        "timestamp": datetime.utcnow().isoformat()
    }
```

**Usage (Docker/Kubernetes):**
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 30
  periodSeconds: 10
```

---

## OpenAPI Documentation

### Auto-generated Swagger UI

```
GET /docs
```

**Includes:**
- All registered endpoints with methods
- Request/response schemas
- "Try it out" interactive testing
- Authorization header support

### OpenAPI Specification

```
GET /openapi.json
```

**Use For:**
- SDK generation (OpenAPI generators)
- API documentation (external tools)
- CI/CD automation

---

## Configuration Access

### From main.py

```python
from src.config import settings

# Access any env variable
db_url = settings.MONGODB_URI
llm_model = settings.GPT_MODEL
max_upload_size = settings.MAX_UPLOAD_SIZE_MB
faiss_path = settings.FAISS_INDEX_PATH
```

### From route handlers

```python
from fastapi import Depends
from src.config import settings

@router.get("/config")
async def get_config():
    return {
        "llm_model": settings.GPT_MODEL,
        "embedding_model": settings.EMBEDDING_MODEL,
        "faiss_path": settings.FAISS_INDEX_PATH
    }
```

---

## Logging Configuration

### Initialize Logger

```python
import logging

logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

# Console handler
handler = logging.StreamHandler()
formatter = logging.Formatter(
    '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
handler.setFormatter(formatter)
logger.addHandler(handler)
```

### Logging in Events

```python
@app.on_event("startup")
async def startup():
    logger.info("RAGdoll starting up...")
    # ...
    logger.info("RAGdoll ready!")

@app.middleware("http")
async def log_requests(request: Request, call_next):
    logger.info(f"Request: {request.method} {request.url.path}")
    response = await call_next(request)
    logger.info(f"Response: {response.status_code}")
    return response
```

---

## Running the Application

### Development

```bash
cd RAGdoll/
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

Options:
- `--reload` - Hot reload on file changes
- `--host 0.0.0.0` - Listen on all interfaces
- `--port 8000` - Server port

### Production

```bash
gunicorn src.main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

Or via Docker:
```bash
docker-compose up -d  # Starts FastAPI + MongoDB + Keycloak
```

---

## Environment Variables Required

**Minimal Set to Start:**
```
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=ragdoll
JWT_TOKEN_SECRET=your-secret-key-here
FAISS_INDEX_PATH=/data/faiss_indices
OPENAI_API_KEY=sk-...
EMBEDDING_MODEL=gemini:text-embedding-004
GEMINI_API_KEY=...
```

**Full Configuration:** See [Config-py.md](Config-py)

---

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| "JWT_TOKEN_SECRET not configured" | Env var missing | Set JWT_TOKEN_SECRET in .env |
| "FAISS_INDEX_PATH not found" | Directory missing | Create /data/faiss_indices |
| "MongoDB connection failed" | DB not running | Start MongoDB (docker-compose up mongodb) |
| "CORS error in browser" | Frontend not in allow_origins | Add frontend URL to CORS config |
| "Whisper model download timeout" | Slow internet | Pre-download model or increase timeout |

---

See [Config-py.md](Config-py) for all configuration variables. See [Routes.md](Routes) for endpoint documentation. See [Codebase-Architecture.md](Codebase-Architecture) for module structure.