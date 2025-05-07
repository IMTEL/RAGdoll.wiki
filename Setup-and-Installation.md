# Setup and Installation

This guide provides instructions for setting up and running the Chat-Service.

## Prerequisites

*   Python 3.x
*   Docker (recommended for ease of deployment)
*   Other dependencies as listed in `requirements.txt`

## Using Docker (Recommended)

The service can be built and run using Docker and Docker Compose.

1.  **Build the Docker image:**
    ```bash
    docker-compose build
    ```
2.  **Run the service:**
    ```bash
    docker-compose up
    ```
    The service should now be accessible based on the port mappings in `docker-compose.yml`.

## Manual Installation

1.  **Clone the repository (if not already done).**
2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Configure environment variables:**
    Set up any necessary environment variables (e.g., API keys for LLMs, database connections). Refer to `config.py` or a sample `.env` file if available.
5.  **Run the application:**
    The command to run the application will depend on the web server/framework used (e.g., Uvicorn for FastAPI). This is typically defined in `main.py` or a run script.
    ```bash
    # Example for FastAPI with Uvicorn
    # uvicorn src.main:app --reload
    ```

## Configuration

Key configuration options can be found in `src/config.py`. This may include:
*   LLM model selection
*   API keys
*   Database URIs
*   Service ports
*   Paths for RAG data

Ensure these are correctly set for your environment.
