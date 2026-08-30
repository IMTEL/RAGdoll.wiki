# Document Upload Pipeline (context_upload.py)

The `src/context_upload.py` module handles document ingestion, chunking, embedding, and storage for RAGdoll's RAG system. It converts uploaded files into searchable chunks indexed in both MongoDB (metadata) and FAISS (vectors).

## Overview

**Key Responsibilities:**
- File format detection and parsing
- Semantic chunking with overlap
- Embedding generation (OpenAI/Gemini)
- FAISS index management (per-agent)
- MongoDB context storage
- Progress tracking and error handling

**Supported Formats:**
- PDF (.pdf) - Via unstructured[pdf]
- DOCX (.docx) - Via unstructured[docx]
- XLSX (.xlsx) - Via unstructured[xlsx]
- PPTX (.pptx) - Via unstructured[pptx]
- TXT (.txt) - Plain text
- Markdown (.md) - Markdown with front matter
- HTML (.html) - Web content

---

## Document Processing Pipeline

```
User Uploads File (RAGdollConfig UI)
    ↓
POST /api/upload/agent/{agent_id}
    ├─ agent_id: UUID of target agent
    ├─ role_id: UUID of role to assign document
    └─ file: Binary file (max 50 MB)
    ↓
┌─ process_file_and_store(file, agent_id, role_id)
│
├─1. PARSE FILE
│   ├─ Detect format from extension
│   ├─ Use unstructured[all-docs] library
│   └─ Extract raw text with metadata
│       Output: raw_text (string)
│
├─2. CHUNK TEXT
│   ├─ Split by: CHUNK_SIZE_CHARS (default 4000)
│   ├─ Overlap: CHUNK_OVERLAP_CHARS (default 200)
│   ├─ Example:
│   │   Chunk 0: chars 0-4000
│   │   Chunk 1: chars 3800-7800 (200 char overlap)
│   │   Chunk 2: chars 7600-11600
│   └─ Output: chunks[] (list of strings)
│
├─3. GENERATE EMBEDDINGS
│   ├─ For each chunk:
│   │   ├─ embedding_model.get_embedding(chunk_text)
│   │   └─ Output: vector (384 or 768 dimensions)
│   └─ Total: len(chunks) embeddings
│
├─4. STORE IN FAISS
│   ├─ Get or create FAISSVectorStore(agent_id)
│   ├─ Add all vectors to index
│   ├─ Persist to /data/faiss_indices/agent_{uuid}.index
│   └─ Output: FAISS index updated
│
├─5. STORE IN MONGODB
│   ├─ Create Document record:
│   │   ├─ id: UUID
│   │   ├─ name: Original file name
│   │   ├─ agent_id: Target agent
│   │   ├─ size_bytes: File size
│   │   ├─ created_at: Timestamp
│   │   └─ role_id: Assigned role
│   │
│   ├─ Create Context records for each chunk:
│   │   ├─ text: Chunk content (truncated in responses)
│   │   ├─ document_id: Link to Document
│   │   ├─ document_name: Source file name
│   │   ├─ chunk_id: UUID (unique per chunk)
│   │   ├─ chunk_index: Position (0, 1, 2, ...)
│   │   ├─ total_chunks: Total number of chunks
│   │   └─ metadata: Custom fields
│   │
│   └─ MongoDB indexes updated
│
└─ Return to client
    ├─ document_id: UUID of created document
    ├─ chunks_created: Number of chunks (len(chunks))
    ├─ tokens_estimated: Character count / 4 (rough estimate)
    └─ status: "success" or error message
```

---

## Chunking Strategy

### Why Chunking?

Large documents don't fit into LLM context windows. Chunking breaks them into manageable pieces that can be embedded and retrieved independently.

**Trade-offs:**
- **Larger chunks (8000 chars):** More context per chunk, fewer retrievals, risk of irrelevant info
- **Smaller chunks (2000 chars):** More granular retrieval, more API calls, fewer artifacts
- **Default (4000 chars):** Balanced for most use cases

### Overlap Mechanism

**Purpose:** Preserve context at chunk boundaries

**Example:**
```
Document: "The laser weapon fires X. Its thermal signature is Y. Ammunition is Z."

Chunks (size=50, overlap=10):
  Chunk 0: "The laser weapon fires X. Its thermal signature is Y"
  Chunk 1: "signature is Y. Ammunition is Z. ..." (repeats "signature is Y")
  
→ Query for "thermal signature" matches both chunks
→ Full context preserved across boundaries
```

**Formula:**
```python
chunks = []
start = 0
while start < len(text):
    end = min(start + CHUNK_SIZE, len(text))
    chunks.append(text[start:end])
    start += (CHUNK_SIZE - CHUNK_OVERLAP)  # Advance but leave overlap
```

### Chunk Index Metadata

Each chunk stores:
- `chunk_index`: Position in document (0, 1, 2, ...)
- `total_chunks`: Total chunks for this document
- `chunk_id`: Unique UUID for this specific chunk
- `document_id`: Link back to Document record

**Use:** Allows reassembly or reference (e.g., "See chunks 2-4 of laser_manual.pdf")

---

## Embedding Integration

### Embedding Model Selection

**At Upload Time:**
```python
# Agent's embedding model determines chunk embeddings
if agent.embedding_model == "openai:text-embedding-3-small":
    embedding_dim = 384
elif agent.embedding_model == "gemini:text-embedding-004":
    embedding_dim = 768
else:
    raise ValueError("Unknown embedding model")
```

**CRITICAL:** Embedding model used during upload must match retrieval embeddings. If model changes:
- Old indices become invalid (dimension mismatch)
- Must rebuild FAISS index by re-uploading documents
- Or manually migrate using FAISS utilities

### Embedding Cost Estimation

**Formula:**
```
Estimated tokens = character_count / 4 (average)
Cost (OpenAI) = (tokens / 1_000_000) * $0.02
Cost (Gemini) = (tokens / 1_000_000) * ~$0.025
```

**Example:**
```
10 MB document
= 10,000,000 characters
= 2,500,000 estimated tokens
= $0.05 (OpenAI) or $0.063 (Gemini)
```

---

## FAISS Index Management

### Per-Agent Indices

**Design:** Each agent maintains a separate FAISS index

**Benefits:**
- ✅ Isolation: Agent A's docs don't affect Agent B's search
- ✅ Scalability: Indices can be archived per agent
- ✅ Multi-tenancy: No cross-contamination of data

**Location:**
```
/data/faiss_indices/
├─ agent_12345678-1234-1234-1234-123456789abc.index
├─ agent_87654321-4321-4321-4321-cba987654321.index
└─ ...
```

### Index Type: IndexFlatL2

**Algorithm:** Exhaustive linear search with L2 (Euclidean) distance

```
For each query vector q:
  For each indexed vector v:
    distance = sqrt((q[0]-v[0])² + (q[1]-v[1])² + ... + (q[n]-v[n])²)
  Sort by distance
  Return top-k smallest distances
```

**Why L2?**
- ✅ Simple and deterministic
- ✅ Natural L2 normalization = cosine similarity
- ✅ No complex indexing structures (no IVF, no HNSW)

**Vector Normalization:**
```
Before indexing: v_norm = v / ||v||_2
During search: distance_l2(q_norm, v_norm) ≈ cosine_distance
```

### Index Persistence

**Automatic Save:**
```python
# After adding embeddings
faiss_store.add_vectors(embedding_matrix)
faiss_store.save_to_disk("/data/faiss_indices/agent_{agent_id}.index")
```

**Rebuild When:**
- Embedding model changes (re-upload documents with new model)
- Documents deleted (rebuild from remaining docs)
- Index corruption detected (rebuild from scratch)

---

## MongoDB Schema

### documents collection

```json
{
  "_id": "doc_uuid",
  "name": "laser_weapon_manual.pdf",
  "agent_id": "agent_uuid",
  "role_id": "role_uuid",
  "size_bytes": 245632,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z",
  "content_hash": "sha256(...)",  // For dedup check
  "metadata": {
    "pages": 42,
    "language": "en"
  }
}
```

**Indexes:**
```python
db.documents.create_index([("agent_id", 1)])
db.documents.create_index([("agent_id", 1), ("name", 1)], unique=True)
db.documents.create_index([("created_at", -1)])
```

### contexts collection

```json
{
  "_id": "context_uuid",
  "document_id": "doc_uuid",
  "document_name": "laser_weapon_manual.pdf",
  "agent_id": "agent_uuid",
  "chunk_id": "chunk_uuid",
  "chunk_index": 0,
  "total_chunks": 42,
  "text": "Laser weapon fires 50 rounds per second. Thermal signature is 2000K. ...",
  "text_length": 3847,
  "embedding_dim": 384,
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Indexes:**
```python
db.contexts.create_index([("agent_id", 1)])
db.contexts.create_index([("document_id", 1)])
db.contexts.create_index([("agent_id", 1), ("document_id", 1)])
db.contexts.create_index([("text", "text")])  # BM25 text search
```

---

## API Endpoint

### POST /api/upload/agent/{agent_id}

**Purpose:** Upload document and ingest into RAG system

**Request:**
```
Content-Type: multipart/form-data
Authorization: Bearer <JWT token> or X-Access-Key

Parameters:
  file: <binary file (max 50 MB)>
  role_id: <UUID of role to access this document>
  description: (optional) Human-readable document description
```

**Response (200 OK):**
```json
{
  "document_id": "doc_uuid",
  "filename": "laser_weapon_manual.pdf",
  "chunks_created": 42,
  "tokens_estimated": 12340,
  "size_bytes": 245632,
  "status": "success",
  "message": "Document processed and indexed successfully"
}
```

**Error Responses:**

| HTTP | Message | Cause |
|------|---------|-------|
| 400 | "File size exceeds 50MB limit" | Upload too large |
| 400 | "Unsupported file format" | .exe, .zip, etc. |
| 413 | "Request entity too large" | File > 50 MB |
| 500 | "Parsing failed: PDF corrupted" | Malformed document |
| 500 | "Embedding generation failed" | LLM API error |

### Example Requests

**cURL:**
```bash
curl -X POST http://localhost:8000/api/upload/agent/agent-uuid \
  -H "Authorization: Bearer token" \
  -F "file=@laser_manual.pdf" \
  -F "role_id=role-uuid"
```

**Python:**
```python
import requests

with open("laser_manual.pdf", "rb") as f:
    response = requests.post(
        "http://localhost:8000/api/upload/agent/agent-uuid",
        headers={"Authorization": f"Bearer {token}"},
        files={"file": f},
        data={"role_id": "role-uuid"}
    )
    print(response.json())
    # Output: {"document_id": "...", "chunks_created": 42, ...}
```

---

## Performance Characteristics

**Upload Latency (typical 10 MB document):**
```
File parsing:       500ms  (PDF extraction)
Text chunking:      50ms   (string operations)
Embedding gen:      5000ms (API calls, 50 chunks @ 100ms)
FAISS indexing:     200ms  (vector addition + save)
MongoDB storage:    500ms  (batch inserts)
─────────────────────────────
TOTAL:            ~6250ms  (~6 seconds)
```

**Bottleneck:** Embedding API calls (50+ external API round-trips)

**Optimization:**
- Batch embeddings if API supports (reduce latency by 50%)
- Use smaller embedding model (openai:small vs large)
- Increase chunk size (fewer chunks, fewer embeddings)

---

## Troubleshooting

**Error: "Unsupported file format"**
- Check file extension matches content (not .pdf.txt, etc.)
- Verify file is not corrupted (try opening locally)
- For Office docs: Ensure not password-protected

**Error: "Embedding generation failed"**
- Check EMBEDDING_API_KEY is valid
- Verify LLM provider has quota
- Check network connection to embedding service

**Upload seems stuck**
- Monitor progress via WebSocket (if implemented)
- Check API server logs for slow embedding calls
- Reduce chunk size temporarily for faster results

**FAISS index dimension mismatch**
- Cause: Embedding model changed since last upload
- Solution: Re-upload documents with new embedding model
- Or: Delete old index and rebuild from scratch

---

See [RAG-Upload-Documents.md](RAG-Upload-Documents) for user guide. See [RAG-Service.md](RAG-Service) for retrieval. See [Config-py.md](Config-py) for configuration variables.