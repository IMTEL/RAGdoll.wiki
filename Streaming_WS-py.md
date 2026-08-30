# WebSocket Streaming Prototype (streaming_ws.py)

`src/streaming_ws.py` contains an experimental WebSocket implementation for raw PCM audio, partial transcription, and token streaming. It is **not registered by `src/main.py`**, so a standard RAGdoll deployment does not expose a WebSocket endpoint. The supported chat interface is HTTP; see [API-Reference](API-Reference).

---

## Current Prototype Interface

The prototype defines `@router.websocket("/ws/chat")`. To make it available, an application owner must explicitly import `streaming_ws.router` and call `app.include_router(...)` in `src/main.py`, then test the integration and authentication behavior before deployment.

**Client to server:**

- Binary frames: 16 kHz, 16-bit little-endian mono PCM audio.
- `{"type":"command","data":"<serialized Command>"}`: stores command data for the current turn.
- `{"type":"silence"}`: finalizes transcription and begins response generation when command data is present.

**Server to client:**

- `transcript_partial`
- `transcript_final`
- `llm_token`
- `error`

The module does not provide upload-progress streaming, agent-specific `/ws/chat/{agent_id}` routes, base64 audio frames, or the `context`/`response_end` events described in older examples below.

## Historical Examples (Not Current API)

## WebSocket Connection

The following examples are retained as design material only. Do not use their route paths or event payloads to implement a client.

### Establishing Connection

```python
from fastapi import FastAPI, WebSocket

app = FastAPI()

@app.websocket("/ws/chat/{agent_id}")
async def websocket_chat_endpoint(websocket: WebSocket, agent_id: str):
    """
    WebSocket endpoint for streaming chat responses.
    
    Args:
        websocket: FastAPI WebSocket connection object
        agent_id: Agent UUID for routing
    
    Raises:
        WebSocketDisconnect: Client disconnected
    """
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_text()
            # Process data
            response = await process_and_stream(data, agent_id)
            await websocket.send_text(response)
    except WebSocketDisconnect:
        logger.info(f"Client disconnected: {agent_id}")
    finally:
        await websocket.close()
```

### Client Connection (JavaScript)

```javascript
const ws = new WebSocket('ws://localhost:8000/ws/chat/agent-123');

ws.onopen = () => {
    console.log('Connected');
};

ws.onmessage = (event) => {
    console.log('Received:', event.data);
};

ws.onerror = (error) => {
    console.error('WebSocket error:', error);
};

ws.onclose = () => {
    console.log('Disconnected');
};

// Send message
ws.send(JSON.stringify({
    user_query: "What is the laser weapon?",
    role_id: "role-123"
}));
```

---

## Message Protocol

### Chat Streaming (LLM Response)

**Client → Server:**
```json
{
    "type": "chat",
    "user_query": "What is the laser weapon?",
    "role_id": "engineer-role",
    "agent_id": "agent-123",
    "access_key": "key-xyz"
}
```

**Server → Client (multiple messages, streamed):**
```json
{"type": "context", "documents": [{"id": "doc-1", "text": "Laser systems..."}]}
{"type": "response", "token": "The"}
{"type": "response", "token": " laser"}
{"type": "response", "token": " weapon"}
{"type": "response", "token": " is"}
...
{"type": "response_end", "total_tokens": 150, "stop_reason": "stop"}
{"type": "metadata", "latency_ms": 2300, "model_used": "gpt-4o-mini"}
```

### Transcription Streaming (Audio → Text)

**Client → Server (multiple chunks):**
```json
{"type": "transcribe_start", "agent_id": "agent-123"}
{"type": "audio_chunk", "data": "base64_encoded_audio_bytes"}
{"type": "audio_chunk", "data": "base64_encoded_audio_bytes"}
{"type": "transcribe_end"}
```

**Server → Client (partial transcription):**
```json
{"type": "transcribing", "status": "processing"}
{"type": "transcription", "text": "What is the", "is_partial": true}
{"type": "transcription", "text": "What is the laser weapon?", "is_partial": false}
{"type": "transcription_end", "total_duration_s": 3.5, "model": "whisper-base"}
```

### Progress Streaming (Upload Status)

**Client → Server:**
```json
{"type": "upload_progress_subscribe", "document_id": "doc-456"}
```

**Server → Client (periodic updates):**
```json
{"type": "progress", "bytes_processed": 5242880, "total_bytes": 52428800, "percentage": 10}
{"type": "progress", "bytes_processed": 26214400, "total_bytes": 52428800, "percentage": 50}
{"type": "progress", "bytes_processed": 52428800, "total_bytes": 52428800, "percentage": 100}
{"type": "progress_end", "status": "success", "chunks": 42, "embeddings_created": 42}
```

### Error Messages

**Server → Client (on any error):**
```json
{
    "type": "error",
    "error_code": "AUTH_FAILED",
    "message": "Invalid access key",
    "details": {"field": "access_key", "reason": "not_found"}
}
```

---

## Server-Side Implementation

### Basic Handler

```python
from fastapi import WebSocket, WebSocketDisconnect
from src.config import settings
from src.pipeline import pipeline
import json
import asyncio

@app.websocket("/ws/chat/{agent_id}")
async def websocket_handler(websocket: WebSocket, agent_id: str):
    await websocket.accept()
    
    try:
        while True:
            # Receive message from client
            message = await websocket.receive_text()
            data = json.loads(message)
            
            # Validate auth
            if not validate_access(data.get("access_key"), agent_id):
                await websocket.send_json({
                    "type": "error",
                    "error_code": "AUTH_FAILED",
                    "message": "Invalid credentials"
                })
                break
            
            # Stream response
            async for token in pipeline.generate_streaming(data["user_query"]):
                await websocket.send_json({
                    "type": "response",
                    "token": token
                })
            
            # Send completion
            await websocket.send_json({
                "type": "response_end",
                "stop_reason": "stop"
            })
    
    except WebSocketDisconnect:
        logger.info(f"WebSocket disconnected: {agent_id}")
    except Exception as e:
        logger.error(f"WebSocket error: {e}")
        await websocket.send_json({
            "type": "error",
            "error_code": "INTERNAL_ERROR",
            "message": str(e)
        })
    finally:
        await websocket.close()
```

### Streaming Implementation

```python
from typing import AsyncGenerator

async def generate_streaming(
    prompt: str,
    max_tokens: int = 2000,
    temperature: float = 0.7
) -> AsyncGenerator[str, None]:
    """
    Stream LLM response token-by-token.
    
    Args:
        prompt: Full prompt (system + context + user)
        max_tokens: Max output tokens
        temperature: Sampling temperature
    
    Yields:
        Individual tokens as they arrive
    """
    
    llm = create_llm(provider="openai", model="gpt-4o-mini")
    
    # Use streaming API
    response = llm.client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        stream=True,
        max_tokens=max_tokens,
        temperature=temperature
    )
    
    for chunk in response:
        if chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content
```

### Transcription Streaming

```python
from src.transcribe import transcribe_audio_streaming

@app.websocket("/ws/transcribe/{agent_id}")
async def websocket_transcribe(websocket: WebSocket, agent_id: str):
    await websocket.accept()
    
    audio_buffer = []
    try:
        while True:
            message = await websocket.receive_text()
            data = json.loads(message)
            
            if data["type"] == "transcribe_start":
                audio_buffer = []
            
            elif data["type"] == "audio_chunk":
                # Collect audio chunks
                import base64
                audio_data = base64.b64decode(data["data"])
                audio_buffer.append(audio_data)
                
                # Notify client we're receiving
                await websocket.send_json({
                    "type": "transcribing",
                    "status": "receiving",
                    "chunks_received": len(audio_buffer)
                })
            
            elif data["type"] == "transcribe_end":
                # Combine audio chunks and transcribe
                combined_audio = b''.join(audio_buffer)
                
                await websocket.send_json({
                    "type": "transcribing",
                    "status": "processing"
                })
                
                # Stream transcription
                async for partial_text in transcribe_audio_streaming(combined_audio):
                    await websocket.send_json({
                        "type": "transcription",
                        "text": partial_text,
                        "is_partial": True
                    })
                
                # Send final result
                final_text = await transcribe_audio(combined_audio)
                await websocket.send_json({
                    "type": "transcription",
                    "text": final_text,
                    "is_partial": False
                })
                
                # Clear buffer
                audio_buffer = []
    
    except WebSocketDisconnect:
        logger.info(f"Transcribe WebSocket disconnected: {agent_id}")
    finally:
        await websocket.close()
```

---

## Performance Characteristics

### Latency

| Operation | Latency | Notes |
|-----------|---------|-------|
| Connection setup | ~50ms | Initial handshake |
| First token | ~500-1500ms | LLM cold start |
| Token streaming | ~50-100ms | Per token delivery |
| Transcription start | ~200ms | Audio setup |
| Transcription end | ~3-5s | Whisper processing |

### Memory Usage

```
Per connection:
- Message buffer: ~100 KB
- Audio buffer (transcribe): ~10 MB (for 30s @ 16kHz stereo)
- Concurrent connections limit: ~1000 (depends on host RAM)
```

### Throughput

```
Typical:
- 20 tokens/second streaming
- 100 concurrent connections
- 2000 messages/second aggregate
```

---

## Error Handling

### Connection Errors

```python
try:
    await websocket.accept()
except Exception as e:
    # Connection accept failed (usually port already in use)
    logger.error(f"WebSocket accept failed: {e}")

try:
    message = await websocket.receive_text()
except WebSocketDisconnect:
    # Client disconnected gracefully
    logger.info("Client disconnect")
except Exception as e:
    # Network error
    logger.error(f"Receive error: {e}")
```

### Message Validation

```python
try:
    data = json.loads(message)
except json.JSONDecodeError:
    await websocket.send_json({
        "type": "error",
        "error_code": "INVALID_JSON",
        "message": "Message must be valid JSON"
    })
    return

if "type" not in data:
    await websocket.send_json({
        "type": "error",
        "error_code": "MISSING_FIELD",
        "message": "Message must have 'type' field"
    })
    return
```

### Timeout Handling

```python
import asyncio

try:
    message = await asyncio.wait_for(
        websocket.receive_text(),
        timeout=30.0  # 30 second timeout
    )
except asyncio.TimeoutError:
    await websocket.send_json({
        "type": "error",
        "error_code": "TIMEOUT",
        "message": "No message received for 30 seconds"
    })
    await websocket.close()
```

---

## Client Examples

### JavaScript/Browser

```javascript
class ChatWebSocket {
    constructor(agentId, accessKey) {
        this.agentId = agentId;
        this.accessKey = accessKey;
        this.ws = null;
        this.responses = [];
    }

    connect() {
        return new Promise((resolve, reject) => {
            this.ws = new WebSocket(`ws://localhost:8000/ws/chat/${this.agentId}`);
            this.ws.onopen = resolve;
            this.ws.onerror = reject;
        });
    }

    async sendQuery(userQuery, roleId) {
        return new Promise((resolve, reject) => {
            let fullResponse = "";

            this.ws.onmessage = (event) => {
                const data = JSON.parse(event.data);

                if (data.type === "response") {
                    fullResponse += data.token;
                    console.log("Token:", data.token);
                } else if (data.type === "response_end") {
                    resolve(fullResponse);
                } else if (data.type === "error") {
                    reject(new Error(data.message));
                }
            };

            this.ws.send(JSON.stringify({
                type: "chat",
                user_query: userQuery,
                role_id: roleId,
                access_key: this.accessKey
            }));
        });
    }

    disconnect() {
        if (this.ws) {
            this.ws.close();
        }
    }
}

// Usage
const chat = new ChatWebSocket("agent-123", "key-xyz");
await chat.connect();
const response = await chat.sendQuery("What is the laser weapon?", "role-123");
console.log("Response:", response);
chat.disconnect();
```

### Python/AsyncIO

```python
import asyncio
import websockets
import json

async def chat_streaming():
    uri = "ws://localhost:8000/ws/chat/agent-123"
    
    async with websockets.connect(uri) as websocket:
        # Send query
        await websocket.send(json.dumps({
            "type": "chat",
            "user_query": "What is the laser weapon?",
            "role_id": "role-123",
            "access_key": "key-xyz"
        }))
        
        # Receive streaming response
        async for message in websocket:
            data = json.loads(message)
            if data["type"] == "response":
                print(data["token"], end="", flush=True)
            elif data["type"] == "response_end":
                print("\n[Done]")
                break
            elif data["type"] == "error":
                print(f"Error: {data['message']}")
                break

asyncio.run(chat_streaming())
```

---

## Debugging WebSocket Connections

### Enable Verbose Logging

```python
import logging

# Set environment variable
os.environ["LOG_LEVEL"] = "DEBUG"

# Or in code
logging.getLogger("src.streaming_ws").setLevel(logging.DEBUG)
```

### WebSocket Inspector

**In Browser DevTools:**
1. Open DevTools → Network tab
2. Filter by WS (WebSocket)
3. Click on connection to see frames
4. View sent/received messages in real-time

### Testing with wscat

```bash
# Install globally
npm install -g wscat

# Connect to endpoint
wscat -c ws://localhost:8000/ws/chat/agent-123

# Send message (in wscat)
> {"type": "chat", "user_query": "Hello"}

# Receive response
< {"type": "response", "token": "Hi"}
```

---

## Security Considerations

### Authentication

```python
# Validate access key before accepting WebSocket
async def websocket_handler(websocket: WebSocket, agent_id: str):
    message = await websocket.receive_text()
    data = json.loads(message)
    
    access_key = data.get("access_key")
    if not is_valid_access_key(access_key, agent_id):
        await websocket.send_json({
            "type": "error",
            "error_code": "UNAUTHORIZED",
            "message": "Invalid access key"
        })
        await websocket.close(code=1008)  # Policy violation
        return
    
    await websocket.accept()
```

### SSL/TLS

```
Production:
- Use wss:// (WebSocket Secure) instead of ws://
- Requires valid SSL certificate
- Nginx config:
    location /ws/ {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Real-IP $remote_addr;
    }
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Connection refused | Server not running | Start FastAPI server |
| CORS error | Frontend not allowed | Add frontend URL to CORS config |
| Timeout after 30s | No message from client | Implement heartbeat/ping-pong |
| Memory leak | Connections not closed | Ensure `finally: await websocket.close()` |
| "Handshake error" | Invalid WebSocket upgrade | Check Nginx proxy config for upgrade headers |

---

See [Streaming_WS-py.md](Streaming_WS-py) for module details. See [Transcription-Service.md](Transcription-Service) for transcription streaming. See [API-Reference.md](API-Reference) for WebSocket endpoints.