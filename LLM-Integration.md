# LLM Integration

The `src/llm.py` module provides a unified interface for integrating multiple Large Language Model (LLM) providers. This allows RAGdoll to support OpenAI, Google Gemini, NTNU Idun, and mock providers with consistent error handling and provider-agnostic APIs.

## Architecture

**Provider Abstraction Pattern:**

```
LLM (Protocol Interface)
  ├─ OpenAILLM (Chat Completions API)
  ├─ GeminiLLM (Google Generative AI)
  ├─ IdunLLM (Custom REST endpoint)
  └─ MockLLM (Testing/development)
```

Each provider implements the `LLM` protocol:

```python
class LLM(Protocol):
    def generate(
        self,
        prompt: str,
        max_tokens: int | None = None,
        temperature: float | None = None,
    ) -> str:
        """Send prompt to LLM and return generated response."""
```

All providers:
- Accept a unified prompt, max_tokens, and temperature
- Return plain text string response
- Raise standardized `LLMAPIError` or `LLMGenerationError`
- Load configuration from `src/config.py`

---

## Providers

### 1. OpenAI (Chat Completions)

**Location:** `OpenAILLM` class in `src/llm.py`

**Configuration:**
```python
config.GPT_MODEL = "gpt-4o-mini"  # Configurable model
config.OPENAI_API_KEY = "sk-..."  # API key
config.GPT_TEMPERATURE = 0.7      # Model temperature
config.GPT_MAX_TOKENS = 2000      # Max output tokens
```

**Supported Models:**
- `gpt-4` - Most capable (high cost)
- `gpt-4-turbo` - Faster than GPT-4
- `gpt-4o` - Latest multimodal
- `gpt-4o-mini` - **Default** (low cost, efficient)
- `gpt-3.5-turbo` - Legacy, low cost

**Implementation Details:**

```python
class OpenAILLM(LLM):
    def __init__(self, model: str | None = None, api_key: str | None = None):
        self.client = OpenAI(api_key=api_key)
        self.model = model or config.GPT_MODEL
        
    def generate(prompt, max_tokens, temperature) -> str:
        # Uses Chat Completions API
        # Adds system prompt: "You are a helpful assistant."
        # Returns first choice's message content
```

**Error Handling:**

| Error | HTTP Code | Cause |
|-------|-----------|-------|
| `AuthenticationError` | 401 | Invalid API key |
| `PermissionDeniedError` | 403 | Key lacks permissions |
| `RateLimitError` | 429 | Rate limit exceeded |
| `NotFoundError` | 404 | Model doesn't exist |
| `insufficient_tokens` | 402 | Insufficient credits |

**Pricing Example (gpt-4o-mini):**
- Input: $0.00015 per 1K tokens
- Output: $0.0006 per 1K tokens
- For 100-token prompt → 200-token response: ~$0.00012 per call

---

### 2. Google Gemini

**Location:** `GeminiLLM` class in `src/llm.py`

**Configuration:**
```python
config.GEMINI_MODEL = "gemini-2.0-flash-lite"  # Configurable
config.GEMINI_API_KEY = "..."                  # API key
```

**Supported Models:**
- `gemini-2.0-flash-lite` - **Default** (fastest)
- `gemini-2.0-flash` - Balanced
- `gemini-1.5-pro` - Most powerful
- `gemini-pro` - Legacy
- `gemini-pro-vision` - Vision capable

**Implementation Details:**

```python
class GeminiLLM(LLM):
    def __init__(self, model: str | None = None, api_key: str | None = None):
        genai.configure(api_key=api_key)
        self.client = genai.GenerativeModel(model)
        
    def generate(prompt, max_tokens, temperature) -> str:
        # Uses generate_content API
        # Configures: max_output_tokens, temperature
        # Returns text property from response
```

**Error Handling:**

| Error Pattern | HTTP Code | Cause |
|---------------|-----------|-------|
| "api_key" or "authentication" | 401 | Invalid API key |
| "quota" or "rate_limit" or "resource_exhausted" | 429 | Rate limit/quota exceeded |
| "not_found" or "invalid_model" | 404 | Model not found |
| "insufficient" or "billing" | 402 | Insufficient credits |

**Pricing:**
- Free tier available (limited)
- Paid tier: $0.075/1M input tokens, $0.30/1M output tokens (as of last config)
- Usually cheaper than OpenAI for equivalent quality

---

### 3. NTNU Idun

**Location:** `IdunLLM` class in `src/llm.py`

**Configuration:**
```python
config.IDUN_MODEL = "openai/gpt-oss-120b"      # Model identifier
config.IDUN_API_URL = "https://idun-llm.hpc.ntnu.no/api/chat/completions"
config.IDUN_API_KEY = "..."                    # Authentication token
```

**Supported Models:**
- `openai/gpt-oss-120b` - **Default** (Open-source, large)
- `meta-llama/Llama-2-70b-chat-hf` - Meta Llama 2
- `microsoft/phi-2` - Lightweight
- Other NTNU-hosted models (see NTNU Idun docs)

**Implementation Details:**

```python
class IdunLLM(LLM):
    def __init__(self, model: str | None = None, api_key: str | None = None):
        self.model = model or config.IDUN_MODEL
        self.url = config.IDUN_API_URL
        self.token = api_key  # Bearer token
        
    def generate(prompt, max_tokens, temperature) -> str:
        # POST to IDUN_API_URL
        # Headers: Authorization Bearer token
        # Body: {model, messages: [{role: "user", content: prompt}], temperature, max_tokens}
        # Returns response.json()["choices"][0]["message"]["content"]
```

**Error Handling:**

| HTTP Code | Cause |
|-----------|-------|
| 401 or 403 | Authentication failed |
| 429 | Rate limit exceeded |
| 404 | Model not available |
| 402 | Insufficient quota/tokens |
| Other | Generation error |

**Advantages:**
- Free/subsidized for NTNU students and faculty
- No external API quota concerns
- Open-source model (gpt-oss-120b)
- Privacy: Data stays on NTNU servers

---

### 4. Mock Provider (Testing)

**Location:** `MockLLM` class in `src/llm.py`

**Purpose:** Development and testing without API calls

```python
class MockLLM(LLM):
    def generate(prompt, max_tokens, temperature) -> str:
        return f"Mocked response for prompt: {prompt}"
```

**Automatically Used When:**
- `RUNNING_TESTS=true` (pytest sets this)
- `MODEL=mock` in configuration
- For test suites that mock LLM responses

---

## Provider Selection & Factory

The system dynamically selects providers based on configuration:

```python
# In main.py or request handlers:
from src.llm import get_llm_instance

config = Config()
llm = get_llm_instance(
    provider=config.MODEL,      # "openai" | "gemini" | "idun" | "mock"
    model=config.GPT_MODEL,     # Provider-specific model name
    api_key=user_provided_key   # Can override config key
)

response = llm.generate(
    prompt="What is the capital of France?",
    max_tokens=100,
    temperature=0.7
)
```

---

## Error Handling

### Custom Error Classes

**LLMAPIError** - Recoverable API errors
```python
class LLMAPIError(Exception):
    def __init__(self, provider: str, model: str, error_type: str, message: str, http_code: int):
        # error_type: "authentication" | "quota" | "model_not_found" | "insufficient_tokens" | ...
        # http_code: 401 | 402 | 403 | 404 | 429 | ...
```

**LLMGenerationError** - Unrecoverable generation errors
```python
class LLMGenerationError(Exception):
    def __init__(self, provider: str, model: str, message: str):
        # Errors in response format, network, JSON parsing, etc.
```

### Error Response Format

All LLM errors propagate as HTTP responses to client:

```python
# In routes/chat.py
try:
    response = llm.generate(prompt)
except LLMAPIError as e:
    return JSONResponse(
        status_code=e.http_code,  # 401, 402, 403, 404, 429
        content={"detail": str(e)}
    )
except LLMGenerationError as e:
    return JSONResponse(
        status_code=500,
        content={"detail": "LLM generation failed"}
    )
```

### Client Error Codes

| HTTP | Meaning | Recovery |
|------|---------|----------|
| 401 | Invalid API key | Refresh token, check config |
| 402 | Insufficient quota | Recharge credits, upgrade plan |
| 403 | Insufficient permissions | Check API key role/scope |
| 404 | Model not found | Verify model name, update config |
| 429 | Rate limit exceeded | Retry with exponential backoff |
| 500 | Generation error | Retry, check logs |
| 503 | Service unavailable | Wait, try another provider |

---

## Integration with Pipeline

LLM is used in the [Chat Pipeline](Pipeline) as the final generation step:

```
User Query
    ↓
[Extract + Retrieve Context (RAG Service)]
    ↓
[Generate Retrieval Query (LLM)]
    ↓
[Rewrite Prompt with Context]
    ↓
[Send to LLM] ← This module
    ↓
LLM Response
```

**Code Path:**
1. `src/routes/chat.py` receives `/api/chat/ask` request
2. Calls `src/pipeline.py::run_pipeline(command, agent)`
3. Pipeline calls `get_llm_instance()` and `llm.generate()`
4. Response returned to client

---

## Model Listing & Discovery

The module can dynamically list available models from providers:

```python
# Get available OpenAI models
models = list_openai_models(api_key="sk-...")
# Returns: [Model(name="gpt-4", type="chat", context_window=8192), ...]

# Get available Gemini models
models = list_gemini_models(api_key="...")
# Returns: [Model(name="models/gemini-2.0-flash-lite", ...), ...]

# Get available Idun models
models = list_idun_models(api_key="...")
# Returns: [Model(name="openai/gpt-oss-120b", ...), ...]
```

Used by:
- RAGdollConfig UI to populate model dropdowns
- `/api/models?provider={provider}&api_key={key}` endpoint
- Validation that user-specified model exists

---

## Configuration Best Practices

### Development
```bash
MODEL=idun                    # Free NTNU provider
IDUN_API_KEY=<student_token>
GPT_TEMPERATURE=0.7           # Balanced creativity
GPT_MAX_TOKENS=500            # Shorter responses in dev
```

### Production (High Availability)
```bash
MODEL=openai                  # Reliable, high-quality
OPENAI_API_KEY=<production_key>
GPT_MODEL=gpt-4o-mini         # Cost-effective
GPT_TEMPERATURE=0.3           # More deterministic
GPT_MAX_TOKENS=2000           # Full responses
```

### Cost Optimization
```bash
MODEL=gemini                  # Cheapest for equivalent quality
GEMINI_API_KEY=<key>
GEMINI_MODEL=gemini-2.0-flash-lite  # Fastest + cheapest
```

---

## Troubleshooting

**Error: "AuthenticationError: API key is invalid"**
- Verify API key format (OpenAI: starts with `sk-`)
- Check key has correct permissions/scopes
- Regenerate key if old
- Ensure correct environment variable: `OPENAI_API_KEY` vs `GEMINI_API_KEY` vs `IDUN_API_KEY`

**Error: "RateLimitError: 429"**
- Built-in retry logic not helping?
- Implement exponential backoff in calling code
- Check rate limits for your API plan
- Consider caching responses or batching requests

**Error: "NotFoundError: 404 - Model not found"**
- Verify model name is correct (e.g., `gpt-4o-mini` not `gpt-4-mini`)
- Check model availability in your API tier
- Use `list_*_models()` function to discover available models
- Fallback to default model

**Error: "LLMGenerationError: HTTP 500"**
- Provider service may be having issues
- Check provider status page (OpenAI status, Google Cloud Console, NTNU Idun)
- Implement retry logic with exponential backoff
- Consider fallback to another provider

**Model generates low-quality responses**
- Increase `temperature` for more creativity (0.0 - 2.0)
- Increase `max_tokens` to allow longer responses
- Improve system prompt context (in agent configuration)
- Upgrade to better model (`gpt-4` instead of `gpt-4o-mini`)
- Ensure RAG context is relevant

---

See [Pipeline.md](Pipeline) for how LLM integrates with overall response generation flow. See [Config-py.md](Config-py) for environment variable configuration reference.
