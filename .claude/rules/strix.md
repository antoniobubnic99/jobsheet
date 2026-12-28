# Security testing (Strix)

The Strix skills in `.claude/skills/` are an unmodified copy from [usestrix/strix](https://github.com/usestrix/strix), commit `1435efc`, Apache-2.0 (`.claude/skills/STRIX-LICENSE`).

- Scan a **fresh clone, never your working directory**: Strix mounts the folder into its sandbox writable.
- Only scan a local instance. Never point it at third-party job portals or other sites this project reads from.
- Use the local CLI. `strix cloud` uploads the source to app.strix.ai and spends credits, so ask first.
- Always set `--max-budget`. Findings go to `strix_runs/` and are never committed.
