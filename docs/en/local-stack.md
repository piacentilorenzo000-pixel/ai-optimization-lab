# 💻 Local stack: Qwen on RTX 4060

[Italiano](../stack-locale.md) · **English** · [Back to the README](../../README.en.md)

Persistent **Windows** variables (PowerShell) to keep `qwen3.5:9b`
(`Q4_K_M`, `6.6 GB`) 100% on the GPU with an `8192` context:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
# Quit & reopen Ollama from tray, then:
ollama pull qwen3.5:9b
```

## VRAM and speed curve (`Ollama 0.40.26`, `think: false`)

| Context | VRAM | Processor | Speed | Note |
| :---: | :---: | :---: | :---: | :--- |
| `4096` | `5.6 GB` | `100% GPU` | `~46.2 tok/s` | Fast, tight |
| **`8192`** | **`5.6 GB`** | **`100% GPU`** | **`~44.4–45.5 tok/s`** | **Daily sweet spot** |
| `12288` | `6.4 GB` | `13%/87% CPU/GPU` | `~36.4 tok/s` | Skip: same cost as 16k |
| `16384` | `6.5 GB` | `13%/87% CPU/GPU` | `~36.3 tok/s` | JS/OpenAPI only |

> [!TIP]
> After GPU tuning, default `thinking` became the bottleneck: in a
> 3-request HTTP test (`think: true`, `~3,333 tok`), **~54 s** were
> reasoning tokens and **~38 s** the actual reply. Toggle it off for fast
> hints and static extraction.

<details>
<summary><b>Open: all 7 Open WebUI presets (4 local + 3 cloud)</b></summary>

| Preset | Base | Ctx / Max | Temp / Pres | RAG | Web |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `tutor-8k` | `tutor:latest` | `8192` | `0.2 / 0` | — | OFF |
| `vdp-jsrecon` | `qwen3.5:9b` | `16384` | `0.2 / 0` | — | OFF |
| `vdp-bizlogic` | `qwen3.5:9b` | `8192` | `0.2 / 0` | `vdp-core` | OFF |
| `vdp-reporter` | `qwen3.5:9b` | `8192` | `0.2 / 0` | `vdp-core` | OFF |
| `tutor-cloud` | `z-ai/glm-5.4` | `4096` | `0.2 / 0` | — | OFF |
| `git-assistant` | `z-ai/glm-5.4` | `4096` | `0.15 / 0` | — | OFF |
| `ia-locale` | `z-ai/glm-5.4` | `4096` | `0.2 / 0` | — | OFF |

- `presence_penalty: 0` everywhere (the old `1.5` penalized IDs/CWEs).
- `num_predict: 4096` always an integer (`int`), never the string `"4096"`.
- No Ollama-only keys (`num_ctx`, `top_k`, `repeat_last_n`) on cloud presets.
- Hide base models from the dropdown **without deleting them**.

</details>
