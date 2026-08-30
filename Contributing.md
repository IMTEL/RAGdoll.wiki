# Contributing to RAGdoll

We welcome contributions! This guide covers development setup, coding standards, Git workflow, and pull request process.

---

## Before You Start

1. **Check existing issues** - Search [GitHub Issues](https://github.com/vr4vet/RAGdoll/issues) for similar work
2. **Open an issue first** - For features/major changes, discuss design before implementation
3. **Read architecture docs** - Understand [Codebase Architecture](Codebase-Architecture), [Design Patterns](Design-Patterns)
4. **Set up dev environment** - Follow [Development-Process.md](Development-Process) setup steps

---

## Development Setup

### Python Backend

```bash
# Clone & setup
git clone https://github.com/vr4vet/RAGdoll.git
cd RAGdoll
python3.11 -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements-dev.txt

# Start services
docker-compose up -d

# Run app
uvicorn src.main:app --reload

# Run tests
pytest --cov=src
```

### Frontend (RAGdollChat / RAGdollConfig)

```bash
cd RAGdollChat
npm install
npm run dev  # Port 3001

# Or RAGdollConfig (admin)
cd RAGdollConfig
npm install
npm run dev  # Port 3000
```

---

## Coding Standards

### Python

**PEP 8 + Type Hints:**
```python
from typing import List, Optional, Dict
from pydantic import BaseModel, Field

class Agent(BaseModel):
    """Represent a conversational agent."""
    
    id: str = Field(..., description="Unique agent ID")
    name: str = Field(..., max_length=100)
    llm_provider: str = Field(default="openai")
    roles: List[str] = Field(default_factory=list)
    
    def get_role(self, role_id: str) -> Optional[Dict]:
        """Retrieve role by ID with error handling."""
        try:
            return next((r for r in self.roles if r["id"] == role_id), None)
        except (KeyError, TypeError) as e:
            logger.error(f"Error retrieving role {role_id}: {e}")
            return None
```

**Async/Await Pattern:**
```python
# ✅ Prefer async for I/O operations
async def transcribe_audio(audio_data: bytes) -> dict:
    """Transcribe audio asynchronously."""
    model = get_whisper_model()
    result = await model.transcribe(audio_data)
    return result

# ❌ Avoid blocking calls in async functions
async def bad_transcribe(audio_data: bytes):
    time.sleep(5)  # BLOCKS entire event loop!
    return transcribe(audio_data)
```

**Error Handling:**
```python
# Custom exceptions (inherit from base)
class RAGdollError(Exception):
    """Base exception for RAGdoll."""
    pass

class TranscriptionError(RAGdollError):
    """Transcription-specific error."""
    pass

# Usage
try:
    result = await transcribe_audio(audio_bytes)
except AudioTooLongError as e:
    logger.warning(f"Audio too long: {e}")
    return {"error": "AUDIO_TOO_LONG", "message": str(e)}
except TranscriptionError as e:
    logger.error(f"Transcription failed: {e}")
    return {"error": "TRANSCRIPTION_FAILED"}
```

**Logging:**
```python
import logging

logger = logging.getLogger(__name__)

logger.info(f"Starting transcription for agent: {agent_id}")
logger.debug(f"Model: {model_name}, Language: {language}")
logger.warning(f"High latency detected: {latency}ms")
logger.error(f"Failed to load FAISS index: {e}")
```

### TypeScript/React

**Naming & Structure:**
```typescript
// ✅ Clear, descriptive names
interface AgentConfig {
  id: string;
  name: string;
  llmProvider: "openai" | "gemini";
  embeddingModel: string;
}

// ✅ Type all props
interface ChatWindowProps {
  agentId: string;
  onMessageSent?: (message: string) => void;
  isLoading?: boolean;
}

// ✅ Use React Query for server state
const { data: agent, isLoading } = useQuery(
  ["agent", agentId],
  () => fetchAgent(agentId)
);
```

---

## Git Workflow

### Commit Messages

**Format:** `<type>(<scope>): <description>`

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `test` - Test additions/changes
- `refactor` - Code refactoring (no logic change)
- `perf` - Performance improvement
- `chore` - Dependency updates, build changes
- `ci` - CI/CD changes

**Scopes:**
- `llm` - LLM provider integration
- `rag` - RAG/FAISS vector store
- `auth` - Authentication/JWT
- `api` - API endpoints
- `transcribe` - Audio transcription
- `embed` - Embedding models
- `ui` - Frontend components
- `deploy` - Deployment/Docker

**Examples:**
```
feat(llm): add streaming response support
fix(rag): handle FAISS index deletion error
docs(api): update endpoint documentation for /api/agents
test(transcribe): add Whisper model fallback tests
refactor(rag): extract hybrid search into separate module
perf(embed): cache embedding models in singleton
chore(deps): upgrade FastAPI to 0.115.8
```

### Branching

**Branch Names:** `<type>/<description>`

```bash
# Features
git checkout -b feat/streaming-chat-responses
git checkout -b feat/gemini-provider-support

# Bugfixes
git checkout -b fix/faiss-memory-leak
git checkout -b fix/auth-token-expiry

# Documentation
git checkout -b docs/api-authentication-guide
```

### Workflow Steps

**1. Create Branch**
```bash
git checkout develop
git pull origin develop
git checkout -b feat/my-feature
```

**2. Develop & Test**
```bash
# Make changes
pytest --cov=src  # Verify tests pass
black src/        # Format code
flake8 src/       # Lint
mypy src/         # Type checking
```

**3. Commit**
```bash
git add .
git commit -m "feat(llm): add streaming support

- Stream tokens as they arrive
- Support cancellation tokens
- Add tests for streaming error handling"
```

**4. Push & Create PR**
```bash
git push origin feat/my-feature
# Open GitHub PR → Add description → Request review
```

**5. Code Review**
- Address reviewer comments
- Push new commits (don't force push)
- Maintainer approves → merges to `develop`

**6. Cleanup**
```bash
git checkout develop
git pull origin develop
git branch -d feat/my-feature
```

---

## Testing Requirements

### Unit Tests

**Must cover:**
- Happy path (normal operation)
- Error cases (exceptions, invalid input)
- Edge cases (empty lists, None values, boundaries)

**Example:**
```python
# tests/test_llm.py
import pytest
from src.llm import create_llm, LLMAPIError

@pytest.mark.asyncio
async def test_openai_generate_success():
    """Happy path: successful generation."""
    llm = create_llm("openai", "gpt-4o-mini", "sk-test")
    response = await llm.generate("Hello")
    
    assert isinstance(response, str)
    assert len(response) > 0

@pytest.mark.asyncio
async def test_openai_api_error():
    """Error path: API error handling."""
    llm = create_llm("openai", "gpt-4o-mini", "sk-invalid")
    
    with pytest.raises(LLMAPIError):
        await llm.generate("Test")

@pytest.mark.asyncio
async def test_empty_prompt():
    """Edge case: empty prompt."""
    llm = create_llm("mock", "mock", "mock")
    response = await llm.generate("")
    
    assert response is not None
```

### Running Tests

```bash
pytest                           # All tests
pytest tests/test_llm.py         # Single file
pytest -v                        # Verbose
pytest -k "llm"                  # Pattern matching
pytest --cov=src --cov-report=html  # Coverage report
```

### Coverage Requirements

- Minimum 80% line coverage
- 100% coverage for critical paths (auth, data access, LLM calls)

---

## Pull Request Process

### Creating a PR

1. **Title:** Use conventional format: `feat(scope): description`
2. **Description:** Fill PR template with:
   - **What:** Summary of changes
   - **Why:** Problem being solved
   - **How:** Implementation approach
   - **Testing:** How to verify changes
   - **Checklist:** Confirm standards met

**Template:**
```markdown
## Description
Brief summary of changes

## Motivation
Why is this change needed?

## Testing
How was this tested?
- [ ] Unit tests added
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No breaking changes (or noted)
- [ ] Linked to issue

## Related Issues
Closes #123
```

### Review Process

**Reviewer Responsibilities:**
- ✅ Check logic correctness
- ✅ Verify test coverage
- ✅ Ensure design consistency
- ✅ Review error handling
- ✅ Check performance implications

**Common Review Comments:**

```python
# ❌ Missing error handling
def get_agent(agent_id: str):
    return agent_dao.find_by_id(agent_id)

# ✅ Handle not found case
def get_agent(agent_id: str) -> Optional[Agent]:
    try:
        return agent_dao.find_by_id(agent_id)
    except AgentNotFoundError:
        logger.warning(f"Agent not found: {agent_id}")
        return None
```

---

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Tests failing locally but passing in CI | Check Python version (should be 3.11+), update dependencies |
| FAISS index errors | Ensure `/data/faiss_indices` exists and is writable |
| MongoDB connection refused | Start services: `docker-compose up -d` |
| Import errors after adding files | Add `__init__.py` to package directories |
| Async/await issues | Use `pytest.mark.asyncio` for async tests |
| CORS errors in browser | Add frontend URL to `CORS_ORIGINS` in config |

---

## Code Review Checklist

**For Reviewers:**

- [ ] Does the code follow the coding standards?
- [ ] Are tests adequate and passing?
- [ ] Is error handling comprehensive?
- [ ] Are there type hints?
- [ ] Is logging appropriate?
- [ ] Are there performance concerns?
- [ ] Does it follow existing patterns (Singleton, Factory, DAO)?
- [ ] Is documentation/comments clear?
- [ ] Are there any security issues?

**For Authors:**

- [ ] All tests passing: `pytest --cov=src`
- [ ] Code formatted: `black src/`
- [ ] Linting clean: `flake8 src/`
- [ ] Type checking: `mypy src/`
- [ ] Commit messages follow convention
- [ ] PR description is clear
- [ ] Related issue is linked
- [ ] No unnecessary files committed

---

## Documentation Updates

When submitting code changes, also update docs:

**API Changes:**
- Update [API-Reference.md](API-Reference)
- Add examples to docstrings
- Update Swagger in code

**Configuration Changes:**
- Update [Config-py.md](Config-py)
- Add to .env.example
- Document defaults

**Architecture Changes:**
- Update [Codebase-Architecture.md](Codebase-Architecture)
- Update design pattern docs if applicable
- Update [Diagrams.md](Diagrams) if flows change

---

## Release Process

**Version Format:** Semantic Versioning (MAJOR.MINOR.PATCH)

```bash
# Create release branch
git checkout -b release/1.2.0

# Update version numbers
# Edit: setup.py, package.json, version constants

# Commit version bump
git commit -m "chore(release): bump version to 1.2.0"

# Merge to main
git checkout main
git pull
git merge release/1.2.0 --no-ff

# Tag release
git tag -a v1.2.0 -m "Release version 1.2.0"

# Merge back to develop
git checkout develop
git merge release/1.2.0 --no-ff

# Cleanup
git branch -d release/1.2.0
```

---

## Getting Help

- **Questions:** Open GitHub Discussions
- **Issues:** Report bugs in Issues with reproduction steps
- **Chat:** Connect with maintainers in Discord/Slack
- **Docs:** Check [RAGdoll Wiki](Home) for comprehensive documentation

---

See [Development-Process.md](Development-Process) for local setup. See [Design-Patterns.md](Design-Patterns) for code patterns. See [Architecture.md](Architecture) for system design.
