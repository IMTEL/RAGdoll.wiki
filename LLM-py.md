# LLM Interaction (LLM.py)

This page details the `src/LLM.py` module. For a higher-level overview of LLM integration, see [LLM Integration](LLM-Integration.md).

The `src/LLM.py` file is responsible for all interactions with Large Language Models (LLMs).

## Responsibilities
*   Connecting to LLM APIs (e.g., OpenAI, Hugging Face).
*   Formatting prompts.
*   Sending requests to LLMs.
*   Receiving and parsing responses.
*   Handling errors and retries.
*   Configuration for LLMs is managed via [`config.py`](Config-py.md).

*(Describe the supported LLMs, how to configure them, and key methods for interaction.)*