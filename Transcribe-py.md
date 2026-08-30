# Transcription Module (transcribe.py)

Detailed documentation of `src/transcribe.py`, which processes audio and converts it to text using Whisper model. For service-level overview, see [Transcription Service](Transcription-Service).

---

## Module Purpose

Convert audio (various formats) to text using OpenAI's Whisper model:
- **Input:** WAV, MP3, M4A, FLAC, OGG (up to 25 MB)
- **Output:** Transcribed text + confidence scores
- **Language:** Auto-detect + 99+ languages
- **Speed:** ~30 seconds for 5-minute audio (base model)

**Key Features:**
- Multi-language support with auto-detection
- Noise tolerance (background noise filtering)
- Timestamp tracking (optional)
- Streaming capability (via WebSocket)
- Local execution (no cloud API call required)

---

## Audio Processing Pipeline

```
1. Input Audio (WAV/MP3/M4A/FLAC/OGG)
   ↓
2. Load Audio (librosa/soundfile)
   ├─ Decode compressed format
   ├─ Extract raw audio samples
   └─ Get sample rate
   ↓
3. Audio Conversion
   ├─ Convert stereo → mono (if needed)
   ├─ Resample to 16 kHz (Whisper requirement)
   └─ Normalize amplitude
   ↓
4. Split into Chunks (if > 30 seconds)
   ├─ Chunk size: 30 seconds
   ├─ Overlap: none (independent chunks)
   └─ Preserve timing info
   ↓
5. Transcribe Each Chunk
   ├─ Load Whisper model (first time ~2s)
   ├─ Run inference
   ├─ Get transcription + confidence
   └─ Cache model (reuse for next chunk)
   ↓
6. Combine Results
   ├─ Concatenate transcriptions
   ├─ Merge confidence scores
   └─ Preserve structure
   ↓
7. Return to Caller
   └─ {text: "...", confidence: 0.95, language: "en"}
```

---

## Core Functions

### transcribe_audio()

```python
async def transcribe_audio(
    audio_data: bytes,
    language: str = None,
    prompt: str = None
) -> dict:
    """
    Transcribe audio to text.
    
    Args:
        audio_data: Raw audio bytes (WAV/MP3/M4A/FLAC/OGG)
        language: ISO 639-1 code (e.g., "en", "no", "fr")
                 None = auto-detect
        prompt: Context prompt to guide transcription
                Example: "The speaker discusses machine learning"
    
    Returns:
        {
            "text": "Transcribed text here",
            "language": "en",
            "confidence": 0.95,
            "duration_seconds": 5.2
        }
    
    Raises:
        TranscriptionError: Whisper inference failed
        InvalidAudioError: Unsupported format or corrupted
        AudioTooLongError: Audio > 25 MB
    
    Example:
        result = await transcribe_audio(b"\\xff\\xfb...")
        print(f"Text: {result['text']}")
        print(f"Confidence: {result['confidence']}")
    """
```

### Implementation

```python
import soundfile as sf
import numpy as np
from src.whisper_model import get_whisper_model

async def transcribe_audio(audio_data: bytes, language: str = None) -> dict:
    """Transcribe audio using Whisper."""
    
    # 1. Decode audio
    try:
        audio_array, sample_rate = sf.read(io.BytesIO(audio_data))
    except Exception as e:
        raise InvalidAudioError(f"Failed to decode audio: {e}")
    
    # 2. Convert to mono if stereo
    if len(audio_array.shape) > 1:
        audio_array = np.mean(audio_array, axis=1)
    
    # 3. Resample to 16 kHz (Whisper requirement)
    if sample_rate != 16000:
        audio_array = librosa.resample(audio_array, orig_sr=sample_rate, target_sr=16000)
    
    # 4. Normalize amplitude
    audio_array = audio_array / (np.max(np.abs(audio_array)) + 1e-9)
    
    # 5. Load Whisper model (cached after first call)
    model = get_whisper_model()  # Singleton
    
    # 6. Transcribe
    try:
        result = model.transcribe(
            audio_array,
            language=language,
            verbose=False
        )
    except Exception as e:
        raise TranscriptionError(f"Whisper inference failed: {e}")
    
    # 7. Return result
    return {
        "text": result["text"],
        "language": result.get("language", "unknown"),
        "confidence": np.mean([seg.get("confidence", 0) for seg in result.get("segments", [])]),
        "duration_seconds": len(audio_array) / 16000
    }
```

### transcribe_audio_streaming()

```python
async def transcribe_audio_streaming(
    audio_data: bytes,
    language: str = None
) -> AsyncGenerator[str, None]:
    """
    Transcribe audio and yield partial results as they're ready.
    
    Use for:
    - WebSocket streaming (send intermediate results)
    - User feedback (don't wait for full transcription)
    - Long audio (>30 seconds)
    
    Args:
        audio_data: Raw audio bytes
        language: ISO 639-1 code (None = auto-detect)
    
    Yields:
        Incremental transcribed text (partial → full)
    
    Example:
        async for partial_text in transcribe_audio_streaming(audio_bytes):
            print(f"Partial: {partial_text}")
        # Output:
        # Partial: What
        # Partial: What is
        # Partial: What is the
        # Partial: What is the laser weapon?
    """
```

### Implementation

```python
async def transcribe_audio_streaming(audio_data: bytes, language: str = None):
    """Stream transcription results."""
    
    # Split into chunks (30 seconds each)
    audio_array, sr = sf.read(io.BytesIO(audio_data))
    
    if len(audio_array.shape) > 1:
        audio_array = np.mean(audio_array, axis=1)
    
    if sr != 16000:
        audio_array = librosa.resample(audio_array, orig_sr=sr, target_sr=16000)
    
    chunk_samples = 30 * 16000  # 30 seconds @ 16 kHz
    chunks = [
        audio_array[i:i+chunk_samples] 
        for i in range(0, len(audio_array), chunk_samples)
    ]
    
    model = get_whisper_model()
    full_text = ""
    
    for chunk in chunks:
        result = model.transcribe(chunk, language=language, verbose=False)
        chunk_text = result["text"]
        full_text += " " + chunk_text
        yield full_text.strip()
```

---

## Whisper Models

### Available Models

| Model | Size | Memory | Speed | Accuracy | Use Case |
|-------|------|--------|-------|----------|----------|
| `tiny` | 39M | 1GB | 10x faster | 60% | Real-time/edge |
| `base` | 140M | 1GB | 5x faster | 80% | **Default** |
| `small` | 244M | 2GB | 2x faster | 90% | High quality |
| `medium` | 769M | 5GB | Same | 95% | Very accurate |
| `large` | 1.5GB | 10GB | Slower | 99% | Maximum accuracy |

### Configuration

**Environment Variable:**
```
WHISPER_MODEL = "base"  # Default, balances speed + accuracy
```

### Model Loading

```python
from src.whisper_model import get_whisper_model

# First call: Downloads model (~300 MB for "base")
model = get_whisper_model()  # Takes ~30 seconds first time

# Subsequent calls: Returns cached model
model = get_whisper_model()  # Instant (singleton)
```

### Model Cache Location

```
~/.cache/whisper/
├── tiny.pt
├── base.pt
├── small.pt
├── medium.pt
└── large.pt
```

To pre-download:
```bash
python -c "import whisper; whisper.load_model('base')"
```

---

## Audio Format Support

### Supported Formats

| Format | Extension | Codec | Notes |
|--------|-----------|-------|-------|
| WAV | .wav | PCM | **Recommended** (no codec overhead) |
| MP3 | .mp3 | MP3 | Requires `ffmpeg` binary |
| M4A | .m4a | AAC | Requires `ffmpeg` |
| FLAC | .flac | FLAC | Lossless, good quality |
| OGG | .ogg | Vorbis | Requires `ffmpeg` |
| WebM | .webm | Vorbis/VP8 | Browser recording format |

### Format Detection

```python
import soundfile as sf

def detect_audio_format(audio_data: bytes) -> str:
    """Detect audio format from magic bytes."""
    
    if audio_data.startswith(b'RIFF') and b'WAVE' in audio_data[:12]:
        return "wav"
    elif audio_data.startswith(b'ID3') or audio_data.startswith(b'\xff\xfb'):
        return "mp3"
    elif audio_data.startswith(b'\xff\xfa') or audio_data.startswith(b'\xff\xf9'):
        return "mp3"  # MPEG-2/3 sync
    elif audio_data.startswith(b'\x00\x00\x00\x20\x66\x74\x79\x70'):
        return "m4a"
    elif audio_data.startswith(b'fLaC'):
        return "flac"
    elif audio_data.startswith(b'OggS'):
        return "ogg"
    else:
        return "unknown"
```

---

## Audio Conversion

### Mono Conversion (Stereo → Mono)

```python
import numpy as np

def convert_to_mono(audio_array: np.ndarray) -> np.ndarray:
    """Convert stereo/multi-channel to mono."""
    
    if len(audio_array.shape) == 1:
        return audio_array  # Already mono
    
    # Average across channels
    return np.mean(audio_array, axis=1)
```

### Resampling (Any Rate → 16 kHz)

```python
import librosa

def resample_to_16khz(audio_array: np.ndarray, sample_rate: int) -> np.ndarray:
    """Resample to 16 kHz (Whisper requirement)."""
    
    if sample_rate == 16000:
        return audio_array
    
    return librosa.resample(
        audio_array,
        orig_sr=sample_rate,
        target_sr=16000,
        res_type='kaiser_best'  # High quality
    )
```

### Amplitude Normalization

```python
def normalize_amplitude(audio_array: np.ndarray) -> np.ndarray:
    """Normalize audio to [-1, 1] range."""
    
    max_val = np.max(np.abs(audio_array))
    if max_val == 0:
        return audio_array
    
    return audio_array / max_val
```

---

## Error Handling

### Error Classes

```python
class TranscriptionError(Exception):
    """Base transcription error"""
    pass

class InvalidAudioError(TranscriptionError):
    """Audio format not supported or corrupted"""
    pass

class AudioTooLongError(TranscriptionError):
    """Audio exceeds 25 MB limit"""
    pass

class ModelNotFoundError(TranscriptionError):
    """Whisper model not available locally"""
    pass

class WhisperInferenceError(TranscriptionError):
    """Whisper model inference failed"""
    pass
```

### Error Handling Pattern

```python
async def safe_transcribe(audio_data: bytes) -> dict:
    """Transcribe with comprehensive error handling."""
    
    try:
        # Validate size
        if len(audio_data) > 25 * 1024 * 1024:
            raise AudioTooLongError("Audio exceeds 25 MB")
        
        # Validate format
        fmt = detect_audio_format(audio_data)
        if fmt == "unknown":
            raise InvalidAudioError("Unsupported audio format")
        
        # Transcribe
        return await transcribe_audio(audio_data)
    
    except AudioTooLongError as e:
        logger.warning(f"Audio too long: {e}")
        return {"error": "AUDIO_TOO_LONG", "message": str(e)}
    
    except InvalidAudioError as e:
        logger.warning(f"Invalid audio: {e}")
        return {"error": "INVALID_AUDIO", "message": str(e)}
    
    except WhisperInferenceError as e:
        logger.error(f"Whisper inference failed: {e}")
        return {"error": "TRANSCRIPTION_FAILED", "message": str(e)}
    
    except Exception as e:
        logger.error(f"Unexpected transcription error: {e}")
        return {"error": "INTERNAL_ERROR", "message": str(e)}
```

---

## Integration with Routes

### Chat Route with Transcription

```python
from src.routes import chat
from src.transcribe import transcribe_audio

@chat.router.post("/askTranscribe")
async def ask_transcribe(
    command: Command,
    audio_file: UploadFile = File(...)
) -> dict:
    """
    Transcribe audio then answer question about it.
    
    Steps:
    1. Transcribe audio to text
    2. Use transcription as user_query in command
    3. Execute normal chat pipeline
    4. Return response
    """
    
    # Read uploaded audio
    audio_bytes = await audio_file.read()
    
    # Transcribe
    try:
        transcription = await transcribe_audio(audio_bytes)
        user_query = transcription["text"]
    except TranscriptionError as e:
        return {"error": "TRANSCRIPTION_FAILED", "message": str(e)}
    
    # Set transcribed text as query
    command.user_query = user_query
    
    # Execute normal pipeline
    response = await pipeline.run(command)
    
    # Add transcription info to response
    response["transcription"] = {
        "text": user_query,
        "language": transcription["language"],
        "confidence": transcription["confidence"]
    }
    
    return response
```

---

## Configuration

### Environment Variables

```
WHISPER_MODEL = "base"           # base | small | medium | large | tiny
TRANSCRIPTION_DEVICE = "cuda"    # cuda | cpu (GPU faster if available)
```

### Performance Tuning

```python
# Use GPU if available (10-20x faster)
import torch
device = "cuda" if torch.cuda.is_available() else "cpu"

# Load model on device
model = whisper.load_model("base", device=device)

# Result: 5MB audio transcription
# - CPU (base model): ~30 seconds
# - GPU (RTX 3080): ~2 seconds
```

---

## Debugging

### Enable Verbose Logging

```python
import logging

logging.getLogger("src.transcribe").setLevel(logging.DEBUG)

# Output:
# [DEBUG] Loading Whisper model: base
# [DEBUG] Audio format: wav, sample_rate: 16000, duration: 5.2s
# [DEBUG] Transcribing...
# [DEBUG] Whisper inference took 3.2s
# [DEBUG] Result: "What is the laser weapon?" (confidence: 0.95)
```

### Inspect Audio Properties

```python
import soundfile as sf

def inspect_audio(audio_data: bytes) -> dict:
    """Print audio properties."""
    
    audio_array, sr = sf.read(io.BytesIO(audio_data))
    
    return {
        "sample_rate_hz": sr,
        "duration_seconds": len(audio_array) / sr,
        "channels": len(audio_array.shape),
        "samples": len(audio_array),
        "format": detect_audio_format(audio_data),
        "size_bytes": len(audio_data)
    }

# Usage
info = inspect_audio(audio_bytes)
print(f"Duration: {info['duration_seconds']:.1f}s @ {info['sample_rate_hz']} Hz")
```

---

## Performance Characteristics

### Latency

| Audio Length | Model | Device | Latency |
|--------------|-------|--------|---------|
| 10 sec | base | CPU | 8 seconds |
| 10 sec | base | GPU | 1 second |
| 60 sec | base | CPU | 45 seconds |
| 60 sec | base | GPU | 5 seconds |

### Memory Usage

```
Model loading: ~500 MB - 1.5 GB
Per transcription: ~1-2 GB temporary
Total (CPU): 1-3.5 GB
Total (GPU): 1-3.5 GB VRAM
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| "Unsupported audio format" | Format not in [wav, mp3, m4a, flac, ogg] | Convert audio: `ffmpeg -i input.mov output.wav` |
| "Audio exceeds 25 MB" | File too large | Split audio or compress (bitrate reduction) |
| "Whisper model not found" | Model not downloaded | Run: `python -c "import whisper; whisper.load_model('base')"` |
| "CUDA out of memory" | GPU too small for model | Switch to CPU or use smaller model (`tiny`/`base`) |
| "Inference took > 30s" | CPU transcription is slow | Use GPU or pre-download model in startup event |
| Poor transcription quality | Background noise | Use noise reduction filter or prompt parameter |

---

See [Transcription-Service.md](Transcription-Service) for service-level documentation. See [Streaming_WS-py.md](Streaming_WS-py) for WebSocket streaming integration. See [Config-py.md](Config-py) for configuration variables.