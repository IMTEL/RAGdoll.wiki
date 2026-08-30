# Design Patterns in RAGdoll

Design patterns used throughout the RAGdoll codebase to ensure maintainability, extensibility, and clean code organization.

---

## 1. Factory Pattern

**Purpose:** Create objects without specifying exact classes.

### LLM Provider Factory

```python
# src/llm.py

def create_llm(provider: str, model: str, api_key: str) -> LLM:
    """Factory function to instantiate LLM by provider."""
    
    if provider == "openai":
        return OpenAILLM(model, api_key)
    elif provider == "gemini":
        return GeminiLLM(model, api_key)
    elif provider == "idun":
        return IdunLLM(model, api_key, os.getenv("IDUN_BASE_URL"))
    elif provider == "mock":
        return MockLLM(model, api_key)
    else:
        raise ValueError(f"Unknown provider: {provider}")
```

**Usage:**
```python
# Caller doesn't need to know about specific LLM classes
llm = create_llm(agent.llm_provider, agent.llm_model, agent.llm_api_key)
response = llm.generate(prompt)
```

**Benefits:**
- Swap LLM providers without changing caller code
- Agent config fully determines provider selection
- Easy to add new providers (OpenAI → Gemini → Custom)

---

## 2. Strategy Pattern

**Purpose:** Define interchangeable behaviors at runtime.

### LLM Provider Strategy

```python
# src/llm.py - Protocol (Interface)

class LLM(Protocol):
    """Interface for LLM providers."""
    
    def generate(
        self,
        prompt: str,
        max_tokens: int = 2000,
        temperature: float = 0.7
    ) -> str:
        """Generate text completion."""
        ...

# Four implementations
class OpenAILLM(LLM): ...     # OpenAI strategy
class GeminiLLM(LLM): ...     # Gemini strategy
class IdunLLM(LLM): ...       # Idun strategy
class MockLLM(LLM): ...       # Mock strategy (testing)
```

**Usage:**
```python
# Agent decides strategy at init time
agent = Agent(
    name="Assistant",
    llm_provider="gemini",        # Strategy: use Gemini
    llm_model="gemini-2.0-flash"
)

# Pipeline uses strategy transparently
llm = create_llm(agent.llm_provider, agent.llm_model, agent.llm_api_key)
response = llm.generate(prompt)  # Works regardless of strategy
```

**Benefits:**
- Runtime strategy selection
- No coupling to specific provider
- Easy testing (MockLLM strategy)

---

## 3. Singleton Pattern

**Purpose:** Ensure only one instance of a class exists globally.

### FAISS Vector Store Manager

```python
# src/rag_service/vector_store.py

class FAISSVectorStoreManager:
    """Singleton manager for FAISS vector stores."""
    
    _instance = None
    
    @classmethod
    def instance(cls) -> "FAISSVectorStoreManager":
        """Get singleton instance."""
        if cls._instance is None:
            cls._instance = FAISSVectorStoreManager()
        return cls._instance
    
    def __init__(self):
        self.stores: Dict[str, FAISSVectorStore] = {}
    
    def get_or_create(self, agent_id: str) -> FAISSVectorStore:
        """Get existing or create new vector store."""
        if agent_id not in self.stores:
            self.stores[agent_id] = FAISSVectorStore(agent_id)
        return self.stores[agent_id]
```

**Usage:**
```python
# Everywhere in code
mgr = FAISSVectorStoreManager.instance()
store = mgr.get_or_create(agent_id)
store.add_vector(embedding)  # Same instance everywhere
```

### Whisper Model Singleton

```python
# src/whisper_model.py

_whisper_model = None

def get_whisper_model() -> whisper.Whisper:
    """Get Whisper model singleton (lazy load)."""
    global _whisper_model
    
    if _whisper_model is None:
        logger.info("Loading Whisper model (first time)...")
        _whisper_model = whisper.load_model(settings.WHISPER_MODEL)
        logger.info("Whisper model ready")
    
    return _whisper_model  # Reuse same instance
```

**Usage:**
```python
# First call: downloads model (~30s)
model = get_whisper_model()

# Subsequent calls: instant (cached)
model = get_whisper_model()
```

**Benefits:**
- Expensive initialization happens once
- Shared across entire application
- Memory efficient

---

## 4. DAO (Data Access Object) Pattern

**Purpose:** Separate persistence logic from business logic.

### Agent DAO

```python
# src/rag_service/dao/agent_dao.py

class AgentDAO:
    """Data access object for Agent persistence."""
    
    def __init__(self, db: MongoClient):
        self.collection = db["ragdoll"]["agents"]
    
    async def create(self, agent: Agent) -> str:
        """Insert agent into database."""
        result = await self.collection.insert_one(agent.dict())
        return str(result.inserted_id)
    
    async def get_by_id(self, agent_id: str) -> Agent:
        """Retrieve agent by ID."""
        doc = await self.collection.find_one({"_id": ObjectId(agent_id)})
        if doc:
            return Agent(**doc)
        raise AgentNotFoundError(agent_id)
    
    async def update(self, agent_id: str, updates: dict) -> bool:
        """Update agent fields."""
        result = await self.collection.update_one(
            {"_id": ObjectId(agent_id)},
            {"$set": updates}
        )
        return result.modified_count > 0
    
    async def delete(self, agent_id: str) -> bool:
        """Delete agent by ID."""
        result = await self.collection.delete_one(
            {"_id": ObjectId(agent_id)}
        )
        return result.deleted_count > 0
```

**Usage in Routes:**
```python
# Route doesn't know about MongoDB details
@router.post("/agents")
async def create_agent(agent: Agent, agent_dao: AgentDAO = Depends()):
    agent_id = await agent_dao.create(agent)
    return {"agent_id": agent_id}
```

**Benefits:**
- Database details hidden from business logic
- Easy to swap MongoDB for PostgreSQL
- Testable (mock DAO)

---

## 5. DTO (Data Transfer Object) Pattern

**Purpose:** Transfer data between layers with clear contracts.

### Command DTO

```python
# src/models/command.py

class Message(BaseModel):
    role: str  # "user" | "assistant" | "system"
    content: str

class Command(BaseModel):
    """Request DTO for chat requests."""
    
    agent_id: str
    active_role_id: str
    user_query: str
    chat_log: List[Message] = []
    access_key: str
```

**Usage:**
```python
# FastAPI validates & converts incoming JSON to Command
@router.post("/api/chat/ask")
async def chat_ask(command: Command) -> dict:
    # command is fully validated
    assert isinstance(command, Command)
    response = await pipeline.run(command)
    return response  # Response also serializes to JSON
```

**Benefits:**
- Clear data contracts
- Automatic validation (Pydantic)
- Type safety

---

## 6. Observer Pattern

**Purpose:** Notify multiple listeners when state changes.

### Upload Progress Tracking

```python
# src/routes/progress.py

class ProgressTracker:
    """Observer-based progress tracking."""
    
    def __init__(self):
        self.observers: Dict[str, List[Callable]] = {}
    
    def subscribe(self, document_id: str, callback: Callable):
        """Subscribe to progress updates."""
        if document_id not in self.observers:
            self.observers[document_id] = []
        self.observers[document_id].append(callback)
    
    async def notify_progress(self, document_id: str, progress: dict):
        """Notify all observers of progress update."""
        if document_id in self.observers:
            for callback in self.observers[document_id]:
                await callback(progress)
```

**Usage:**
```python
# Subscribe to progress
tracker.subscribe("doc-123", lambda p: print(f"Progress: {p}%"))

# Notify subscribers
await tracker.notify_progress("doc-123", {"percentage": 50})
```

---

## 7. Chain of Responsibility Pattern

**Purpose:** Pass request through chain of handlers.

### Authentication Chain

```python
# Middleware chain in main.py

app.add_middleware(CORSMiddleware, ...)      # 1st: CORS
app.add_middleware(AuthMiddleware, ...)      # 2nd: Auth
app.add_middleware(ErrorHandler, ...)        # 3rd: Error handling
app.add_middleware(RequestLogger, ...)       # 4th: Logging

# Each middleware either:
# - Processes and returns (error case)
# - Calls next() to pass to next middleware
```

---

## 8. Repository Pattern

**Purpose:** Abstract data source access with query methods.

### Hybrid Search Repository

```python
# src/rag_service/hybrid_search.py

class HybridSearchRepository:
    """Repository combining vector + keyword search."""
    
    def __init__(
        self,
        faiss_store: FAISSVectorStore,
        mongo_db: MongoClient,
        alpha: float = 0.75
    ):
        self.faiss = faiss_store        # Vector search
        self.mongo = mongo_db           # Keyword search
        self.alpha = alpha              # Blend factor
    
    async def search(
        self,
        agent_id: str,
        query_embedding: List[float],
        query_text: str,
        top_k: int = 5
    ) -> List[Context]:
        """Search using both vector and keyword."""
        
        # Vector search
        semantic_results = self.faiss.search(query_embedding, top_k=10)
        
        # Keyword search
        keyword_results = self.mongo.search(query_text, top_k=10)
        
        # Blend & rank
        blended = self._blend_results(
            semantic_results,
            keyword_results,
            alpha=self.alpha
        )
        
        return blended[:top_k]
```

---

## 9. Template Method Pattern

**Purpose:** Define algorithm skeleton, let subclasses fill details.

### Document Processing Pipeline

```python
# src/context_upload.py

class DocumentProcessor:
    """Template for document processing."""
    
    async def process_document(self, file_path: str):
        """Template method defining processing steps."""
        
        document = await self.load_file(file_path)      # Step 1
        text = await self.extract_text(document)        # Step 2
        chunks = await self.chunk_text(text)            # Step 3
        embeddings = await self.embed_chunks(chunks)    # Step 4
        await self.store_in_faiss(embeddings)           # Step 5
        await self.store_metadata_in_db(document)       # Step 6
    
    # Subclasses override specific steps
    async def extract_text(self, document): ...  # PDF → text
    async def chunk_text(self, text): ...         # All formats → chunks
```

---

## 10. Dependency Injection Pattern

**Purpose:** Decouple components by injecting dependencies.

### FastAPI Dependency Injection

```python
# src/routes/agents.py

from fastapi import Depends, HTTPException

async def get_current_user(
    request: Request,
    agent_dao: AgentDAO = Depends()
) -> User:
    """Resolve current user from JWT token."""
    token = request.headers.get("Authorization")
    if not token:
        raise HTTPException(status_code=401)
    
    payload = jwt.decode(token, settings.JWT_TOKEN_SECRET)
    user_id = payload["sub"]
    
    user = await agent_dao.get_user(user_id)
    return user

@router.get("/api/agents")
async def list_agents(
    current_user: User = Depends(get_current_user),
    agent_dao: AgentDAO = Depends()
) -> List[Agent]:
    """Get agents owned by current user."""
    return await agent_dao.get_user_agents(current_user.id)
```

**Benefits:**
- Testable (inject mock DAO)
- Decoupled
- FastAPI handles injection automatically

---

## 11. Adapter Pattern

**Purpose:** Convert interface to expected form.

### Embedding Model Adapter

```python
# src/rag_service/embedding.py

class EmbeddingAdapter:
    """Adapt different embedding APIs to common interface."""
    
    async def embed(self, text: str) -> List[float]:
        """Returns consistent [float, float, ...] vector."""
        
        if self.provider == "openai":
            response = await self.openai_client.embeddings.create(
                model="text-embedding-3-small",
                input=text
            )
            return response.data[0].embedding  # [0.1, 0.2, ...]
        
        elif self.provider == "gemini":
            response = await self.gemini_client.embed_content(
                model="models/embedding-001",
                content=text
            )
            return response.embedding  # [0.1, 0.2, ...]
```

---

## 12. Decorator Pattern

**Purpose:** Add behavior to objects dynamically.

### Async Retry Decorator

```python
# src/utils/decorators.py

def retry_on_failure(max_attempts: int = 3, backoff: float = 2.0):
    """Retry decorator for async functions."""
    
    def decorator(func):
        async def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    wait = backoff ** (attempt - 1)
                    await asyncio.sleep(wait)
        return wrapper
    return decorator

@retry_on_failure(max_attempts=3, backoff=2.0)
async def call_llm_with_retry(prompt: str):
    return await llm.generate(prompt)
```

---

## Pattern Summary Table

| Pattern | Purpose | Example in RAGdoll |
|---------|---------|-------------------|
| **Factory** | Create objects by config | `create_llm()` |
| **Strategy** | Swap behaviors | LLM providers (OpenAI vs Gemini) |
| **Singleton** | Single global instance | `FAISSVectorStoreManager`, `get_whisper_model()` |
| **DAO** | Persist data abstraction | `AgentDAO`, `DocumentDAO` |
| **DTO** | Transfer data contracts | `Command`, `Message`, `Agent` |
| **Observer** | Notify on state change | Progress tracking |
| **Chain of Responsibility** | Pass through handlers | Middleware stack |
| **Repository** | Query data source | `HybridSearchRepository` |
| **Template Method** | Algorithm skeleton | Document processing pipeline |
| **Dependency Injection** | Decouple components | FastAPI `Depends()` |
| **Adapter** | Convert interfaces | Embedding model wrappers |
| **Decorator** | Add behavior dynamically | `@retry_on_failure` |

---

See [Codebase-Architecture.md](Codebase-Architecture) for module structure. See [LLM-Integration.md](LLM-Integration) for LLM strategy pattern details.
