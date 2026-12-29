# Native `OpenWebUI.exe` launcher

[Italiano](../launcher-openwebui.md) · **English** · [Back to the README](../../README.en.md)

A **C# (.NET Framework 4.x)** program that opens Open WebUI as an app,
so I don't have browser tabs all over the place:
- Single instance + dedicated taskbar icon (`Mutex` + `AppUserModelID`).
- Dark DWM title bar + `--force-dark-mode`.
- Direct `127.0.0.1` and `::1` probes instead of `localhost` (no IPv6 lag).
- `IsMainAppWindow` filter (ignores popups and context menus, no flicker).
- Isolated ports: WebUI `:3000` · Ollama `:11434` · Burp `:8080`.
