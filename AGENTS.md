# AGENTS.md

Compact project context for coding agents (`claude`, `codex`, `agy`, ...).
Keep this short and current.

Coding standards and behavioral guidelines live in
[`CODING_RULES.md`](CODING_RULES.md); they apply to every session and every role.

## What this is

Spotify analytics platform: a data engineering learning project that tracks
artists, albums, playlists and listening trends using Spotify data (API
ingestion, incremental loading, star schema data warehouse, dashboard).

## Status

No code yet: the README describes the target design and roadmap. The open
GitHub issues are the work plan; each issue is written to be self-contained,
read it in full before starting. Relay runs are started with `agent-relay`
(`relay init`), which keeps its handover on the integration branch.

## Data and services

External services (Spotify Web API, databases) and their credentials may not
be available in a fresh session. Implement and document the code path, and say
what could not be run so it can be verified locally. Never commit secrets or
API keys; use environment variables (see the README).
