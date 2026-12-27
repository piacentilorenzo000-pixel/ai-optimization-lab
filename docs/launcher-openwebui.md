# 🚀 Launcher nativo `OpenWebUI.exe`

**Italiano** · [English](en/openwebui-launcher.md) · [Torna al README](../README.md)

Wrapper desktop **C# (.NET Framework 4.x)** per aprire Open WebUI come
app pulita al posto di tenere schede browser sparse:
- Singola istanza + icona barra dedicata (`Mutex` + `AppUserModelID`).
- Barra titolo DWM scura + `--force-dark-mode`.
- Probe diretti `127.0.0.1` e `::1` al posto di `localhost` (no lag IPv6).
- Filtro `IsMainAppWindow` (ignora popup/menu contestuali, zero flicker).
- Porte isolate: WebUI `:3000` · Ollama `:11434` · Burp `:8080`.
