# 💻 Stack locale: Qwen su RTX 4060

**Italiano** · [English](en/local-stack.md) · [Torna al README](../README.md)

Variabili **permanenti su Windows** (PowerShell) per tenere `qwen3.5:9b`
(`Q4_K_M`, `6.6 GB`) al 100% su GPU con contesto `8192`:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
# Quit Ollama dalla tray, riaprilo, poi:
ollama pull qwen3.5:9b
```

## Curva VRAM e velocità (`Ollama 0.40.26`, `think: false`)

| Contesto | VRAM | Processor | Velocità | Nota |
| :---: | :---: | :---: | :---: | :--- |
| `4096` | `5.6 GB` | `100% GPU` | `~46.2 tok/s` | Rapido ma stretto |
| **`8192`** | **`5.6 GB`** | **`100% GPU`** | **`~44.4–45.5 tok/s`** | **Sweet spot quotidiano** |
| `12288` | `6.4 GB` | `13%/87% CPU/GPU` | `~36.4 tok/s` | Evita: costa come 16k |
| `16384` | `6.5 GB` | `13%/87% CPU/GPU` | `~36.3 tok/s` | Solo dump JS/OpenAPI |

> [!TIP]
> Il collo di bottiglia non è la GPU ma il `thinking` acceso di default:
> nel test reale su 3 richieste HTTP (`think: true`, `~3.333 tok`),
> **~54 s** erano solo ragionamento e **~38 s** la risposta vera.
> Spegnilo per hint e triage rapido.

<details>
<summary><b>Apri: tabella dei 7 preset Open WebUI (4 locali + 3 cloud)</b></summary>

| Preset | Base | Ctx / Max | Temp / Pres | RAG | Web |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `tutor-8k` | `tutor:latest` | `8192` | `0.2 / 0` | — | OFF |
| `vdp-jsrecon` | `qwen3.5:9b` | `16384` | `0.2 / 0` | — | OFF |
| `vdp-bizlogic` | `qwen3.5:9b` | `8192` | `0.2 / 0` | `vdp-core` | OFF |
| `vdp-reporter` | `qwen3.5:9b` | `8192` | `0.2 / 0` | `vdp-core` | OFF |
| `tutor-cloud` | `z-ai/glm-5.4` | `4096` | `0.2 / 0` | — | OFF |
| `git-assistant` | `z-ai/glm-5.4` | `4096` | `0.15 / 0` | — | OFF |
| `ia-locale` | `z-ai/glm-5.4` | `4096` | `0.2 / 0` | — | OFF |

- `presence_penalty: 0` ovunque (il vecchio `1.5` penalizzava ID/CWE).
- `num_predict: 4096` sempre intero (`int`), mai stringa `"4096"`.
- Zero chiavi solo-Ollama (`num_ctx`, `top_k`, `repeat_last_n`) sul cloud.
- Nascondi i modelli base dalla tendina **senza eliminarli**.

</details>
