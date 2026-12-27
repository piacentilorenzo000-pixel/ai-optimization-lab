<div align="center">

# Imparare a Sfruttare e Ottimizzare l'IA

**Laboratorio pratico per far rendere al massimo AI locale e cloud:
tuning GPU, Open WebUI, OpenRouter senza sprechi e skill Gemini.**

[![Ollama](https://img.shields.io/badge/OLLAMA-QWEN3.5%3A9B-059669?style=for-the-badge)](https://ollama.com)
[![VRAM](https://img.shields.io/badge/RTX%204060-8GB%20%7C%20100%25%20GPU-10b981?style=for-the-badge)](#2--stack-locale--qwen-e-rtx-4060)
[![OpenRouter](https://img.shields.io/badge/CLOUD-ZDR%20%2B%20CAP%20%2410-7c3aed?style=for-the-badge)](#3--openrouter-e-audit-costi)
[![Skills](https://img.shields.io/badge/GEMINI-SKILLS-0891b2?style=for-the-badge)](#4--skill-gemini-per-risparmiare)
[![License](https://img.shields.io/badge/LICENSE-MIT-334155?style=for-the-badge)](LICENSE)

**Italiano** · [English](README.en.md)

[Mappa](#mappa-dellecosistema) ·
[Pipeline VDP](#pipeline-bug-bounty) ·
[Locale](#2--stack-locale--qwen-e-rtx-4060) ·
[OpenRouter](#3--openrouter-e-audit-costi) ·
[Skills](#4--skill-gemini-per-risparmiare) ·
[Launcher](#5--openwebuiexe-nativo) ·
[Errori](#6--errori-trovati-e-limiti)

</div>

---

## Cosa c'è qui (e perché)

Partito come pipeline Bug Bounty locale, oggi raccoglie **tutto il metodo**:
capire dove finiscono VRAM, token e soldi e costruire uno stack ordinato,
privato e veloce su hardware consumer (**RTX 4060 · 8 GB**).

---

## Mappa dell'ecosistema

> Usa i comandi pan/zoom in basso a destra del grafico GitHub per
> esplorare i 4 layer, oppure clicca i link rapidi in alto.

```mermaid
flowchart TB
  subgraph UI["1 · Desktop e Open WebUI"]
    direction LR
    WIN["OpenWebUI.exe<br/>C# · Dark · Tray"]
    OWUI["Open WebUI<br/>porta :3000"]
    WIN --> OWUI
  end

  subgraph LOC["2 · Locale · RTX 4060 8GB"]
    direction LR
    OLL["Ollama :11434<br/>FA=1 · KV q8_0"]
    QW["qwen3.5:9b<br/>8k GPU · 16k JS"]
    KB[("vdp-core RAG<br/>6 schede .md")]
    TUT["tutor-8k<br/>think: OFF"]
    OLL --> QW
    OLL --> TUT
    KB -.-> QW
  end

  subgraph CLD["3 · Cloud · OpenRouter"]
    direction LR
    OR["OpenRouter API<br/>ZDR · Cap $10/m"]
    GLM["z-ai/glm-5.4<br/>Modal · Web OFF"]
    PC["3 Preset Cloud<br/>TUTOR · GIT · IA"]
    OR --> GLM --> PC
  end

  subgraph SKL["4 · Gemini Skills e Script"]
    direction LR
    S1["IA LOCALE / VDP<br/>tuning & audit"]
    S2["assistente-git<br/>IT/EN & commit"]
    S3["BURP tutor<br/>lab & debrief"]
    PY["Script Python<br/>patch JSON"]
    S1 --> PY
  end

  OWUI --> OLL
  OWUI --> OR
  PY -.->|"import pulito"| OWUI
  S1 -.->|"audit & regole"| OR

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

**Legenda colori:**
`Azzurro` Interfaccia ·
`Verde` GPU locale ·
`Ambra` RAG `vdp-core` ·
`Viola` Cloud OpenRouter ·
`Ciano` Skill e script

---

## Pipeline Bug Bounty

Flusso colorato `JS → BizLogic → Burp → Report`.
**Regola d'oro:** l'AI non conferma mai una falla; il blocco rosso è
sempre la verifica manuale.

```mermaid
flowchart TB
  IN["Bundle JS / OpenAPI<br/>(recon_filter.py)"]
  JS["vdp-jsrecon<br/>J1-J8 · ctx 16k"]
  BL["vdp-bizlogic<br/>C1-C7 · ctx 8k"]
  KB[("vdp-core (RAG)<br/>6 schede .md")]
  BURP["Burp Repeater<br/>:8080 · Verifica manuale"]
  REP["vdp-reporter<br/>Gate anti-N/A · ctx 8k"]
  OUT["Report validato<br/>CVSS 3.1 vs 4.0"]

  IN --> JS
  JS -->|"Handoff compatto"| BL
  KB -.->|"pattern BL/AI"| BL
  BL -->|"1-2 ipotesi"| BURP
  BURP -->|"Prove osservate"| REP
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

---

## 1 · Mappa dei file nel repo

| Percorso | Ruolo |
| :--- | :--- |
| `core/` | 6 schede `.md` (~21.5 KB) indicizzate in `vdp-core` |
| `prompts/` | System prompt puliti per i profili locali |
| `scripts/recon_filter.py` | Pre-filtro regex (solo stdlib Python) per JS |
| `targets/_template/` | Template vuoto isolato (`.gitignore` protegge i dati) |

---

## 2 · Stack Locale · Qwen e RTX 4060

Variabili **permanenti su Windows** (PowerShell) per tenere `qwen3.5:9b`
(`Q4_K_M`, `6.6 GB`) al 100% su GPU con contesto `8192`:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
# Quit Ollama dalla tray, riaprilo, poi:
ollama pull qwen3.5:9b
```

### Curva VRAM e velocità (`Ollama 0.40.26`, `think: false`)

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

---

## 3 · OpenRouter e audit costi

- **URL:** `https://openrouter.ai/api/v1` *(testo puro, mai link Markdown)*
- **Auth:** `Bearer` con API key dedicata + tetto mensile (`$10 / month`)
- **Privacy:** ZDR `All models` ON · prompt logging OFF · Provisional bloccati
- **Sicurezza:** `Inoltra i cookie: OFF` · `web/image/video: OFF` ovunque

### Snapshot prime 5 chiamate (`2026-12-27`)

| Metrica | Valore osservato |
| :--- | :--- |
| Modello / Provider | `z-ai/glm-5.4` · `Modal` |
| Token / Spesa | `26.5K` (`~19.7K` in / `~6.7K` out) · **`$0.06`** |
| Speed / TTFT | `~187–398 tok/s` · `~0.31–0.81 s` |
| Cache hit / Blended | `0.0%` · `$2.16 / 1M` |
| Input per richiesta | **`3,272–4,879 tok`** *(gonfiato, vedi sotto)* |

> [!WARNING]
> **La lezione più costosa:** incollare `ollama show --modelfile` dentro
> `tutor-cloud` trascinava nel prompt `FROM sha256-...`, `TEMPLATE` e
> **l'intera licenza Apache 2.0** (~10k+ caratteri = ~2.000–2.500+ token
> sprecati a ogni messaggio). Estrai sempre solo `ollama show --system`.

---


<!-- post-cleanup-openrouter-2026-12-27 -->
### Prima e dopo la pulizia del prompt (2026-12-27)

Avevo per sbaglio incollato l'output intero di `ollama show --modelfile` (con tutta la licenza Apache 2.0) nel system prompt di `tutor-cloud`. Le prime 5 chiamate nei log di OpenRouter sono tutte pre-fix; l'ultima (19:28) è la prima dopo averlo ripulito, usando sempre lo stesso modello (`GLM 5.4` su `Modal`, chiave `openwebui-TUTOR`).

| Confronto | Prima (5 req: 05:33-05:34, 18:24-18:25) | Dopo (1 req: 19:28) | Cosa cambia |
| --- | --- | --- | --- |
| Input / richiesta | 3.272-4.879 tok (media 3.946) | **819 tok** | **-79,2% (4,8x meno)** |
| Costo medio / chiamata | **$0.01148** ($0.05739 tot.) | **$0.00284** ($0.0028362) | **-75,3% (4,0x meno)** |
| Risposta simile (05:34 vs 19:28) | 4.879 in / 438 out -> **$0.00876** | 819 in / 384 out -> **$0.00284** | **-83,2% in / -67,6% costo (3,1x meno)** |
| Risposta corta (05:33 vs 19:28) | 3.326 in / 96 out -> **$0.00508** | 819 in / 384 out -> **$0.00284** | **4x meno output ma 1,8x piu cara** |
| Chiamate con $10/mese | ~871 (media) / ~1.142 (05:34) | **~3.526** | **3,1x-4,0x in piu** |
| Velocita / TTFT / Finish | 187.1-397.5 tok/s / 0.31-0.81 s / 5x `stop` | 243.3 tok/s / 0.33 s / `stop` | Stabili su `Modal` |

La cosa assurda è proprio la riga delle 05:33: ha scritto solo 96 token (quattro volte meno del test delle 19:28), eppure è costata quasi il doppio perché **il 91,7% della spesa era solo input inutile**. Sulle 5 chiamate pre-fix si sono bruciati `15.635` token di input in più (~$0.02189, cioè il **38,2%** dell'intera bolletta pre-fix).

Per correttezza: nelle chiamate delle 18:24 (3.360 out, $0.0211) e 18:25 (2.042 out, $0.0143) ha inciso molto anche l'output lungo; tenendo fissi quei due output e tagliando solo l'input a 819 tok sarebbero scese da ~$0.02107 a ~$0.01593 (-24,4%) e da ~$0.01425 a ~$0.01013 (-28,9%).

*Totale cumulativo 24h (tutte e 6 le chiamate): 20.549 in / 7.131 out (27.680 tok), ~$0.06023 ($0.06015 a tariffa esatta `Modal`: $1.40/1M input, $4.40/1M output, 0 cached tokens). Nel test delle 19:28, 122 dei 384 token di output sono `reasoning_tokens`.*

## 4 · Skill Gemini per risparmiare

Istruzioni persistenti modulari attivate da parole chiave corte, così non
si ripetono hardware, percorsi e convenzioni a ogni nuova chat:

| Trigger / Skill | Cosa gestisce | Cosa risparmia |
| :--- | :--- | :--- |
| **`IA LOCALE` / `IA VDP`** | RTX 4060, OpenRouter, patch JSON, Logs | Zero recap da zero |
| **`assistente-git`** | WSL, README IT/EN, script idempotenti | Zero path o badge rotti |
| **`BURP` tutor** | Hint graduati, HTTP, debrief post-lab | Meno turni vaghi |

<details>
<summary><b>Apri: 4 regole per risparmiare token davvero</b></summary>

1. **Separa baseline e workflow:** cambi modello modificando poche righe.
2. **Registro `Gotchas`:** ogni bug risolto diventa una regola fissa.
3. **Patch JSON via Python:** parti sempre da `models-export-*.json`.
4. **Prompt magri:** niente YAML frontmatter, licenze o dump nei prompt.

</details>

---

## 5 · `OpenWebUI.exe` nativo

Wrapper desktop **C# (.NET Framework 4.x)** per aprire Open WebUI come
app pulita al posto di tenere schede browser sparse:
- Singola istanza + icona barra dedicata (`Mutex` + `AppUserModelID`).
- Barra titolo DWM scura + `--force-dark-mode`.
- Probe diretti `127.0.0.1` e `::1` al posto di `localhost` (no lag IPv6).
- Filtro `IsMainAppWindow` (ignora popup/menu contestuali, zero flicker).
- Porte isolate: WebUI `:3000` · Ollama `:11434` · Burp `:8080`.

---

## 6 · Errori trovati e limiti

<details>
<summary><b>Apri: bug di configurazione risolti in questi giorni</b></summary>

| Errore | Causa | Fix applicato |
| :--- | :--- | :--- |
| Input cloud >3K tok | Dump Modelfile + Apache 2.0 | Solo blocco `SYSTEM` |
| `presence_penalty: 1.5` | Penalizza nomi/CWE identici | Impostato a `0` |
| `"4096"` stringa `tutor-8k` | Cast errato export/PS | Convertito `int` in Python |
| Web/Img/Vid ON di default | Preset nuovi ereditano `true` | Script verifica `false` |
| `localhost` lento in .NET | Timeout fallback IPv6 | Probe `127.0.0.1` / `::1` |

</details>

<details>
<summary><b>Apri: onestamente dove il modello locale sbaglia ancora</b></summary>

- **Test SaaS sintetico** (checkout + finalize + copilot RAG + `pk_live_`):
  ha azzeccato `discount_pct`, `/finalize` (`status: "approved"`),
  `org_a`, `document_ids / model` e scartato `pk_live_`, ma ha perso la
  race (`C3`) su `credits_added` senza `Idempotency-Key`, i campi
  `unit_price / currency`, e ha sottostimato un cross-tenant BOLA come
  *Medio*.
- **Attrito RAG IT/EN:** `all-MiniLM-L6-v2` fatica mescolando italiano e
  keyword inglesi; se mancano citazioni, richiama `#vdp-core` a mano.
- **Regola d'oro:** un `200 OK` non dimostra nulla finché non lo verifichi
  in Burp Repeater.

</details>

<details>
<summary><b>Apri: comandi rapidi (setup e pre-filtro JS)</b></summary>

```bash
# Clona (dopo la rinomina su GitHub)
git clone [https://github.com/piacentilorenzo000-pixel/ai-optimization-lab.git](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab.git)
cd ai-optimization-lab

# Isola un target di studio (gitignored in automatico)
cp -r targets/_template targets/<nome-programma>

# Pre-filtra un bundle JS pesante prima di passarlo a vdp-jsrecon
python3 scripts/recon_filter.py /percorso/bundle.js --max-per-cat 25
```

</details>

---

<div align="center">

Progetto personale di apprendimento continuo — hardware consumer,
zero fumo e numeri reali. · **Licenza: [MIT](LICENSE)**

</div>
