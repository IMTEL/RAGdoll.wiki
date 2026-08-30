# Development Process

Guidelines for contributing to RAGdoll, including local setup, testing, deployment, and best practices.

---

## Local Development Setup

### Prerequisites

**Required:**
- Python 3.11 or 3.12
- Docker & Docker Compose
- Git
- Node.js 18+ (for frontend development)
- MongoDB 4.11+ (optional, Docker provides)

**Recommended:**
- VS Code with Python extension
- Postman or Insomnia (API testing)
- DBeaver (MongoDB browser)

### Backend Setup (RAGdoll)

**1. Clone Repository**
```bash
git clone https://github.com/vr4vet/RAGdoll.git
cd RAGdoll
```

**2. Create Virtual Environment**
```bash
python3.11 -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate      # Windows
```

**3. Install Dependencies**
```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Testing + linting
```

**4. Configure Environment**
```bash
cp .env.example .env
# Edit .env with your settings
```

**Minimal .env:**
```
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=ragdoll
JWT_TOKEN_SECRET=dev-secret-key-change-in-prod
FAISS_INDEX_PATH=/data/faiss_indices
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=...
```

**5. Start Services (Docker Compose)**
```bash
docker-compose up -d  # Start MongoDB + Keycloak in background
```

**6. Run Application**
```bash
# Development with hot reload
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

# Or run in background
python -m uvicorn src.main:app --host 0.0.0.0 --port 8000 &
```

**7. Verify**
```bash
curl http://localhost:8000/health  # Should return {"status": "ok"}
open http://localhost:8000/docs     # Swagger UI
```

### Frontend Setup (RAGdollChat & RAGdollConfig)

**RAGdollChat (User Chat Interface)**
```bash
cd RAGdollChat
npm install
npm run dev  # Starts on port 3001
# Browse: http://localhost:3001
```

**RAGdollConfig (Admin Dashboard)**
```bash
cd RAGdollConfig
npm install
npm run dev  # Starts on port 3000
# Browse: http://localhost:3000
```

---

## Testing

### Unit Tests

**Run All Tests**
```bash
pytest                           # All tests
pytest tests/test_llm.py         # Single file
pytest tests/test_llm.py::test_openai_generate  # Single test
pytest -v                        # Verbose
pytest -k "embedding"            # Run tests matching pattern
```

**Coverage**
```bash
pytest --cov=src                 # Show coverage
pytest --cov=src --cov-report=html  # HTML report
```

### Test Structure

**Location:** `tests/` directory

**Files:**
```
tests/
├── conftest.py              # Pytest fixtures (shared setup)
├── test_authservice.py      # Auth module tests
├── test_config.py           # Configuration tests
├── test_crypto_utils.py     # Encryption tests
├── test_document_upload.py  # Upload pipeline tests
├── test_scraper.py          # Web scraper tests
├── dao/
│   ├── test_agent_dao.py    # Agent persistence
│   ├── test_document_dao.py # Document persistence
│   └── test_context_dao.py  # Context (RAG) persistence
└── routes/
    ├── test_chat_routes.py  # Chat endpoints
    ├── test_agent_routes.py # Agent management endpoints
    └── test_upload_routes.py # Document upload endpoints
```

### Example Test

```python
# tests/test_llm.py
import pytest
from src.llm import create_llm, LLMAPIError

@pytest.mark.asyncio
async def test_openai_generate():
    """Test OpenAI LLM generation."""
    llm = create_llm("openai", "gpt-4o-mini", "sk-test-key")
    
    response = await llm.generate("Hello")
    assert isinstance(response, str)
    assert len(response) > 0

@pytest.mark.asyncio
async def test_mock_llm():
    """Test mock LLM (for CI/CD)."""
    llm = create_llm("mock", "mock", "mock")
    
    response = await llm.generate("Test prompt")
    assert response == "Mock response"

@pytest.fixture
def mock_agent_config():
    """Fixture providing test agent."""
    return {
        "name": "Test Agent",
        "llm_provider": "mock",
        "llm_model": "mock"
    }
```

### Test Database (Fixtures)

**conftest.py:**
```python
import pytest
from mongomock import MongoClient  # Mock MongoDB

@pytest.fixture
def mock_db():
    """Provide in-memory MongoDB for testing."""
    client = MongoClient()
    db = client["ragdoll_test"]
    yield db
    client.close()

@pytest.fixture
def agent_dao(mock_db):
    """Provide DAO with mock database."""
    from src.rag_service.dao.agent_dao import AgentDAO
    return AgentDAO(mock_db)
```

### CI/CD Testing

**GitHub Actions (.github/workflows/tests.yml):**
```yaml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.11', '3.12']
    
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install dependencies
        run: |
          pip install -r requirements-dev.txt
      - name: Run tests
        run: pytest --cov=src
      - name: Upload coverage
        uses: codecov/codecov-action@v2
```

---

## Deployment

### Development Deployment (Local Docker)

```bash
cd RAGdoll
docker-compose -f docker-compose.local.yml up -d
# Services:
# - FastAPI: http://localhost:8000
# - MongoDB: mongodb://localhost:27017
# - Keycloak: http://localhost:8080
```

### Staging Deployment

**Build Image:**
```bash
docker build -t ragdoll:staging -f Dockerfile .
docker tag ragdoll:staging ghcr.io/vr4vet/ragdoll:staging
docker push ghcr.io/vr4vet/ragdoll:staging
```

**Deploy:**
```bash
cd deployment/staging
kubectl apply -f deployment.yaml  # Or docker-compose
```

### Production Deployment

**Build & Push:**
```bash
docker build -t ragdoll:1.0.0 -f Dockerfile .
docker tag ragdoll:1.0.0 ghcr.io/vr4vet/ragdoll:1.0.0
docker push ghcr.io/vr4vet/ragdoll:1.0.0
```

**Environment Variables (Production .env):**
```
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net
JWT_TOKEN_SECRET=<strong-random-key>
FAISS_INDEX_PATH=/mnt/data/faiss_indices  # Persistent volume
OPENAI_API_KEY=<real-key>
GEMINI_API_KEY=<real-key>
LOG_LEVEL=INFO
DEBUG=false
```

**Health Check:**
```bash
curl https://api.ragdoll.example.com/health
# Should return: {"status": "ok", "service": "RAGdoll"}
```

---

## Debugging

### Enable Debug Mode

```bash
# CLI
DEBUG=true uvicorn src.main:app --reload

# Or in .env
DEBUG=true
```

### Logging

**View Logs:**
```bash
# Application logs
tail -f logs/application.log

# Docker logs
docker-compose logs -f ragdoll_backend

# Filter by level
grep "ERROR" logs/application.log
```

**Configure Logging:**
```python
# src/config.py
LOG_LEVEL = "DEBUG"  # DEBUG, INFO, WARNING, ERROR, CRITICAL
```

### Remote Debugging (VS Code)

**launch.json:**
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "RAGdoll Backend",
            "type": "python",
            "request": "launch",
            "module": "uvicorn",
            "args": ["src.main:app", "--reload", "--host", "0.0.0.0"],
            "jinja": true,
            "justMyCode": true
        }
    ]
}
```

### Debugging Routes

**Add Breakpoint:**
```python
# src/routes/chat.py
@router.post("/ask")
async def chat_ask(command: Command):
    breakpoint()  # Execution pauses here
    response = await pipeline.run(command)
    return response
```

---

## Code Quality

### Linting & Formatting

**Install Tools:**
```bash
pip install flake8 black isort mypy
```

**Run Checks:**
```bash
# Lint
flake8 src/ tests/

# Format
black src/ tests/

# Type checking
mypy src/

# Import sorting
isort src/ tests/
```

**Auto-format on Save (VS Code):**
Add to `.vscode/settings.json`:
```json
{
    "python.formatting.provider": "black",
    "[python]": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "ms-python.python"
    }
}
```

### Pre-commit Hooks

**.pre-commit-config.yaml:**
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.1.0
    hooks:
      - id: black
  - repo: https://github.com/PyCQA/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
```

**Install Hooks:**
```bash
pre-commit install
# Now runs on every commit
```

---

## Git Workflow

### Branching Strategy

```
main (production)
├── release/1.0.0
└── develop (staging)
    ├── feature/llm-streaming
    ├── feature/faiss-indexing
    ├── bugfix/auth-timeout
    └── docs/api-reference
```

### Creating a Feature

```bash
# 1. Update develop
git checkout develop
git pull origin develop

# 2. Create feature branch
git checkout -b feature/new-feature

# 3. Make commits
git add .
git commit -m "feat: add new feature"

# 4. Push and create PR
git push origin feature/new-feature

# 5. (On GitHub) Create pull request
# - Link to issue
# - Add description
# - Request review
```

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>

Types: feat, fix, docs, style, refactor, test, chore
Scopes: llm, rag, auth, api, transcribe, etc.
```

**Examples:**
```
feat(llm): add streaming response support
fix(rag): handle FAISS index not found error
docs(api): update endpoint documentation
```

### Pull Request Checklist

- [ ] Tests passing (pytest)
- [ ] Linting passed (flake8, black)
- [ ] Type checks pass (mypy)
- [ ] Code reviewed by peer
- [ ] Linked to issue
- [ ] Commits squashed if needed
- [ ] Documentation updated

---

## Continuous Integration

### GitHub Actions Workflow

**.github/workflows/ci.yml:**
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      mongodb:
        image: mongo:4.11
        options: >-
          --health-cmd mongosh
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 27017:27017

    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-python@v2
        with:
          python-version: 3.11
      
      - name: Install dependencies
        run: |
          pip install -r requirements-dev.txt
      
      - name: Lint
        run: |
          flake8 src/ tests/
          black --check src/ tests/
      
      - name: Type check
        run: mypy src/
      
      - name: Tests
        run: pytest --cov=src
      
      - name: Upload coverage
        uses: codecov/codecov-action@v2

  build:
    runs-on: ubuntu-latest
    needs: test
    
    steps:
      - uses: actions/checkout@v2
      - name: Build Docker image
        run: docker build -t ragdoll:${{ github.sha }} .
      - name: Push to registry
        run: docker push ghcr.io/vr4vet/ragdoll:${{ github.sha }}
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Port 8000 already in use" | `lsof -i :8000` then `kill -9 <pid>` |
| "MongoDB connection refused" | Start MongoDB: `docker-compose up -d` |
| "Module not found" | Install deps: `pip install -r requirements.txt` |
| "FAISS index path not found" | Create dir: `mkdir -p /data/faiss_indices` |
| "Whisper model download timeout" | Pre-download: `python -c "import whisper; whisper.load_model('base')"` |
| "CORS error in browser" | Add frontend URL to CORS in main.py |

---

## Performance Profiling

### Using cProfile

```python
import cProfile
import pstats

# Profile a function
cProfile.run('slow_function()', 'output.prof')

# View results
stats = pstats.Stats('output.prof')
stats.sort_stats('cumulative')
stats.print_stats(10)  # Top 10 slowest
```

### Memory Profiling

```bash
pip install memory-profiler

python -m memory_profiler src/pipeline.py
```

---

See [Codebase-Architecture.md](Codebase-Architecture) for project structure. See [Config-py.md](Config-py) for configuration. See [API-Reference.md](API-Reference) for endpoint testing. See [Contributing.md](Contributing) for contribution guidelines.
