# Chat Service Pipeline

The chat service pipeline (`src/pipeline.py`) orchestrates the end-to-end flow of processing user queries in RAGdoll, combining conversation context, document retrieval, and LLM generation to produce contextually-aware responses.

## Architecture Overview

```
┌─ User Query ─┐
│              ↓
│     1. Generate Retrieval Query
│              │
│              ↓
│     2. Embed Query (OpenAI/Gemini)
│              │
│              ↓
│     3. Retrieve Relevant Contexts
│         (FAISS + BM25 Hybrid Search)
│              │
│              ↓
│     4. Assemble Full Prompt
│         (Agent Prompt + History + Contexts)
│              │
│              ↓
│     5. Send to LLM (OpenAI/Gemini/Idun)
│              │
│              ↓
│     6. Parse Response + Function Calls
│              │
│              ↓
│   ✓ Return to Client
└──────────────┘
```

---

## Pipeline Steps

1. **Query Embedding:** Convert the user’s query (or a combination of query and context) into an embedding using the embeddings model.
2. **Context Retrieval:** Perform a similarity search in the database to pull out relevant pieces of text (e.g., task guidance, environment details).
3. **Prompt Generation:** Combine the user’s query, retrieved context, and additional information (like user actions or environmental variables) into a well-structured prompt.
4. **LLM Generation:** Send the prompt to the LLM to generate a helpful, natural language response.
5. **Return Answer:** Deliver the response back to the VR environment, where the NPC can relay the information to the user.

## RAG Pipeline Implementation

- **Query Processing & Embedding:** Clean and preprocess the user query, then generate an embedding vector.
- **Similarity Search:** Use cosine similarity to compare the query embedding with stored document embeddings and retrieve the top N relevant documents.
- **Prompt Generation:** Combine the base prompt, user query, retrieved context, and any additional VR data.
- **LLM Response:** Pass the prompt to the LLM and post-process the response if needed.

For more details, see [chat_service_pipeline](https://github.com/vr4vet/chat-service/blob/main/docs/manuals/chat_service_pipeline.md).

## Diagram

![Pipeline Diagram](diagrams/pipeline.png)

*Place an exported pipeline diagram image in the diagrams/ folder to display it here.*
