# CLI Reference (`agent-desktop` & `pilot_ctl.py`)

For built-in `agent-desktop` help at any time:
```bash
agent-desktop <command> --help
agent-desktop skills get desktop <commands-observation|commands-interaction|commands-system|workflows>
```

## Primary Engine (`agent-desktop`)

| Group | Commands |
| :--- | :--- |
| **Permissions & Status** | `status`, `permissions [--guide]` |
| **Observation** | `snapshot [--app <name>] [--window-id <id>] [--skeleton] [--root <ref>] [--surface <kind>] [-i] [--compact]`, `find --app <name> [--role <r>] [--name <t>]`, `get <prop> <ref>`, `is <state> <ref>`, `list-surfaces [--app <name>]`, `screenshot [--app <name>] [--out <path>]` |
| **Interaction** | `click <ref>`, `type <ref> [text] [--stdin] [--interval-ms <ms>]`, `set-value <ref> [val] [--stdin]`, `press <combo>` (`cmd+s` macOS / `ctrl+s` Win+Linux), `select <ref> "<opt>"`, `toggle/check/uncheck <ref>`, `scroll <ref> ...`, `scroll-to <ref>`, `wait [--element <ref> \| --window <t> \| --text <s> \| --menu \| --notification]`, `batch [--timeout-ms <ms>]` |
| **Apps & Clipboard** | `launch <app-or-id>`, `close-app <app>`, `list-apps`, `list-windows [--app <name>]`, `focus-window <id-or-app>`, `clipboard-get [--format text\|auto\|image\|file-urls] [--out <path>]`, `clipboard-set [text] [--stdin] [--image <p>] [--file-url <p>]`, `list-notifications` |

## Complement Engine (`pilot_ctl.py` / `bin/pilot-ctl`)

### Global Options
- `--confirm-risky` — Allow an action blocked by Risk-Guard (exit code `2`, `RISK_GUARD_BLOCKED`). Only after explicit user approval.
- `--trace <file.jsonl>` / `PILOT_CTL_TRACE=<file.jsonl>` — Append JSONL audit trace entries.

### Subcommands
- `doctor [--json]` — Check OS backend, `agent-desktop`, permissions, Docker, macOS accelerator, and local LLM endpoint (`127.0.0.1:11434`).
- `local-filter --goal <text> [--app <App>] [--window-id <id>] [--skeleton] [--max-depth <N>] [--input <file>] [--stdin] [--llm-url <url>] [--model <name>] [--max-matches <N>] [--max-input-chars <N>] [--timeout <sec>] [--prefilter-only] [--json] [--compact-json]` — Tier-0 deterministic pruning + local OpenAI-compatible LLM distillation (`0` cloud tokens).
- `screenshot <out.png> [--app <App>] [--window-id <id>] [--screen <idx>] [--annotate] [--grid] [--max-depth <N>] [--limit <N>] [--max-width <px>] [--session <S>] [--agent-id <A>] [--json] [--compact-json]` — Zero-dep Set-of-Mark (`--annotate`) & 100pt `--grid`, automatically downscaling Retina captures (`--max-width 1280`, `0` = native).
- `window-tile <app> <left|right|top|bottom|maximize|center> [--window-id <id>] [--title <substr>] [--display <1-based>] [--json]` — Snap window on specified display.
- `guard-check <action> <target> [--json]` / `safe-click <ref> [--label <text>] [--app <App>] [--headed] [--json]` / `safe-close <app> [--force] [--json]` — Risk-Guard enforcement.
- `recipe list [--json]` / `show <name>` / `save <name> <file.json>|--stdin` / `run <name> [--param key=val] [--dry-run] [--confirm-risky]` / `delete <name>` — Parameterized reusable workflows.
- `notify <title> <message>` — Native desktop notifications.
- `record [--duration <sec>] [--output <file>] [--app <name>]` & `shortcut <name> [--input <text>]` — macOS native accelerators (`bin/macos-ctl`).
