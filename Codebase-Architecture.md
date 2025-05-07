# Codebase Architecture

This page outlines the architecture of the `chat-service`.

## Overview
*(Describe the overall architecture, major components, and how they interact. You can include diagrams if helpful.)*

## Key Components
*   **API Endpoints (`src/routes/`)**: Defines the public interface of the service.
*   **Core Logic (`src/main.py`, `src/pipeline.py`)**: Orchestrates the service operations.
*   **LLM Interaction (`src/LLM.py`)**: Handles communication with Large Language Models.
*   **Transcription Service (`src/transcribe.py`)**: Manages audio transcription.
*   **RAG Service (`src/rag_service/`)**: Implements Retrieval Augmented Generation.
*   **Configuration (`src/config.py`)**: Manages service settings.
*   **WebSocket Handling (`src/streaming_ws.py`)**: For real-time communication.

*(Detail each component, its responsibilities, and its interactions.)*