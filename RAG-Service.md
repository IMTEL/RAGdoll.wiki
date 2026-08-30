# RAG (Retrieval Augmented Generation) Service

The `rag_service/` directory and its modules implement Retrieval Augmented Generation, which enhances LLM responses by providing relevant information retrieved from a knowledge base. RAG is a core part of the [RAGdoll Architecture](Architecture) and the [Chat Pipeline](Pipeline).

## Overview

**RAG Pipeline Flow:**

```
User Query
    ↓
Generate Retrieval Query (LLM reformulation)
    ↓
Create Embedding (OpenAI / Google Gemini)
    ↓
Hybrid Search (FAISS + MongoDB)
    ├─ FAISS Vector Search (cosine similarity)
    ├─ MongoDB BM25 Keyword Search
    └─ Combine with alpha weighting
    ↓
Retrieve Top-K Contexts
    ├─ Filter by role-based document access
    └─ Apply similarity threshold
    ↓
Assemble Prompt
    ├─ Agent system prompt
    ├─ Role description (if active)
    ├─ Chat history
    └─ Retrieved contexts
    ↓
LLM Generation (OpenAI / Gemini / Idun)
    ↓
Response + Context Attribution
```

## Core Components

### 1. Vector Store: FAISS

**Location:** `src/rag_service/dao/context/faiss_vector_store.py`

**Index Architecture:**

- **Index Type:** IndexFlatL2 (Euclidean distance on normalized vectors)
- **Similarity Metric:** Cosine distance (via L2 normalization)
- **Storage:** Local disk per agent
  - Index file: `/data/faiss_indices/agent_{agent_id}.index`
  - Metadata: `/data/faiss_indices/agent_{agent_id}_metadata.npy`
- **Per-Agent Isolation:** Each agent maintains independent FAISS indices
- **Vector Dimensions:**
  - OpenAI text-embedding-3-small: 384 dimensions
  - Google text-embedding-004: 768 dimensions

**FAISSVectorStore Class:**

```python
class FAISSVectorStore:
    def add_vector(vector, metadata) -> None
        # Adds normalized L2 vector to FAISS index
        # Stores metadata in numpy file
        
    def search(query_vector, k) -> list[Context]
        # Returns top-k most similar contexts
        # Score range: 0.0 (identical) to 2.0 (orthogonal)
        # Normalized to 0-1 range for hybrid scoring
```

**FAISSVectorStoreManager (Singleton):**

```python
class FAISSVectorStoreManager:
    def get_store(agent_id, embedding_dim=384) -> FAISSVectorStore
        # Returns existing index or creates new one
        # Validates dimensions match agent's embedding model
        
    def add_vector_to_agent(agent_id, vector, metadata)
        # Adds vector to agent's FAISS index
```

**Persistence:** FAISS indices are automatically saved to disk and loaded on service restart. Atomic operations ensure no data loss during failures.

---

### 2. Embedding Models

**Location:** `src/rag_service/dao/context/embeddings.py`

**Supported Models:**

| Provider | Model | Dimensions | Default | Cost |
|----------|-------|------------|---------|------|
| **OpenAI** | text-embedding-3-small | 384 | ✓ | $0.02/M tokens |
| **OpenAI** | text-embedding-3-large | 3072 | | $0.13/M tokens |
| **Google** | text-embedding-004 | 768 | | Free tier available |

**Embedding Classes:**

```python
class OpenAIEmbedding:
    def get_embedding(text) -> list[float]
        # Returns 384-dim vector via OpenAI API
        
class GoogleEmbedding:
    def get_embedding(text) -> list[float]
        # Returns 768-dim vector via Google API
```

**Configuration:** Specified in agent settings via `embedding_model` field (format: `provider:model_name`).

---

### 3. Hybrid Search

**Location:** `src/rag_service/dao/context/hybrid_search.py`

Combines semantic (vector) and keyword search with configurable weighting.

**Algorithm:**

```
alpha-weighted hybrid score:

score = alpha * vector_score + (1 - alpha) * keyword_score

Where:
- alpha ∈ [0.0, 1.0]
- alpha=0.0: 100% keyword search (BM25)
- alpha=0.5: 50/50 blend
- alpha=1.0: 100% vector search (FAISS)
- Default: 0.75 (75% semantic, 25% keyword)
```

**Search Parameters:**

- `alpha`: Weighting parameter (configurable per agent)
- `top_k`: Number of contexts to retrieve (default: 5)
- `similarity_threshold`: Minimum similarity score to include (default: 0.5)
- `available_documents`: List of document IDs accessible to user's active role

**Function Signature:**

```python
def hybrid_search(
    alpha: float,
    agent_id: str,
    embedded_query: list[float],
    query_text: str,
    keyword_query_text: str,
    available_documents: list[str],
    top_k: int = 5,
    similarity_threshold: float = 0.5
) -> list[Context]:
    # Returns ranked contexts by combined score
```

**Execution Steps:**

1. Query FAISS index with embedded query vector
2. Query MongoDB with BM25 text search
3. Combine scores using alpha weighting
4. Filter by similarity threshold
5. Filter by document access (role-based)
6. Sort by combined score, return top-k

---

### 4. Context Retrieval

**Location:** `src/rag_service/dao/context/context_dao.py`

**ContextDAO Class:**

```python
class ContextDAO:
    def get_context_for_agent(
        agent_id: str,
        query_embedding: list[float],
        query_text: str,
        documents: list[str],  # accessible documents for role
        top_k: int = 5,
        similarity_threshold: float = 0.5,
        hybrid_search_alpha: float = 0.75
    ) -> list[Context]:
        # Performs hybrid search
        # Returns contexts with metadata
```

**MongoDB Indices:**

- `agent_id` (ascending)
- `document_id` (ascending)
- `(agent_id, document_id)` (compound)

**Context Model:**

```python
class Context(BaseModel):
    text: str                  # Chunk content
    document_name: str         # Source document name
    document_id: str           # Source document UUID
    chunk_id: str              # Unique chunk identifier
    chunk_index: int           # Position in document
    total_chunks: int          # Total chunks in document
```

---

### 5. Document Processing & Chunking

**Location:** `src/context_upload.py`

**Supported Formats:**
- PDF (.pdf)
- Word (.docx)
- Excel (.xlsx)
- PowerPoint (.pptx)
- Text (.txt)
- Markdown (.md)
- HTML (.html)

**Chunking Strategy:**

```python
def process_file_and_store(
    file_bytes: bytes,
    file_name: str,
    agent_id: str,
    embedding_model: EmbeddingModel
) -> dict:
    # 1. Parse file → extract text
    # 2. Clean text (normalize whitespace, remove special chars)
    # 3. Split into chunks:
    #    - Chunk size: 4000 characters (default)
    #    - Overlap: 200 characters
    #    - Preserves sentence boundaries when possible
    # 4. Create embedding for each chunk
    # 5. Store chunk → FAISS index + MongoDB
    # 6. Save document metadata
    
    return {
        "document_id": uuid,
        "document_name": file_name,
        "total_chunks": n,
        "estimated_tokens": m
    }
```

**Chunking Configuration:**

| Parameter | Value | Notes |
|-----------|-------|-------|
| Chunk Size | 4000 chars | ~1000 tokens at typical compression |
| Overlap | 200 chars | 5% overlap for context continuity |
| Strategy | Sentence-aware | Splits on sentence boundaries |

**Processing Pipeline:**

1. File upload validation (format, size ≤ 50MB)
2. Document parsing (format-specific extractors)
3. Text cleaning (normalize whitespace, remove control chars)
4. Chunking (4000 chars + 200 char overlap)
5. Batch embedding creation (100 chunks/batch for efficiency)
6. FAISS index insertion with metadata
7. MongoDB context storage
8. Document metadata saved

---

## Agent RAG Configuration

Each agent has configurable RAG parameters stored in the agent document:

```python
class Agent(BaseModel):
    # Vector Search Configuration
    top_k: int = 5                              # Contexts to retrieve
    similarity_threshold: float = 0.5           # Min similarity score
    hybrid_search_alpha: float = 0.75           # 0=keyword, 1=vector
    
    # Feature Flags
    context_aware_retrieval: bool = True        # Use conversation context in query rewriting
    retrieval_method: str = "semantic"          # Currently always "semantic"
    
    # Response Format
    response_format: str = "text"               # or "json", "markdown"
```

---

## Query Generation

**Location:** `src/pipeline.py`

The LLM rewrites user queries into standalone retrieval queries, improving semantic search effectiveness.

**Function:** `generate_retrieval_query(command: Command, agent: Agent) -> str`

**Example Transformation:**

```
Original:  "Who was he?"
Context:   Previous messages mentioning "Albert Einstein"
Generated: "Albert Einstein"

Original:  "What's the most important aspect?"
Context:   Discussion about climate change
Generated: "Most important aspect of climate change"
```

**Benefits:**
- Converts pronouns to explicit references
- Removes conversational artifacts ("hmm", "I think")
- Creates queries optimized for semantic search
- Maintains context awareness from chat history

---

## Role-Based Document Access

RAG retrieval automatically filters by active user role.

**Access Model:**

```
Agent
  ├─ Role: "Customer Service"
  │   └─ document_access: [doc_1, doc_2]
  ├─ Role: "Technical Support"
  │   └─ document_access: [doc_2, doc_3, doc_4]
  └─ Role: "Billing"
      └─ document_access: [doc_5]

When user queries with active_role_id="Customer Service":
  → Only doc_1 and doc_2 contexts are retrievable
```

**Implementation:**

The `hybrid_search()` function accepts `available_documents` list and filters all results before returning.

---

## Performance Characteristics

**Vector Search (FAISS):**
- Complexity: O(log n) with index structure
- Typical latency: 10-50ms for 1M vectors (CPU)
- Memory overhead: ~128 bytes per vector (metadata)

**Keyword Search (MongoDB BM25):**
- Complexity: O(n) term frequency lookup
- Typical latency: 50-200ms depending on index freshness
- Index size: ~10-20% of collection size

**Hybrid Search:**
- Total latency: vector + keyword time + merge time
- Typical end-to-end: 100-300ms (5-10 contexts retrieved)

**Embedding Generation:**
- OpenAI: ~50ms per API call
- Google Gemini: ~100ms per API call
- Batch processing: 100 chunks = 1-2 seconds

---

## Troubleshooting

**Issue: "Similarity score too low - no contexts retrieved"**
- Solution: Lower `similarity_threshold` in agent settings (default 0.5)
- Or: Increase `top_k` to get more candidates

**Issue: "Retrieved contexts not relevant"**
- Solution: Adjust `hybrid_search_alpha` toward pure vector (1.0) or pure keyword (0.0)
- Or: Upload more training documents for agent
- Or: Improve agent system prompt with better context requirements

**Issue: "FAISS index corrupted"**
- Solution: Restart service (indices reload from disk)
- Or: Delete `/data/faiss_indices/agent_{agent_id}.index` to rebuild from MongoDB

**Issue: "Embedding model dimension mismatch"**
- Error: "Provided dimension does not match vector size"
- Solution: Ensure embedding_model in agent config matches dimension of uploaded vectors
  - text-embedding-3-small: 384 dimensions
  - text-embedding-004: 768 dimensions

---

## Migration Notes

RAGdoll previously used MongoDB Atlas Vector Search but migrated to local FAISS for:
- **Cost:** $0.12 per 1M embeddings → $0 (local)
- **Latency:** 200-500ms → 10-50ms
- **Autonomy:** No cloud dependency
- **Privacy:** Embeddings never leave the system

See [FAISS_MIGRATION.md](../FAISS_MIGRATION.md) in the repository root for migration details.
