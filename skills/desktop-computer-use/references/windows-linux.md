# Windows & Linux Platform Notes

## Windows (PowerShell / cmd)

Invoke `pilot_ctl.py` and `sandbox_ctl.py` with Python:
```powershell
$PILOT_CTL   = "$HOME\.gemini\config\plugins\antigravity-pilot\scripts\pilot_ctl.py"
$SANDBOX_CTL = "$HOME\.gemini\config\plugins\antigravity-pilot\scripts\sandbox_ctl.py"
python $PILOT_CTL doctor
python $SANDBOX_CTL list
```

> **Windows Antigravity sandbox (`exebox-*`):** Commands run inside Antigravity's built-in terminal execute on an isolated hidden Win32 desktop (`GetThreadDesktop` -> `exebox-...`) rather than `Default`, so `agent-desktop` (`EnumWindows`) reports `0` host windows from inside Antigravity. Use a standard PowerShell terminal outside Antigravity for host-desktop control, or Level 2 Docker/noVNC sandboxes (`sandbox_ctl.py`), which are unaffected.

- Accessibility backend: Windows **UI Automation (`UIA`)**.
- Hotkey modifier: `ctrl` (e.g. `agent-desktop press ctrl+s`).
- `record` and `shortcut` are macOS-only (`UNSUPPORTED_PLATFORM` on Windows/Linux).

## Linux (X11 / Wayland)

- Accessibility backend: **AT-SPI (`accessibility-bus`)**.
- Window tiling and screenshot fallback use `xdotool` / X11 display bounds where available; offscreen tiled windows automatically fall back to display capture + crop with accurate Set-of-Mark coordinate mapping.
- Hotkey modifier: `ctrl`.
