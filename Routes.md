# API Routes (routes/)

The `src/routes/` directory defines the API endpoints for the chat service. For detailed descriptions of each endpoint, including request and response formats, please see the [API Reference](API-Reference.md).

Currently, the routes are organized into the following files:
*   `debug.py`: Provides endpoints for accessing in-memory logs for debugging purposes (see [Debug Logs API](#debug-logs)).
*   `progress.py`: Manages and tracks task progress through various API calls (see [Progress API](#progress)).
*   `upload.py`: Handles file uploads, primarily for ingesting documents into the [RAG Service](RAG-Service.md) (see [Upload API](#upload)).

## Responsibilities
*   Structuring API endpoints (e.g., using FastAPI routers).
*   Defining request and response models (often in `src/models/`).
*   Handling incoming API requests and delegating to appropriate service logic (e.g., functions in `pipeline.py`, `LLM.py`, `rag_service/`, `transcribe.py`).
*   Authentication and authorization for endpoints (if applicable).

*(This page provides an overview. For specifics, refer to [API-Reference.md](API-Reference.md).)*