---
name: desktop-computer-use
description: Cross-platform desktop computer use and parallel virtual desktop sandboxes (Windows, macOS & Linux) using zero-MCP `agent-desktop`, `pilot_ctl.py` (local LLM `local-filter`, Set-of-Mark `--annotate --max-width 1280`, Risk-Guard, `window-tile`, `recipe`), and `sandbox_ctl.py` (`<1s` Docker/noVNC desktops). Use whenever controlling desktop apps, arranging windows, or distilling dense UI trees with minimal tokens.
---

# Desktop Computer Use (`antigravity-pilot`)

Zero-MCP hybrid CLI stack across **Windows, macOS, and Linux**:
- **macOS / Linux:** `PILOT_CTL="$HOME/.gemini/config/plugins/antigravity-pilot/bin/pilot-ctl"` and `SANDBOX_CTL="$HOME/.gemini/config/plugins/antigravity-pilot/bin/sandbox-ctl"`
- **Windows:** `python "%USERPROFILE%\.gemini\config\plugins\antigravity-pilot\scripts\pilot_ctl.py"` (see [windows-linux.md](references/windows-linux.md) for `exebox-*` notes)

## 4-Tier Workflow (Lowest Token Cost First)

### 1. Deterministic CLI & Recipes
Check `agent-desktop list-windows`, `focus-window`, `clipboard-get`, or `pilot-ctl window-tile` / `recipe run` before scraping UI trees.

### 2. Headless Semantic Accessibility (`agent-desktop`)
```bash
agent-desktop snapshot --skeleton --app "Google Chrome" -i --compact
agent-desktop snapshot --root @s8f3k2p9:e3 -i --compact
agent-desktop click @s8f3k2p9:e12
agent-desktop snapshot --root @s8f3k2p9:e3 -i --compact   # always re-observe
```
- **Qualified refs:** Pass `@<snapshot_id>:e<N>` verbatim. Target overlays with `--surface menu|menubar|menu-bar-extras|sheet|alert|popover|dock` (never `--skeleton` a surface).
- **Secrets off argv:** Use `--stdin` (`type --stdin`, `set-value --stdin`, `clipboard-set --stdin`).
- **Safe retry rule:** Retry only when `error.disposition.retry == "safe"` (`delivery == "not_delivered"`). Otherwise re-read live state first.

### 3. Local Open-Source UI Distillation (`pilot-ctl local-filter`)
Offload dense UI trees to your local OpenAI-compatible model (`0` cloud tokens, default `qwen3:4b-instruct` at `http://127.0.0.1:11434/v1/chat/completions`; pass `--model aphygo-svea-8b` or set `PILOT_LOCAL_LLM_URL` / `PILOT_LOCAL_LLM_MODEL` for idiomatic Swedish):
```bash
# Distill a live app tree locally down to matching refs + next action
pilot-ctl local-filter --app "Google Chrome" --goal "Click Settings and Update Live Site" --json --compact-json

# Or distill an existing snapshot file / stdin (use --prefilter-only for 0-LLM deterministic pruning)
pilot-ctl local-filter --input /tmp/tree.txt --goal "Find Private Portfolio gear button" --json --compact-json
```

### 4. Visual Fallback: Set-of-Mark (`--annotate --max-width 1280`)
When AX/UIA/AT-SPI cannot expose a canvas or custom view, downscale Retina captures automatically to keep vision tokens low while keeping logical coordinates intact:
```bash
pilot-ctl screenshot /tmp/pilot_som.png --app "Figma" --annotate --max-width 1280 --json --compact-json
```
Inspect `/tmp/pilot_som.png` via `read_file`, then act with `pilot-ctl safe-click <ref>` or `agent-desktop`.

## Parallelism & Safety

- **Level 1 (Host sessions):** Pass `--session <id> --agent-id <worker>`, and on multi-window apps always pass `--app "<App>"` and `--window-id <id>` together.
- **Level 2 (Virtual Linux desktops + live noVNC):** Use `sandbox_ctl.py` (`up <name> --vnc`, `url <name>`, `exec <name> ...`, `down-all`) — see [sandbox-novnc.md](references/sandbox-novnc.md).
- **Risk-Guard & Audit:** Destructive/external-send actions exit with code `2` (`RISK_GUARD_BLOCKED`); never pass `--confirm-risky` without explicit user approval. Pass `--trace <file.jsonl>` or `PILOT_CTL_TRACE` for audit logs.
- **Permissions:** Check `pilot-ctl doctor` and `agent-desktop permissions` (`--guide` on macOS).

## Command Index & Deep References

- **`pilot_ctl.py` (`bin/pilot-ctl`):** `doctor`, `local-filter`, `screenshot`, `window-tile`, `guard-check`, `safe-click`, `safe-close`, `recipe` (`list`, `show`, `save`, `run`, `delete`), `notify`, `record`, `shortcut`
- **`sandbox_ctl.py` (`bin/sandbox-ctl`):** `build`, `up`, `exec`, `url`, `list`, `down`, `down-all`
- Full CLI & recipe flags: [cli-reference.md](references/cli-reference.md)
- Windows (`exebox-*`, PowerShell) & Linux (`AT-SPI`, X11/Wayland): [windows-linux.md](references/windows-linux.md)
- Containerized virtual desktops & noVNC takeover: [sandbox-novnc.md](references/sandbox-novnc.md)
