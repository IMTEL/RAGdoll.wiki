# Uploading Documents to the RAG Knowledge Base

This guide explains how to upload documents to an agent's knowledge base so they can be used for Retrieval Augmented Generation (RAG). Documents are automatically chunked, embedded, and indexed in FAISS for efficient semantic search.

## Overview

**Supported File Formats:**
- PDF (.pdf)
- Microsoft Word (.docx)
- Microsoft Excel (.xlsx)
- Microsoft PowerPoint (.pptx)
- Plain Text (.txt)
- Markdown (.md)
- HTML (.html)

**Constraints:**
- Maximum file size: 50MB
- Files are chunked into 4000-character segments with 200-character overlap
- All documents are namespaced to an agent and stored in MongoDB
- Embeddings are indexed in FAISS for per-agent isolated search

---

## Method 1: Using RAGdollConfig UI (Recommended)

The easiest way to upload documents is via the RAGdollConfig web interface.

### Steps:

1. **Navigate to RAGdollConfig**
   - Open your browser to http://localhost:3000 (or your deployment URL)
   - Sign in with your Keycloak account (or use demo mode)

2. **Go to Document Management**
   - Click on an agent in the left sidebar
   - Navigate to the **Documents** section (usually a tab or menu item)

3. **Upload Document**
   - Click **"Upload Document"** or **"Add Knowledge Base File"** button
   - Select a file from your computer
   - The file will be automatically parsed and processed

4. **Monitor Progress**
   - The interface shows upload progress with:
     - File name and size
     - Number of chunks created
     - Processing status
     - Estimated tokens used

5. **Verify Upload**
   - Once complete, the document appears in the document list
   - Documents show metadata: creation date, chunk count, size

---

## Method 2: Using REST API

Upload documents programmatically via the backend API.

### Endpoint

```
POST /api/upload/agent/{agent_id}
```

### Parameters

**Path Parameters:**
- `agent_id` (string, required): UUID of the target agent

**Request Body (multipart/form-data):**
- `file` (file, required): Document file (max 50MB)

### Example cURL Request

```bash
# Basic file upload
curl -X POST "http://localhost:8000/api/upload/agent/550e8400-e29b-41d4-a716-446655440000" \
  -F "file=@/path/to/document.pdf" \
  -H "Authorization: Bearer <jwt_token>"

# With PowerShell
$params = @{
  Uri     = 'http://localhost:8000/api/upload/agent/550e8400-e29b-41d4-a716-446655440000'
  Method  = 'POST'
  Headers = @{ 'Authorization' = 'Bearer <jwt_token>' }
  Form    = @{ file = Get-Item -Path 'C:\document.pdf' }
}
Invoke-RestMethod @params
```

### Example Python Request

```python
import requests

agent_id = "550e8400-e29b-41d4-a716-446655440000"
jwt_token = "<your_jwt_token>"

with open("document.pdf", "rb") as f:
    files = {"file": f}
    headers = {"Authorization": f"Bearer {jwt_token}"}
    response = requests.post(
        f"http://localhost:8000/api/upload/agent/{agent_id}",
        files=files,
        headers=headers
    )
    print(response.json())
```

### Response (200 OK)

```json
{
  "message": "Document uploaded successfully",
  "document_id": "550e8400-e29b-41d4-a716-446655440001",
  "document_name": "knowledge_base.pdf",
  "size_bytes": 2048576,
  "chunks_created": 25,
  "estimated_tokens": 7500
}
```

### Error Responses

**400 Bad Request** - File format not supported:
```json
{
  "detail": "Unsupported file format. Supported formats: pdf, docx, xlsx, pptx, txt, md, html"
}
```

**413 Payload Too Large** - File exceeds 50MB limit:
```json
{
  "detail": "File size exceeds maximum allowed size of 50MB"
}
```

**401 Unauthorized** - Invalid JWT token:
```json
{
  "detail": "Access token expired or invalid"
}
```

**403 Forbidden** - User doesn't have access to agent:
```json
{
  "detail": "You do not have permission to upload documents to this agent"
}
```

**500 Internal Server Error** - Processing failure:
```json
{
  "detail": "Error processing file. Please check file format and try again."
}
```

---

## Method 3: Using FastAPI Swagger UI (Development)

For development and testing, use the interactive Swagger documentation.

### Steps:

1. **Start the Backend**
   ```bash
   cd RAGdoll
   python -m uvicorn src.main:app --reload
   ```

2. **Open Swagger UI**
   - Navigate to http://localhost:8000/docs in your browser

3. **Locate Upload Endpoint**
   - Scroll to the **POST /api/upload/agent/{agent_id}** section
   - (Labeled as "Upload a document to an agent's knowledge base")

4. **Click "Try it out"**
   - Fill in `agent_id` with target agent UUID
   - Click **"Choose Files"** to select your document
   - Click **"Execute"** to upload

5. **Review Response**
   - Success shows document metadata and chunk count
   - Errors show detailed error messages

---

## Processing Details

### Chunking Strategy

When a document is uploaded, it's processed as follows:

1. **File Parsing**
   - Extract text from file (format-specific extractors)
   - Normalize whitespace and remove control characters
   - Handle embedded images/tables (extracted as text)

2. **Text Chunking**
   - Split into 4000-character chunks
   - 200-character overlap between chunks (5% of chunk size)
   - Preserves sentence boundaries when possible
   - Maintains metadata: chunk index, total chunks

3. **Embedding**
   - Create vector embedding for each chunk
   - Uses agent's configured embedding model:
     - OpenAI text-embedding-3-small (384 dims) - default
     - Google text-embedding-004 (768 dims)
   - Batch processing for efficiency

4. **Storage**
   - Store contexts in MongoDB collection
   - Index vectors in FAISS (per-agent)
   - Save document metadata
   - Create searchable metadata in MongoDB (BM25 index)

### Token Estimation

Token count is estimated based on:
- Text length: ~1 token per 4 characters
- For 4000-char chunks: ~1000 tokens/chunk
- Estimate shown in response: `chunks_created * ~300 tokens`

**Example:**
- Document: 50KB text file
- Chunks created: 15
- Estimated tokens: 4,500
- Actual API cost: Varies by embedding provider

---

## Role-Based Document Access

After uploading, documents can be assigned to specific agent roles for fine-grained access control.

### Setup:

1. **List Available Roles**
   ```bash
   GET /api/agents/{agent_id}
   ```
   Returns agent with roles array

2. **Assign Document to Role**
   ```bash
   PUT /api/agents/{agent_id}
   ```
   Modify role's `document_access` list to include document UUID

3. **Test Access**
   ```bash
   POST /api/chat/ask
   {
     "agent_id": "...",
     "active_role_id": "role_name",
     "chat_log": [...]
   }
   ```
   Only documents in active role's access list will be retrieved

### Example:

```json
{
  "id": "agent_uuid",
  "name": "Customer Service Bot",
  "roles": [
    {
      "name": "tier1_support",
      "description": "First-level support",
      "document_access": ["doc_1", "doc_2"]  // Only these documents
    },
    {
      "name": "tier2_support",
      "description": "Advanced support",
      "document_access": ["doc_1", "doc_2", "doc_3", "doc_4"]
    }
  ]
}
```

---

## Best Practices

### Document Preparation

- **Clarity:** Use clear, concise language in documents
- **Structure:** Organize with headings and sections
- **Format:** Use markdown for better structure than plain text
- **Context:** Provide background information for specialized content
- **Length:** Optimal chunk size is ~4000 chars; break very large documents into multiple files

### Content Guidelines

- **Accuracy:** Verify all information before uploading
- **Currency:** Keep documents up-to-date; re-upload when changed
- **Scope:** Upload only documents relevant to the agent's purpose
- **Privacy:** Never upload documents containing sensitive personal information

### Troubleshooting

**Issue: "File format not supported"**
- Solution: Convert to one of the supported formats (PDF, DOCX, TXT, MD, etc.)
- If using PDF with images only: Extract text or manually copy content to TXT

**Issue: "Chunks too short or too long"**
- Solution: Edit CHUNK_SIZE_CHARS in config.py
- Default 4000 chars works for most use cases

**Issue: "Retrieved contexts not relevant"**
- Solution: Upload more specific training documents
- Or: Adjust agent's hybrid_search_alpha toward pure vector search (1.0)

**Issue: "Document not appearing in chat responses"**
- Solution: Verify role-based document access is configured
- Check that active role includes document in its document_access list

---

## Monitoring & Management

### List Documents

```bash
GET /api/documents?agent_id={agent_id}
```

Returns all documents for an agent with metadata:
```json
{
  "documents": [
    {
      "id": "uuid",
      "name": "document.pdf",
      "agent_id": "uuid",
      "size_bytes": 1024000,
      "chunk_count": 15,
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

### Check Upload Status

```bash
GET /api/upload-status?task_id={task_id}
```

Returns processing progress:
```json
{
  "status": "processing|completed|failed",
  "progress_percent": 75,
  "chunks_processed": 12,
  "total_chunks": 15
}
```

### Delete Document

```bash
DELETE /api/documents/{document_id}
```

Removes document and all associated embeddings from FAISS and MongoDB.

---

## Storage Architecture

### MongoDB Storage

**Document Metadata:**
```
Collection: documents
{
  _id: ObjectId,
  id: UUID,
  name: "filename.pdf",
  agent_id: UUID,
  size_bytes: 2048576,
  chunk_count: 15,
  created_at: ISODate,
  updated_at: ISODate
}
```

**Context Chunks:**
```
Collection: contexts
{
  _id: ObjectId,
  agent_id: UUID,
  document_id: UUID,
  chunk_id: UUID,
  chunk_index: 0,
  total_chunks: 15,
  text: "chunk content...",
  document_name: "filename.pdf"
}
```

### FAISS Storage

**Per-Agent Index:**
```
/data/faiss_indices/
├── agent_{uuid}.index          # FAISS IndexFlatL2
└── agent_{uuid}_metadata.npy   # Chunk metadata pickled
```

---

## 1. Start the FastAPI Server

Open a terminal in the root of your project and run:

```bash

uvicorn src.main:app --reload

