# Voice Setup

JARVIS speaks with a local Chatterbox voice (Turbo model, calm male reference). Everything runs on your machine — no cloud, no API keys.

## Install (once)

```bash
uv venv ~/.config/jarvis/chatterbox-venv --python 3.12
uv pip install --torch-backend cpu \
  --python ~/.config/jarvis/chatterbox-venv/bin/python chatterbox-tts
uv pip install --python ~/.config/jarvis/chatterbox-venv/bin/python \
  "setuptools<81"
jarvis voice setup     # downloads the reference voice, verifies it
```

## Use

```bash
jarvis voice status    # provider, reference, runtime mode
jarvis voice test      # deterministic self-test, no mic/GPU/net
jarvis say "Hello. I am JARVIS."
jarvis listen          # mic → think → speak loop
```

## Reality notes

- CPU-only here: ~12–22s per short sentence (RTF ~5–10). First sentence costs model load (~20s).
- The persistent worker (5.2) loads Turbo once and reuses it; one-shot bridge remains as fallback.
- `jarvis doctor` shows `voice:*` diagnostics. Raw audio is never stored; transcripts are transient unless you opt in.
