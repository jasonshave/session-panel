# Repository development guide

- This is a terminal session panel extension. [README.md](README.md) documents its behavior, platform limitations, and which data it reads, stores, or sends.
- Preserve the distinction between estimated API-rate cost and what a subscriber actually pays. Preserve the documented limitations when data is missing.
- For telemetry, persistence, or network changes, use synthetic data for validation and keep the README's data-handling description accurate. Never use real credentials or session transcripts in fixtures, screenshots or logs.
