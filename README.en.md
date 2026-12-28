<div align="center">

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.en.svg">
  <img src="assets/banner.en.svg" width="100%" alt="Learning to Leverage &amp; Optimize AI">
</picture>
</p>

**Hands-on experiments with local and cloud AI:
GPU tuning, Open WebUI, OpenRouter costs and Gemini skills.**

<p align="center">
  <a href="https://ollama.com"><img src="assets/badges/ollama.svg" height="28" alt="OLLAMA | QWEN3.5:9B"></a>
  &nbsp;
  <a href="docs/en/local-stack.md"><img src="assets/badges/vram.svg" height="28" alt="RTX 4060 | 8GB · 100% GPU"></a>
  &nbsp;
  <a href="docs/en/openrouter-costs.md"><img src="assets/badges/openrouter.svg" height="28" alt="CLOUD | ZDR + CAP $10"></a>
  &nbsp;
  <a href="docs/en/gemini-skills.md"><img src="assets/badges/skills.svg" height="28" alt="GEMINI | SKILLS"></a>
  &nbsp;
  <a href="LICENSE"><img src="assets/badges/license.svg" height="28" alt="LICENSE | MIT"></a>
</p>

[Italiano](README.md) · **English**

</div>

It started as a local bug bounty pipeline. It now also collects the work
done to find out where VRAM, tokens and money go, and to keep a tidy,
private, fast stack on consumer hardware (**RTX 4060 · 8 GB**).

## ⏱️ If you have 2 minutes

**What a silly mistake was costing me.** I had pasted a whole license into the prompt:

<a href="docs/en/openrouter-costs.md"><picture><source media="(max-width: 640px)" srcset="assets/charts/cost-phone.en.svg"><img src="assets/charts/cost.en.svg" width="100%" alt="−75.3% cost per call: from $0.01148 (average of 5) to $0.00284 (1 call). Input tokens from 3,946 to 819. Between two similar replies −67.6%."></picture></a>

[All the numbers and the check on long replies](docs/en/openrouter-costs.md)

**How much context an 8 GB card can take** before it slows down:

<a href="docs/en/local-stack.md"><picture><source media="(max-width: 640px)" srcset="assets/charts/vram-phone.en.svg"><img src="assets/charts/vram.en.svg" width="100%" alt="Context 4096 and 8192: 100% GPU, 5.6 GB, about 45 tok/s. Context 12288 and 16384: partly on CPU, 6.4 and 6.5 GB, about 36 tok/s."></picture></a>

[Variables, full table and presets](docs/en/local-stack.md)

**Where the AI still gets it wrong:** I tried it on a synthetic SaaS case and wrote down [what it found and what it missed](docs/en/bugs-and-limits.md).

**Latest step:** I moved from Gemini to Claude Pro and learned to use Claude Code and to develop skills. [How I learned](docs/en/claude-code.md).

Three write-ups from my other repo:

- [The cart that wraps around](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/en/business-logic/05-low-level-logic-flaw.md): 32-bit integer overflow, with the maths
- [From v2 back to the old v1](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/en/api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md): parameter pollution in a REST URL, Expert lab
- [Every response says 200](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/en/authentication-session/07-username-enumeration-account-lock.md): the right password spotted by response length

## 🔄 Bug Bounty Pipeline

`JS → BizLogic → Burp → Report` flow.
**Golden rule:** the AI never confirms a bug; the red block is always the
manual check.

**Where the data goes:** the `vdp-*` profiles run locally only. The cloud
ones are just `tutor-cloud`, `git-assistant` and `ia-locale`
([preset table](docs/en/local-stack.md)).

```mermaid
flowchart TB
  IN["JS Bundle / OpenAPI<br/>(recon_filter.py)"]
  JS["vdp-jsrecon<br/>6 categories · ctx 16k"]
  BL["vdp-bizlogic<br/>12 patterns · ctx 8k"]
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

## 📦 What's here (and why)

**Related project:** [appunti-bugbounty](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty),
IT/EN write-ups of PortSwigger Web Security Academy labs
(Access Control, API Testing, Authentication, Business Logic).

> Use these techniques only on labs, your own accounts, or VDP/BBP
> programs that allow them. See [SECURITY.md](SECURITY.md).

| Path | Role |
| :--- | :--- |
| [`core/`](core/) | 6 `.md` cards (~21.5 KB) indexed in `vdp-core` |
| [`prompts/`](prompts/) | Clean system prompts for local profiles |
| [`scripts/recon_filter.py`](scripts/recon_filter.py) | Zero-dep Python regex pre-filter for JS |
| [`targets/_template/`](targets/_template/) | Empty per-target starter (local copies gitignored) |

| Card in `core/` | Topic |
| :--- | :--- |
| [`ai-llm-agentic-patterns.md`](core/ai-llm-agentic-patterns.md) | AI, LLM, RAG and agentic patterns |
| [`bizlogic-deep-patterns.md`](core/bizlogic-deep-patterns.md) | Business logic in B2B SaaS |
| [`js-openapi-signal-dictionary.md`](core/js-openapi-signal-dictionary.md) | Signal dictionary for JS, OpenAPI and HTTP |
| [`triage-severity-anti-fp.md`](core/triage-severity-anti-fp.md) | Triage, severity and false positives |
| [`report-template.md`](core/report-template.md) | VDP report template ([filled-in sample](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/en/report/sample-business-logic-05.md)) |
| [`pre-submit-checklist.md`](core/pre-submit-checklist.md) | Pre-submission checklist |

## ⚡ Quick commands

```bash
# Clone
git clone https://github.com/piacentilorenzo000-pixel/ai-optimization-lab.git
cd ai-optimization-lab

# Isolate a study target (gitignored automatically)
cp -r targets/_template targets/<program-name>

# Pre-filter a heavy JS bundle before handing it to vdp-jsrecon
python3 scripts/recon_filter.py /path/to/bundle.js --max-per-cat 25
```

## 📖 In depth

| Page | What's inside |
| :--- | :--- |
| 🧭 [Ecosystem Map](docs/en/ecosystem-map.md) | How Open WebUI, Ollama, OpenRouter and scripts connect |
| 💻 [Local stack: Qwen on RTX 4060](docs/en/local-stack.md) | Variables, VRAM/speed curve, the 7 presets |
| 💰 [OpenRouter and cost audit](docs/en/openrouter-costs.md) | Settings, call logs, before and after |
| 🧩 [Gemini skills for token savings](docs/en/gemini-skills.md) | Reusable instructions and 4 rules to waste fewer tokens |
| 🤖 [From Gemini to Claude Pro](docs/en/claude-code.md) | Claude Code, skill development and how I learned |
| 🚀 [Native `OpenWebUI.exe` launcher](docs/en/openwebui-launcher.md) | The C# wrapper for Windows |
| 🐞 [Bugs caught and limits](docs/en/bugs-and-limits.md) | Fixed bugs and limits of the local model |

---

<div align="center">

Personal study project, on consumer hardware. ·
**License: [MIT](LICENSE)**

</div>
