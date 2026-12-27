<div align="center">

# Learning to Leverage & Optimize AI

**A hands-on lab on getting the most out of local and cloud AI:
GPU tuning, Open WebUI, cost-aware OpenRouter, and Gemini skills.**

<p align="center">
  <a href="https://ollama.com"><img src="assets/badges/ollama.svg" height="28" alt="OLLAMA | QWEN3.5:9B"></a>
  &nbsp;
  <a href="#2--local-stack--qwen-on-rtx-4060"><img src="assets/badges/vram.svg" height="28" alt="RTX 4060 | 8GB · 100% GPU"></a>
  &nbsp;
  <a href="#3--openrouter-and-cost-audit"><img src="assets/badges/openrouter.svg" height="28" alt="CLOUD | ZDR + CAP $10"></a>
  &nbsp;
  <a href="#4--gemini-skills-for-token-savings"><img src="assets/badges/skills.svg" height="28" alt="GEMINI | SKILLS"></a>
  &nbsp;
  <a href="LICENSE"><img src="assets/badges/license.svg" height="28" alt="LICENSE | MIT"></a>
</p>

[Italiano](README.md) · **English**

[Map](#ecosystem-map) ·
[VDP Pipeline](#bug-bounty-pipeline) ·
[Local](#2--local-stack--qwen-on-rtx-4060) ·
[OpenRouter](#3--openrouter-and-cost-audit) ·
[Skills](#4--gemini-skills-for-token-savings) ·
[Launcher](#5--native-openwebuiexe) ·
[Lessons](#6--bugs-caught-and-limits)

</div>

---

## What's here (and why)

It started as a local bug bounty pipeline and now collects **the whole
method**: finding where VRAM, tokens and money go, and building a tidy,
private, fast stack on consumer hardware (**RTX 4060 · 8 GB**).

**Related project:** [appunti-bugbounty](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty),
IT/EN write-ups of PortSwigger Web Security Academy labs
(Access Control, API Testing, Authentication, Business Logic).

> Use these techniques only on labs, your own accounts, or VDP/BBP
> programs that allow them. See [SECURITY.md](SECURITY.md).

<br>

## Ecosystem Map

```mermaid
flowchart TB
  subgraph UI["1 · Desktop & Open WebUI"]
    direction LR
    WIN["OpenWebUI.exe<br/>C# · Dark · Tray"]
    OWUI["Open WebUI<br/>port :3000"]
    WIN --> OWUI
  end

  subgraph LOC["2 · Local · RTX 4060 8GB"]
    direction LR
    OLL["Ollama :11434<br/>FA=1 · KV q8_0"]
    QW["qwen3.5:9b<br/>8k GPU · 16k JS"]
    KB[("vdp-core RAG<br/>6 .md cards")]
    TUT["tutor-8k<br/>think: OFF"]
    OLL --> QW
    OLL --> TUT
    KB -.-> QW
  end

  subgraph CLD["3 · Cloud · OpenRouter"]
    direction LR
    OR["OpenRouter API<br/>ZDR · Cap $10/m"]
    GLM["z-ai/glm-5.4<br/>Modal · Web OFF"]
    PC["3 Cloud Presets<br/>TUTOR · GIT · IA"]
    OR --> GLM --> PC
  end

  subgraph SKL["4 · Gemini Skills & Scripts"]
    direction LR
    S1["IA LOCALE / VDP<br/>tuning & audit"]
    S2["assistente-git<br/>IT/EN & commits"]
    S3["BURP tutor<br/>labs & debrief"]
    PY["Python Script<br/>JSON patch"]
    S1 --> PY
  end

  OWUI --> OLL
  OWUI --> OR
  PY -.->|"clean import"| OWUI
  S1 -.->|"audit & rules"| OR

  classDef ui fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff
  classDef loc fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
  classDef rag fill:#451a03,stroke:#fbbf24,stroke-width:2px,color:#fffbeb
  classDef cld fill:#2e1065,stroke:#c084fc,stroke-width:2px,color:#faf5ff
  classDef skl fill:#164e63,stroke:#22d3ee,stroke-width:2px,color:#ecfeff

  class WIN,OWUI ui
  class OLL,QW,TUT loc
  class KB rag
  class OR,GLM,PC cld
  class S1,S2,S3,PY skl

  style UI fill:#0f172a,stroke:#38bdf8,stroke-dasharray:4 3,color:#7dd3fc
  style LOC fill:#022c22,stroke:#34d399,stroke-dasharray:4 3,color:#6ee7b7
  style CLD fill:#1e1033,stroke:#c084fc,stroke-dasharray:4 3,color:#d8b4fe
  style SKL fill:#082f49,stroke:#22d3ee,stroke-dasharray:4 3,color:#67e8f9
```

**Color legend:**
`Sky` UI · `Emerald` Local GPU · `Amber` RAG `vdp-core` ·
`Violet` OpenRouter Cloud · `Cyan` Skills & scripts

<br>

## Bug Bounty Pipeline

```mermaid
flowchart TB
  IN["JS Bundle / OpenAPI<br/>(recon_filter.py)"]
  JS["vdp-jsrecon<br/>J1-J8 · ctx 16k"]
  BL["vdp-bizlogic<br/>C1-C7 · ctx 8k"]
  KB[("vdp-core (RAG)<br/>6 .md cards")]
  BURP["Burp Repeater<br/>:8080 · Manual check"]
  REP["vdp-reporter<br/>Anti-N/A gate · 8k"]
  OUT["Validated report<br/>CVSS 3.1 vs 4.0"]

  IN --> JS
  JS -->|"Compact handoff"| BL
  KB -.->|"BL/AI patterns"| BL
  BL -->|"1-2 hypotheses"| BURP
  BURP -->|"Observed proof"| REP
  KB -.->|"TRI · template"| REP
  REP --> OUT

  classDef inp fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff
  classDef recon fill:#164e63,stroke:#22d3ee,stroke-width:2px,color:#ecfeff
  classDef logic fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
  classDef rag fill:#451a03,stroke:#fbbf24,stroke-width:2px,color:#fffbeb
  classDef burp fill:#4c0519,stroke:#fb7185,stroke-width:2px,color:#fff1f2
  classDef rep fill:#2e1065,stroke:#c084fc,stroke-width:2px,color:#faf5ff
  classDef done fill:#14532d,stroke:#86efac,stroke-width:2px,color:#f0fdf4

  class IN inp
  class JS recon
  class BL logic
  class KB rag
  class BURP burp
  class REP rep
  class OUT done
```

<br>

## 1 · Repository Layout

| Path | Role |
| :--- | :--- |
| `core/` | 6 `.md` cards (~21.5 KB) indexed in `vdp-core` |
| `prompts/` | Clean system prompts for local profiles |
| `scripts/recon_filter.py` | Zero-dep Python regex pre-filter for JS |
| `targets/_template/` | Empty per-target starter (local copies gitignored) |

<br>

## 2 · Local Stack · Qwen on RTX 4060

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
# Quit & reopen Ollama from tray, then:
ollama pull qwen3.5:9b
```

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

</details>

<br>

## 3 · OpenRouter and Cost Audit

- **URL:** `https://openrouter.ai/api/v1` (plain text, never Markdown link)
- **Privacy:** ZDR `All models` ON · prompt logging OFF · Provisional blocked
- **Budget:** Dedicated Bearer key capped at `$10 / month`, cookie fwd OFF
- **First 5-call snapshot (`2026-12-27`):** `z-ai/glm-5.4` via `Modal`,
  `26.5K` tokens, `$0.06`, `~187–398 tok/s`, TTFT `~0.31–0.81 s`,
  cache hit `0.0%`, blended `$2.16/1M`, input `3,272–4,879 tok/req`.

> [!WARNING]
> **Biggest cost lesson:** pasting full `ollama show --modelfile` into
> `tutor-cloud` included `FROM sha256-...`, `TEMPLATE`, and the entire
> **Apache 2.0 license** (~10k+ chars = ~2,000–2,500+ wasted input tokens
> per message). Always extract `ollama show --system <model>` only.

---

<!-- post-cleanup-openrouter-2026-12-27 -->
<br>

### Before and after cleaning up the prompt (2026-12-27)

I accidentally pasted the full output of `ollama show --modelfile` (Apache 2.0 license included) into `tutor-cloud`'s system prompt. The first 5 calls in my OpenRouter logs (05:33–05:34 AM and 06:24–06:25 PM) are all **before** the fix; the last one (07:28 PM) is the first run **after** stripping it down — same model (`GLM 5.4` on `Modal`), same dedicated API key.

| Comparison | Before (5 req) | After (07:28 PM) | Real delta |
| :--- | :--- | :--- | :--- |
| Input / request | 3,272–4,879 tok (avg 3,946) | **819 tok** | **−79.2% (4.8× less)** |
| Avg cost / request | **$0.01148** ($0.05739 total) | **$0.00284** | **−75.3% (4.0× cheaper)** |
| Similar output (05:34 AM vs 07:28 PM) | 4,879 in / 438 out → **$0.00876** | 819 in / 384 out → **$0.00284** | **−83.2% in · −67.6% cost** |
| Shortest reply (05:33 AM vs 07:28 PM) | 3,326 in / 96 out → **$0.00508** | 819 in / 384 out → **$0.00284** | **4× less output, yet 1.8× costlier** |
| Calls per $10/month | ~871 (avg) / ~1,142 (05:34 AM) | **~3,526** | **3.1×–4.0× more calls** |
| Speed · TTFT · Finish | 187.1–397.5 tok/s · 0.31–0.81s · 5× `stop` | 243.3 tok/s · 0.33s · `stop` | Steady on `Modal` |

> [!TIP]
> **The wildest row:** 05:33 AM only generated 96 tokens (4× shorter than the 07:28 PM check), yet cost almost twice as much because **91.7% of the bill was input, and about 69% of the bill was avoidable prompt bloat**. Across those 5 pre-fix calls alone, the bloated prompt burned `15,635` extra input tokens (~$0.02189, or **38.2%** of the entire pre-fix spend).

<details><summary>Full breakdown and fair check on the two longer replies</summary>

- The 06:24 PM (3,360 out, $0.0211) and 06:25 PM (2,042 out, $0.0143) calls also had much longer answers. Holding their output constant and swapping only the input to 819 tok would still have cut them from ~$0.02107 to ~$0.01593 (−24.4%) and from ~$0.01425 to ~$0.01013 (−28.9%).
- **24h total (all 6 calls):** 20,549 in / 7,131 out (27,680 tok), ~$0.06023 ($0.06015 exact at `Modal`'s `$1.40/1M` input, `$4.40/1M` output, `0` cached tokens).
- On the 07:28 PM call, the exact cost is `$0.0028362`, and 122 of the 384 output tokens were `reasoning_tokens`.

</details>

<br>

## 4 · Gemini Skills for Token Savings

Modular, trigger-activated instructions eliminate re-explaining hardware,
paths, conventions, and known bugs in every new chat:
- **`IA LOCALE` / `IA VDP`** — RTX 4060 baseline, OpenRouter audits, JSON patches.
- **`assistente-git`** — WSL workflows, IT/EN READMEs, idempotent scripts, commits.
- **`BURP` tutor** — graduated hints, HTTP analysis, post-lab debriefs.

<br>

## 5 · Native `OpenWebUI.exe`

Lightweight C# (`.NET Framework 4.x`) desktop wrapper: single-instance
`Mutex` + `AppUserModelID`, DWM dark title bar (`--force-dark-mode`),
direct `127.0.0.1` / `::1` probes (avoids `localhost` IPv6 stalls), and
`IsMainAppWindow` filtering so context menus never flicker. Ports stay
isolated: WebUI `:3000`, Ollama `:11434`, Burp `:8080`.

<br>

## 6 · Bugs Caught and Limits

<details>
<summary><b>Open: real issues fixed so far</b></summary>

| Issue | Root cause | Fix |
| :--- | :--- | :--- |
| Cloud input >3K tok | Modelfile + Apache 2.0 bloat | Keep `SYSTEM` block only |
| `presence_penalty: 1.5` | Penalizes exact IDs / CWEs | Set to `0` everywhere |
| `"4096"` string `num_predict` | PS/export type mismatch | Cast to `int` in Python |
| Web/Img/Vid ON on new presets | UI defaults to `true` | Enforce `false` via script |
| Slow `.NET` `localhost` check | IPv6 fallback timeout | Probe `127.0.0.1` & `::1` |

</details>

<details>
<summary><b>Open: honestly where the local model still misses</b></summary>

- **Synthetic SaaS test** (checkout + finalize + RAG copilot + `pk_live_`):
  caught `discount_pct`, `/finalize` (`status: "approved"`), `org_a`,
  `document_ids / model` and filtered `pk_live_`, but missed the `C3` race
  on `credits_added` without `Idempotency-Key`, `unit_price / currency`,
  and underrated cross-tenant BOLA as *Medium*.
- **RAG IT/EN friction:** `all-MiniLM-L6-v2` struggles with mixed-language
  queries; manually call `#vdp-core` when citations are empty.
- **Golden rule:** a `200 OK` proves nothing until verified in Burp.

</details>

<details>
<summary><b>Open: quick commands (setup and JS pre-filter)</b></summary>

```bash
# Clone
git clone https://github.com/piacentilorenzo000-pixel/ai-optimization-lab.git
cd ai-optimization-lab

# Isolate a study target (gitignored automatically)
cp -r targets/_template targets/<program-name>

# Pre-filter a heavy JS bundle before handing it to vdp-jsrecon
python3 scripts/recon_filter.py /path/to/bundle.js --max-per-cat 25
```

</details>

<br>

---

<div align="center">

Personal continuous-learning lab built on consumer hardware. ·
**License: [MIT](LICENSE)**

</div>
