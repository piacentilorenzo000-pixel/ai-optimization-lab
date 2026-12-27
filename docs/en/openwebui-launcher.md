# 🚀 Native `OpenWebUI.exe` launcher

[Italiano](../launcher-openwebui.md) · **English** · [Back to the README](../../README.en.md)

**C# (.NET Framework 4.x)** desktop wrapper that opens Open WebUI as a clean
app instead of scattered browser tabs:
- Single instance + dedicated taskbar icon (`Mutex` + `AppUserModelID`).
- Dark DWM title bar + `--force-dark-mode`.
- Direct `127.0.0.1` and `::1` probes instead of `localhost` (no IPv6 lag).
- `IsMainAppWindow` filter (ignores popups and context menus, no flicker).
- Isolated ports: WebUI `:3000` · Ollama `:11434` · Burp `:8080`.
