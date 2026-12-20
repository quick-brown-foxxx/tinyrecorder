# Remote speech-to-text

TinyRecorder sends audio to an OpenAI-compatible `/audio/transcriptions` endpoint.
The STT API URL and key are independent of the optional LLM cleanup settings.

The model dropdown loads the provider's catalog at startup and through its refresh
button. You can also type any model ID. OpenRouter uses
`/models?output_modalities=transcription`; other providers use `/models`.
`api.models_path` overrides this relative path. Generic catalogs often omit
capabilities, so automatic discovery can identify only advertised transcription
models and recognizable Whisper/Transcribe IDs. Use manual entry for other IDs.

Requests use `response_format=json`, including for GPT Transcribe models, which
may reject `verbose_json`. When returned, `usage.cost` supplies the actual STT
charge. Local WAV duration fills in missing duration metadata; model-specific
estimates are used only for known models. Unknown costs are not estimated.
The session total excludes LLM cleanup charges.

Silence trimming is enabled by default and can be disabled in Settings or with
`recording.trim_silence=false`. It requires FFmpeg, decodes audio to 16 kHz mono
PCM, and removes gaps of at least one second below -50 dBFS. It keeps 300 ms around
speech and leaves short pauses intact. This is conservative amplitude-based gap
removal, not a speech classifier: background noise may prevent trimming, and very
quiet speech below the threshold can be lost. Original recordings are preserved.
The upload is still limited to 24 MiB; automatic chunking is not implemented.

History entries retain both `transcript` (the displayed result) and
`raw_transcript` (the STT result before optional LLM cleanup). Old history entries
remain readable but do not acquire a raw transcript retroactively.

Changing source files does not update an already running process. Restart the app
to load these changes.
