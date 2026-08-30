# Setup and Installation

This guide covers the RAGdoll FastAPI backend. The project is defined in `pyproject.toml`; it does not maintain a `requirements.txt` file.

## Prerequisites

- Python 3.11 (the supported range is `>=3.11,<3.12`)
- Docker Desktop and Docker Compose for the local MongoDB/Keycloak stack
- A `.env` file with at least `FERNET_KEY`; see [Config-py](Config-py) for all settings

## Local Development

From the backend repository root (`RAGdoll/`):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install uv
uv sync --group dev
docker compose -f docker-compose.local.yml up --build
```

The local Compose file exposes the backend at `http://localhost:8000`, MongoDB at `localhost:27017`, and Keycloak at `http://localhost:8080`. It mounts a Docker-managed local volume at `/data/faiss_indices`; FAISS is local to the deployment, not a cloud vector database.

To run the backend outside the container after its dependencies are available:

```powershell
uv run uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

OpenAPI is available at `http://127.0.0.1:8000/docs`. `GET /` returns the welcome payload and `GET /ping` returns a set containing `"Pong"`.

## Production Compose

The root `docker-compose.yml` runs Nginx, MongoDB, Keycloak, the FastAPI backend, RAGdollConfig, and RAGdollChat. Populate the required secret variables in `.env`, then run:

```bash
docker compose up -d --build
```

See [Deployment](Deployment) for the production environment variables and reverse-proxy configuration.
