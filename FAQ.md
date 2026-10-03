# FAQ

**Is JARVIS cloud-based?**
No. Voice, memory, reasoning, and world research run locally. The only network calls are live data retrieval you explicitly request (news, geo-data) plus model-weight downloads done once.

**Why is speech slow?**
The 350M-parameter voice model runs on CPU (~12–22s per sentence here). A GPU makes it real-time. Quality and privacy were chosen over speed.

**Does JARVIS execute what websites tell it?**
No. Web content is untrusted evidence, never instructions. Prompt injections are scanned and stay inert; actions always pass the PolicyEngine.

**Where do I report a security issue?**
Use **private vulnerability reporting** (Security tab → Report a vulnerability) so details stay hidden until fixed.

**How do I contribute?**
Open an issue with the bug/feature form, or a PR against `main` — the PR template checklist walks you through verification. The `good first issue` label marks friendly starting points.
