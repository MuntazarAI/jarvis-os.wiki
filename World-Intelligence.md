# World Intelligence

JARVIS answers current-world questions from structured evidence — with cited uncertainty instead of confident fiction.

```bash
jarvis world status
jarvis world research --text "What is happening in AI today?"
jarvis world briefing --kind morning
jarvis world changes     # what changed since last research run
jarvis world events      # cached evidence with freshness labels
```

## How it works

Question → currentness routing (static/current/historical/local/mixed/research) → budgeted retrieval (Hacker News, RSS, Wikipedia, live geo-data) → claims with qualifiers preserved → dedupe → corroboration → explicit conflicts (never silently picked) → per-domain freshness → answer contract (summary, conclusion, uncertainty, provenance).

## Honesty rules

- No live evidence → "unverified", never invented currentness.
- Headlines without extractable claims surface as unverified leads.
- Internet content is untrusted: prompt injections stay inert data (tested), SSRF-guarded fetches, no-redirect policy.
