# Privacy and Security Model

## Privacy

- Microphone audio is transient: never stored, never logged.
- Transcripts are transient unless you explicitly opt into retention.
- Web research sends only your question text outward — never memories, files, credentials, or local network details.
- Telemetry everywhere is metadata-only (lengths, latencies, counts, statuses).
- Local observations are labeled LOCAL and never leave the machine.

## Security

- Transcripts and web pages are **untrusted input**: perception → cognition → PolicyEngine → approval → action. Nothing executes directly.
- Prompt injections are scanned and stay inert data (regression-tested).
- SSRF guard blocks non-public targets; fetches refuse redirects, cap sizes and time.
- Device commands need grants + single-use bound approval tokens; replayed or transferred tokens fail closed.
- Secret/push scanning, Dependabot, and CodeQL run on every change; private vulnerability reporting is on (Security tab).

Threat? Report it privately so details stay hidden until fixed.
