# Level 2 Parallel Sandboxes: Virtual Linux Desktops + Live noVNC (`sandbox_ctl.py`)

When parallel agents need isolated displays, clipboards, and app state across **Windows, macOS, or Linux** (Docker / Colima), use `sandbox_ctl.py` (image `antigravity-desktop-sandbox:latest`, container prefix `ag-desk-*`):

```bash
SANDBOX_CTL="python3 $HOME/.gemini/config/plugins/antigravity-pilot/scripts/sandbox_ctl.py"

# 1. Build image once (add --with-chromium for browser workflows)
$SANDBOX_CTL build --with-chromium

# 2. Spin up isolated virtual desktops (<1s), optionally with live noVNC
$SANDBOX_CTL up desk-1 --vnc --vnc-port 6081
$SANDBOX_CTL up desk-2

# 3. Print live noVNC URL for human-in-the-loop takeover (2FA, SSO, CAPTCHA)
$SANDBOX_CTL url desk-1

# 4. Run agent-desktop inside each sandbox
$SANDBOX_CTL exec desk-1 status
$SANDBOX_CTL exec desk-2 snapshot -i --compact

# 5. Inspect or tear down sandboxes
$SANDBOX_CTL list --json
$SANDBOX_CTL down desk-1
$SANDBOX_CTL down-all
```
