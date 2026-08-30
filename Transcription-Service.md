# Transcription Service

The transcription service (`src/transcribe.py`) integrates OpenAI's Whisper model to convert audio input (user speech) into text. This enables voice-based interactions in RAGdoll, allowing VR users to speak naturally instead of typing.

## Overview

**Key Features:**
- Multi-format audio support (WAV, MP3, FLAC, OGG, M4A, etc.)
- Automatic resampling to 16 kHz mono
- Speech-to-text (STT) with Whisper AI
- Optimized for real-time VR interactions
- Error handling for corrupted audio files

**Architecture:**
```
Audio Input (VR Client)
    ↓
Upload to /api/chat/transcribe endpoint
    ↓
[Audio Preprocessing]
    ├─ Decode audio file → PCM samples
    ├─ Convert to mono (downmix stereo)
    ├─ Resample to 16 kHz (from any sample rate)
    └─ Normalize to float32
    ↓
[Whisper Speech-to-Text]
    ├─ Load Whisper model (base, small, medium, large)
    ├─ Transcribe audio frames
    └─ Return text + confidence
    ↓
Response to Client
    {
      "text": "What does the laser weapon do?",
      "language": "en"
    }
```

---

## Audio Processing Pipeline

### 1. File Upload & Decoding

**Function:** `load_audio_from_upload(file) -> np.ndarray`

**Input:** FastAPI UploadFile object

**Supported Formats:**
- WAV (.wav) - PCM, IEEE float
- MP3 (.mp3)
- FLAC (.flac)
- OGG Vorbis (.ogg)
- MPEG-4 (.m4a)
- Any format supported by `libsndfile`

**Processing Steps:**

```python
# Read raw bytes from upload
raw: bytes = file.file.read()

# Decode using libsndfile (efficient C library)
with io.BytesIO(raw) as bio:
    audio, sr = sf.read(bio, dtype="float32")
    # audio: np.ndarray (float32, shape=(num_samples,) or (num_samples, channels))
    # sr: int (sample rate, e.g., 44100, 48000, 16000)
```

**Error Handling:**
- `SoundFileError` → "Invalid audio file format"
- Other exceptions → "Failed to process audio file"

### 2. Convert to Mono

**Purpose:** Whisper expects single-channel audio; VR input may be stereo.

**Code:**
```python
if audio.ndim > 1:  # Stereo or multi-channel
    audio = audio.mean(axis=1)  # Downmix: average all channels
    # Stereo [L, R] → Mono [L+R/2]
```

**Downmix Formula:** `mono = (left + right) / 2`

### 3. Resample to 16 kHz

**Target Sample Rate:** 16,000 Hz (industry standard for speech recognition)

**Why 16 kHz?**
- Sweet spot between quality and file size
- Nyquist frequency of 8 kHz covers human speech (85 Hz - 8 kHz)
- Whisper model input requirement

**Resampling Algorithm:** Polyphase resampling (scipy.signal.resample_poly)
- High quality (minimal artifacts)
- Fast (optimized integer ratios)
- Better than linear interpolation

**Code:**
```python
if sr != TARGET_SR:  # e.g., sr=48000, TARGET_SR=16000
    g = math.gcd(sr, TARGET_SR)
    audio = resample_poly(audio, TARGET_SR // g, sr // g).astype("float32")
```

---

## Whisper Model Integration

### Model Selection

**Available Models:**

| Model | Params | Speed | Accuracy | Memory | Use Case |
|-------|--------|-------|----------|--------|----------|
| tiny | 39M | 10x faster | 93% | 1 GB | Quick prototyping |
| base | 74M | 4x faster | 96% | 1 GB | **Default** - balanced |
| small | 244M | 2x faster | 98% | 2 GB | High accuracy needed |
| medium | 769M | 1x speed | 99% | 5 GB | Very high accuracy |
| large | 1.5B | 0.5x | 99%+ | 10 GB | Multilingual, best quality |

**Configuration:**
```python
# config.py
WHISPER_MODEL = "base"  # Options: tiny, base, small, medium, large
WHISPER_LANGUAGE = "en"  # Language code
WHISPER_MAX_FILE_SIZE_MB = 25  # Upload limit
```

### Loading & Caching

**Function:** `get_whisper_model()` in `src/whisper_model.py`

**Behavior:**
- Lazy loads on first call
- Caches in memory for subsequent calls
- Downloads from Hugging Face if not cached
- First load: ~1-5 seconds, subsequent: <1ms

### Transcription

**Function:** `whisper.transcribe(audio_array, language="en")`

**Response:**
```json
{
  "text": "What does the laser weapon do?",
  "language": "en",
  "segments": [
    {
      "start": 0.0,
      "end": 2.1,
      "text": " What does the laser weapon do?",
      "avg_logprob": -0.25
    }
  ]
}
```

---

## API Endpoint

### POST /api/chat/transcribe

**Purpose:** Convert speech audio to text

**Request:**
```
Content-Type: multipart/form-data
Body: file=<audio file>
```

**Response (200 OK):**
```json
{
  "text": "What does the laser weapon do?",
  "language": "en"
}
```

**Error Responses:**

| HTTP | Message |
|------|---------|
| 400 | "Invalid audio file format" |
| 413 | "File size exceeds limit" |
| 500 | "Transcription failed" |

### Example Requests

**cURL:**
```bash
curl -X POST http://localhost:8000/api/chat/transcribe \
  -F "file=@voice_message.wav"
```

**Python:**
```python
import requests

with open("voice_message.wav", "rb") as f:
    response = requests.post("http://localhost:8000/api/chat/transcribe", 
                            files={"file": f})
    print(response.json()["text"])
```

---

## Integration with Chat Pipeline

Typical flow:

```
User Records Speech → Upload to /api/chat/transcribe 
    ↓
Receive: "What does the laser weapon do?"
    ↓
Send text to /api/chat/ask as user message
    ↓
[Chat Pipeline: RAG + LLM]
    ↓
Receive: "The laser weapon fires 50 rounds per second..."
    ↓
User Receives Response
```

---

## Performance

**Typical Latency:**
```
Audio Processing:      300ms
Whisper Transcription: 2-5 seconds (base model)
─────────────────────────────────
TOTAL:                ~2.5-5.5s
```

**Memory Usage:**
- base model: 1 GB
- Temporary buffers: 100-500 MB

---

## Troubleshooting

**Error: "Invalid audio file format"**
- Verify file is valid audio (check with media player)
- Try WAV format as fallback: `ffmpeg -i input.mp3 output.wav`

**Transcription is slow**
- Use smaller model: `tiny` or `small`
- Check CPU availability
- Enable GPU: `WHISPER_USE_GPU=true`

**Transcription quality is poor**
- Reduce background noise (record in quiet environment)
- Use larger model: `small` or `medium`
- Specify language: faster than auto-detect

---

See [Pipeline.md](Pipeline) for chat integration. See [Transcribe-py.md](Transcribe-py) for source code details.
