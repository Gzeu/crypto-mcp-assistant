# CI audit — crypto-mcp-assistant

Last detected failure: build: ERROR: Ignored the following versions that require a different python version: 0.55.2 Requires-Python <3.5

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (Python)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
python -m venv .venv
```
