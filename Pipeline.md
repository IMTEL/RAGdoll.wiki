# Processing Pipeline

The `pipeline.py` module likely defines and orchestrates the sequence of operations involved in processing a user's request from start to finish.

## Functionality

*   **Request Handling:** Takes an initial user request (which might be audio or text).
*   **Step Orchestration:** Manages the flow through various components:
    *   If audio, sends to `Transcription-Service.md`.
    *   Takes transcribed text (or direct text input).
    *   Potentially interacts with `RAG-Service.md` to retrieve context.
    *   Sends the text and context to `LLM-Integration.md`.
    *   Receives the LLM's response.
*   **Response Formatting:** Prepares the final response to be sent back to the client.
*   **Error Handling:** Manages errors that may occur at different stages of the pipeline.

## Example Flow

1.  User speaks to VR4VET NPC.
2.  Audio is sent to Chat-Service.
3.  `pipeline.py` directs audio to `transcribe.py`.
4.  `transcribe.py` returns text.
5.  `pipeline.py` sends text to `rag_service/` for context.
6.  `rag_service/` returns relevant documents.
7.  `pipeline.py` combines text and documents, sends to `LLM.py`.
8.  `LLM.py` returns a generated response.
9.  `pipeline.py` formats and returns the response.

*(This page can be expanded with more specific details about the pipeline's implementation, different pipeline configurations if they exist, and how it integrates with `streaming_ws.py` for real-time interactions.)*
