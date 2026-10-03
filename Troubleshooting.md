# Troubleshooting

## Voice says NOT AVAILABLE / fallback

```bash
jarvis voice status    # shows mode: persistent / bridge / unavailable
jarvis doctor          # voice:* lines explain exactly what's missing
```

Common causes: venv missing (`~/.config/jarvis/chatterbox-venv`), reference voice missing (`jarvis voice setup`), first run still downloading weights.

## Speech is slow

Normal on CPU (~12–22s per sentence with Turbo). First sentence costs model load (~20s). GPU makes it real-time.

## Research returns "unverified"

Means live retrieval failed or nothing corroborated — working as designed. Check network, then `jarvis world health` and `jarvis world diagnostics`.

## Tests failing locally

```bash
pytest -q
python -m compileall -q jarvis
jarvis doctor
```

Real-model/real-network tests are opt-in (`JARVIS_REAL_TTS=1`) and skip by default in CI.

## Stray voice workers

`jarvis doctor` reports `voice:worker` orphans. Workers die with their owner process; kill leftovers with the PID from `pgrep -f tts_worker` only if the owner is gone.
