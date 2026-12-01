# Antigravity Pilot (`antigravity-pilot`)

Zero-MCP cross-platform desktop computer use (Windows, macOS, Linux) with local LLM token-saving distillation and isolated noVNC sandboxes.

## Execution Priority (Minimize Cloud Tokens)

1. **Deterministic CLI & recipes first:** Prefer `agent-desktop` app/window/clipboard commands (`launch`, `list-windows`, `focus-window`, `clipboard-*`) or `pilot-ctl recipe run` / `window-tile` before touching UI trees.
2. **Headless Accessibility (`agent-desktop`):** Use `snapshot --skeleton --app "<App>" -i --compact`, then drill with `--root @<snapshot_id>:eN`. Keep headless by default; pass `--headed` only when physical input is explicitly required.
3. **Local LLM UI distillation (`pilot-ctl local-filter`):** Before feeding a large/dense UI snapshot into cloud context, distill it locally (`0` cloud tokens via `qwen3:4b-instruct`, or `--model aphygo-svea-8b` / `PILOT_LOCAL_LLM_MODEL` for Swedish prose):
   `pilot-ctl local-filter --app "<App>" --goal "<task>" --json --compact-json`
4. **Set-of-Mark visual fallback last:** Use `pilot-ctl screenshot <out.png> --app "<App>" --annotate --max-width 1280` (and `--grid` if needed) + `read_file` only when AX/UIA/AT-SPI lacks coverage.
5. **Delegate heavy GUI flows:** Route multi-step desktop sequences to the `desktop-operator` subagent (prefer `flash_lite` / `flash` when available). Load `skills/desktop-computer-use/SKILL.md` on demand for commands and workflows.

## Safety Boundaries (Hard Stops)

- **Risk-Guard (`RISK_GUARD_BLOCKED`, exit `2`):** Never pass `--confirm-risky` without explicit user approval for that exact blocked action.
- **Ask before high-impact actions:** Deleting files/records, emptying Trash, force-closing unsaved work, sending external emails/messages, submitting forms, financial/legal actions, or entering passwords/credentials/admin prompts.
- **Job portals in Chrome:** Keep using `chrome-devtools-mcp` on job portals so `apply_guard.py` remains enforced.
- **Safe retries only:** Retry failed actions only when `error.disposition.retry == "safe"` (`delivery == "not_delivered"`). Pass secrets via `--stdin`.
