# Architecture

This page outlines the general architecture of the Chat-Service.

*(Based on the file structure, a more detailed architecture diagram and description would be beneficial here. This section can be expanded as the service evolves.)*

## Key Components

*   **`main.py`**: Likely the main entry point for the service, setting up the server (e.g., FastAPI/Flask).
*   **`routes/`**: Contains API endpoint definitions.
*   **`LLM.py`**: Handles interactions with the Large Language Model.
*   **`transcribe.py`**: Manages the audio transcription process.
*   **`rag_service/`**: Implements the Retrieval Augmented Generation logic.
*   **`pipeline.py`**: Potentially orchestrates the flow of data between transcription, RAG, and LLM.
*   **`config.py`**: Manages configuration settings for the service.
*   **`streaming_ws.py`**: Suggests WebSocket support for real-time communication.
*   **`context_upload.py`**: Likely handles uploading documents or data for the RAG service.

## Interactions

Clients (e.g., VR4VET applications) would typically interact with the service via its API endpoints. A common flow might be:
1.  Client sends audio to a transcription endpoint.
2.  Transcription service converts audio to text.
3.  Text, along with context, is sent to an LLM/RAG endpoint.
4.  The pipeline processes the request, potentially using RAG to fetch relevant documents.
5.  The LLM generates a response.
6.  The response is sent back to the client.
