# Transcription (transcribe.py)

This page details `src/transcribe.py`. For a general overview, see [Transcription Service](Transcription-Service.md).

The `src/transcribe.py` file handles audio transcription services.

## Responsibilities
*   Receiving audio data (e.g., from WebSocket ([`streaming_ws.py`](Streaming_WS-py.md)) or file upload).
*   Interfacing with transcription models or services (e.g., Whisper).
*   Processing audio for transcription.
*   Returning transcribed text.
*   Configuration is managed via [`config.py`](Config-py.md).

*(Detail the transcription process, supported audio formats, and configuration options.)*