# LLM Module (llm.py)

Detailed documentation of `src/llm.py`, which abstracts LLM provider interactions using the Strategy pattern. For high-level integration concepts, see [LLM Integration](LLM-Integration).

---

## Module Purpose

Provide a provider-agnostic interface to multiple LLM services:
- OpenAI (gpt-4o-mini, gpt-4, gpt-4o)
- Google Gemini (gemini-2.0-flash, gemini-1.5-pro)
- NTNU Idun (custom HTTP endpoint)
- Mock (testing + offline mode)

**Benefit:** Swap LLM providers at agent creation time without code changes.

---

## Interface (Protocol)

```python
class LLM:
    def generate(
        self,
        prompt: str,
        max_tokens: int = 2000,
        temperature: float = 0.7
    ) -> str:
        """
        Generate text completion.
        
        Args:
            prompt: Full system + user prompt
            max_tokens: Max tokens in response
            temperature: Sampling temperature (0.0-2.0)
                0.0 = deterministic
                0.7 = balanced
                1.0+ = more creative
        
        Returns:
            Generated text response
        
        Raises:
            LLMAPIError: Recoverable (auth, quota, model not found)
            LLMGenerationError: Unrecoverable (network, malformed response)
        """
```

---

## Error Hierarchy

```python
class LLMError(Exception):
    """Base exception"""

class LLMAPIError(LLMError):
    """Recoverable error from API"""
    http_code: int
    
    Examples:
    - 401 Unauthorized: Invalid API key
    - 403 Forbidden: API key lacks permission
    - 404 Not Found: Model doesn't exist
    - 429 Too Many Requests: Rate limit exceeded
    - 500+ Server Error: API temporary outage

class LLMGenerationError(LLMError):
    """Unrecoverable error during generation"""
    
    Examples:
    - Network timeout (no recovery)
    - Malformed API response (parsing failed)
    - Local model crashed
```

**Usage:**
```python
try:
    response = llm.generate(prompt)
except LLMAPIError as e:
    if e.http_code == 429:
        # Retry after backoff
        time.sleep(10)
        response = llm.generate(prompt)
    elif e.http_code in [401, 403]:
        # Auth failure - notify user
        logger.error(f"LLM auth failed: {e}")
    else:
        # Other API error - retry or fail
        raise
except LLMGenerationError as e:
    # Unrecoverable - fail immediately
    logger.error(f"LLM generation failed: {e}")
    raise
```

---

## Implementation: OpenAI

### Class

```python
class OpenAILLM(LLM):
    def __init__(self, model: str, api_key: str):
        self.model = model
        self.api_key = api_key
        self.client = OpenAI(api_key=api_key)
```

### Configuration

**Environment Variables:**
```
GPT_MODEL = "gpt-4o-mini"           # Default model
OPENAI_API_KEY = "sk-..."           # Secret key (required)
LLM_TEMPERATURE = 0.7               # Sampling temperature
LLM_MAX_TOKENS = 2000               # Max response length
```

### Supported Models

| Model | Cost | Context | Use Case |
|-------|------|---------|----------|
| `gpt-4o-mini` | $0.15/1M | 128K | **Default** (fast, cheap) |
| `gpt-4o` | $5.00/1M | 128K | Production (high quality) |
| `gpt-4-turbo` | $10.00/1M | 128K | Specialized tasks |
| `gpt-4` | $30.00/1M | 8K | Legacy (expensive) |
| `gpt-3.5-turbo` | $0.50/1M | 16K | Budget option |

**Pricing:** Cost per 1 million input + output tokens (combined)

### Key Methods

```python
def generate(
    self,
    prompt: str,
    max_tokens: int = 2000,
    temperature: float = 0.7
) -> str:
    """Generate response via OpenAI API."""
    
    response = self.client.chat.completions.create(
        model=self.model,
        messages=[{"role": "user", "content": prompt}],
        max_tokens=max_tokens,
        temperature=temperature
    )
    
    return response.choices[0].message.content
```

### Error Handling

**HTTP Status Codes:**

| Code | Exception | Recovery |
|------|-----------|----------|
| 401 | LLMAPIError | Check API key (set OPENAI_API_KEY) |
| 403 | LLMAPIError | Check API key permissions |
| 404 | LLMAPIError | Model doesn't exist (typo in GPT_MODEL?) |
| 429 | LLMAPIError | Rate limited (retry after 10-60s) |
| 500-599 | LLMAPIError | API outage (retry or fail over) |
| Network | LLMGenerationError | No recovery |

---

## Implementation: Google Gemini

### Class

```python
class GeminiLLM(LLM):
    def __init__(self, model: str, api_key: str):
        self.model = model
        self.api_key = api_key
        # Note: Gemini uses REST API, not Python client
```

### Configuration

**Environment Variables:**
```
GEMINI_MODEL = "gemini-2.0-flash"   # Default model
GEMINI_API_KEY = "..."              # Secret key (required)
```

### Supported Models

| Model | Cost | Context | Use Case |
|-------|------|---------|----------|
| `gemini-2.0-flash` | $0.075/1M | 1M | **Default** (long context) |
| `gemini-1.5-pro` | $1.50/1M | 1M | High quality |
| `gemini-1.5-flash` | $0.075/1M | 1M | Fast + cheap |

**Pricing:** Input tokens cost ~5x less than output tokens

### Key Methods

```python
def generate(
    self,
    prompt: str,
    max_tokens: int = 2000,
    temperature: float = 0.7
) -> str:
    """Generate response via Gemini REST API."""
    
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{self.model}:generateContent"
    
    payload = {
        "contents": [{"parts": [{"text": prompt}]}],
        "generationConfig": {
            "maxOutputTokens": max_tokens,
            "temperature": temperature
        }
    }
    
    response = requests.post(
        url,
        json=payload,
        params={"key": self.api_key}
    )
    
    data = response.json()
    return data["candidates"][0]["content"]["parts"][0]["text"]
```

### Error Handling

**Common Errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| 401 Unauthenticated | Bad API key | Check GEMINI_API_KEY |
| 403 Permission denied | API key lacks permission | Enable Generative AI API in GCP |
| 404 Not found | Model doesn't exist | Check GEMINI_MODEL spelling |
| 429 Resource exhausted | Quota exceeded | Wait or upgrade plan |
| 500 Internal error | API failure | Retry or fallback |

---

## Implementation: NTNU Idun

### Class

```python
class IdunLLM(LLM):
    def __init__(self, model: str, api_key: str, base_url: str):
        self.model = model
        self.api_key = api_key
        self.base_url = base_url  # Custom HTTP endpoint
```

### Configuration

**Environment Variables:**
```
IDUN_MODEL = "custom-model"         # Model name
IDUN_API_KEY = "..."                # Authentication token
IDUN_BASE_URL = "https://idun.example.com"  # Endpoint
```

### Integration

**Idun vs OpenAI:**
- Custom HTTP endpoint (not OpenAI API)
- Returns streaming or batch responses
- May have different error codes/formats

**Endpoint Specification:**
- Method: `POST {IDUN_BASE_URL}/generate`
- Headers: `Authorization: Bearer {IDUN_API_KEY}`
- Body:
  ```json
  {
    "model": "custom-model",
    "prompt": "Your prompt here",
    "max_tokens": 2000,
    "temperature": 0.7
  }
  ```
- Response:
  ```json
  {
    "generated_text": "Response here"
  }
  ```

---

## Implementation: Mock

### Class

```python
class MockLLM(LLM):
    def __init__(self, model: str = "mock", api_key: str = "mock"):
        self.model = model
        self.responses = {}  # Predefined responses for testing
```

### Purpose

- Testing without external API calls
- Offline development
- CI/CD pipelines
- Deterministic responses

### Usage

```python
# In tests
mock_llm = MockLLM()
mock_llm.responses = {
    "What is the laser weapon?": "Mock response about laser weapon"
}

response = mock_llm.generate("What is the laser weapon?")
# Returns: "Mock response about laser weapon"
```

### No Errors

Mock LLM never raises exceptions (testing friendly)

---

## Factory Function

### create_llm()

```python
def create_llm(provider: str, model: str, api_key: str) -> LLM:
    """
    Factory function to instantiate LLM by provider.
    
    Args:
        provider: "openai" | "gemini" | "idun" | "mock"
        model: Model name or identifier
        api_key: Authentication credential
    
    Returns:
        LLM instance
    
    Raises:
        ValueError: Unknown provider
        LLMAPIError: Provider init fails (bad key, etc)
    
    Example:
        llm = create_llm("openai", "gpt-4o-mini", "sk-...")
        response = llm.generate("Hello")
    """
    
    if provider == "openai":
        return OpenAILLM(model, api_key)
    elif provider == "gemini":
        return GeminiLLM(model, api_key)
    elif provider == "idun":
        return IdunLLM(model, api_key, os.getenv("IDUN_BASE_URL"))
    elif provider == "mock":
        return MockLLM(model, api_key)
    else:
        raise ValueError(f"Unknown LLM provider: {provider}")
```

### Usage in Pipeline

```python
# In pipeline.py
llm = create_llm(
    provider=agent.llm_provider,
    model=agent.llm_model,
    api_key=agent.llm_api_key_decrypted
)

response = llm.generate(
    prompt=full_prompt,
    max_tokens=agent.llm_max_tokens,
    temperature=agent.llm_temperature
)
```

---

## Model Listing Functions

### list_openai_models()

```python
def list_openai_models(api_key: str) -> list[Model]:
    """
    Fetch available OpenAI models via API.
    
    Returns:
        List of Model(id, label, cost_per_1m_tokens, context_window)
    """
    # Calls OpenAI models API
    # Returns: [Model(id="gpt-4o-mini", ...), ...]
```

### list_gemini_models()

```python
def list_gemini_models(api_key: str) -> list[Model]:
    """Fetch available Gemini models via API."""
    # Calls Gemini API
```

### Integration

Used by `/api/providers/llm` endpoint to populate frontend dropdowns

---

## Performance Tuning

**Temperature (Sampling):**
```
0.0  = Deterministic (always same output)
0.5  = Balanced (some variance)
0.7  = Default (creativity + consistency)
1.5+ = Very creative (may be off-topic)
```

**Max Tokens:**
```
256   = Short answers (summaries)
2000  = Default (chat responses)
4096+ = Long-form (essays, code)
```

**Cost Reduction:**
```
✓ Use cheaper model (gpt-4o-mini vs gpt-4)
✓ Lower max_tokens (reduce output)
✓ Use Gemini (cheaper than OpenAI)
✓ Batch requests (fewer API calls)
```

---

## Debugging & Logging

**Environment Variable:**
```
DEBUG = "true"  # Enable verbose logging
```

**Log Output:**
```
[INFO] LLM request: provider=openai, model=gpt-4o-mini, tokens=234
[DEBUG] Prompt length: 1200 chars
[DEBUG] Response: "The laser weapon..."
[DEBUG] Duration: 1.2s
```

**Common Issues:**

| Issue | Cause | Fix |
|-------|-------|-----|
| 401 Unauthorized | Invalid API key | Verify API key in env |
| Model not found | Typo in model name | Check supported models |
| Timeout (>30s) | Slow API or network | Increase timeout, use faster model |
| Quota exceeded | Too many requests | Implement rate limiting, upgrade plan |
| Hallucination | Model generating false info | Lower temperature, improve prompt |

---

## Integration with Pipeline

See [Pipeline.md](Pipeline) for full chat orchestration (steps 1, 5, 6 use llm.py)

**Summary:**
- Step 1: Generate retrieval query (LLM reformulation)
- Step 5: Generate response (main LLM call)
- Step 6: Parse function calls from response

---

See [LLM-Integration.md](LLM-Integration) for architecture overview. See [Config-py.md](Config-py) for LLM configuration variables.