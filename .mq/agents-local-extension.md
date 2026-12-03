## Local Extension

Repo-local additions for `mq-image-analyze`, layered on the canonical MQ contract above.
They add; they do not replace. Source: `.mq/agents-local-extension.md`.
Regenerate with:

```bash
python3 "$MQ_OBSIDIAN_DIR"/scripts/generate-agents-md.py --repo mq-image-analyze \
  --extension .mq/agents-local-extension.md --out AGENTS.md
```

### Tests And Gates

Run from the repo root. Plain `uv run pytest` fails at import because test and
MCP dependencies are extras. The full suite takes about five minutes:

```bash
uv run --extra dev --extra web --extra mcp python -m pytest tests/ -q
./scripts/check-skills.sh
./release-check.sh
```
