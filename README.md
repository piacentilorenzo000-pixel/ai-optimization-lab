<div align="center">

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="100%" alt="Imparare a sfruttare e ottimizzare l'IA">
</picture>
</p>

**Prove pratiche con AI locale e cloud:
tuning GPU, Open WebUI, costi su OpenRouter e skill Gemini.**

<p align="center">
  <a href="https://ollama.com"><img src="assets/badges/ollama.svg" height="28" alt="OLLAMA | QWEN3.5:9B"></a>
  &nbsp;
  <a href="docs/stack-locale.md"><img src="assets/badges/vram.svg" height="28" alt="RTX 4060 | 8GB · 100% GPU"></a>
  &nbsp;
  <a href="docs/openrouter-costi.md"><img src="assets/badges/openrouter.svg" height="28" alt="CLOUD | ZDR + CAP $10"></a>
  &nbsp;
  <a href="docs/skill-gemini.md"><img src="assets/badges/skills.svg" height="28" alt="GEMINI | SKILLS"></a>
  &nbsp;
  <a href="LICENSE"><img src="assets/badges/license.svg" height="28" alt="LICENSE | MIT"></a>
</p>

**Italiano** · [English](README.en.md)

</div>

È partito come pipeline Bug Bounty locale. Ora raccoglie anche il lavoro
fatto per capire dove finiscono VRAM, token e soldi e per tenere uno stack
ordinato, privato e veloce su hardware consumer (**RTX 4060 · 8 GB**).

## ⏱️ Se hai 2 minuti

**Quanto costava un errore banale.** Avevo incollato nel prompt anche una licenza intera:

<a href="docs/openrouter-costi.md"><picture><source media="(max-width: 640px)" srcset="assets/charts/cost-phone.svg"><img src="assets/charts/cost.svg" width="100%" alt="−75,3% di costo per chiamata: da $0.01148 (media di 5) a $0.00284 (1 chiamata). Token in ingresso da 3.946 a 819. Tra due risposte simili −67,6%."></picture></a>

[Tutti i numeri e il controllo sulle risposte lunghe](docs/openrouter-costi.md)

**Quanto contesto regge una scheda da 8 GB** prima di rallentare:

<a href="docs/stack-locale.md"><picture><source media="(max-width: 640px)" srcset="assets/charts/vram-phone.svg"><img src="assets/charts/vram.svg" width="100%" alt="Contesto 4096 e 8192: 100% GPU, 5.6 GB, circa 45 tok/s. Contesto 12288 e 16384: in parte su CPU, 6.4 e 6.5 GB, circa 36 tok/s."></picture></a>

[Variabili, tabella completa e preset](docs/stack-locale.md)

**Dove l'AI sbaglia ancora:** l'ho provata su un caso SaaS sintetico e ho scritto [cosa ha trovato e cosa ha perso](docs/errori-e-limiti.md).

**Ultimo passo:** mi sono spostato da Gemini a Claude Pro e ho imparato a usare Claude Code e a sviluppare skill. [Come ho imparato](docs/claude-code.md).

Tre write-up dall'altro repo:

- [Il carrello che torna indietro](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/business-logic/05-low-level-logic-flaw.md): overflow di un intero a 32 bit, conti compresi
- [Dalla v2 alla vecchia v1](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md): parameter pollution in un URL REST, lab Expert
- [Tutte le risposte dicono 200](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/authentication-session/07-username-enumeration-account-lock.md): la password giusta riconosciuta dalla lunghezza

## 🔄 Pipeline Bug Bounty

Flusso colorato `JS → BizLogic → Burp → Report`.
**Regola d'oro:** l'AI non conferma mai una falla; il blocco rosso è
sempre la verifica manuale.

**Dove finiscono i dati:** i profili `vdp-*` girano solo in locale. In cloud
ci sono soltanto `tutor-cloud`, `git-assistant` e `ia-locale`
([tabella dei preset](docs/stack-locale.md)).

```mermaid
flowchart TB
  IN["Bundle JS / OpenAPI<br/>(recon_filter.py)"]
  JS["vdp-jsrecon<br/>6 categorie · ctx 16k"]
  BL["vdp-bizlogic<br/>12 pattern · ctx 8k"]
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

## 📦 Cosa c'è qui (e perché)

**Progetto collegato:** [appunti-bugbounty](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty),
write-up IT/EN dei laboratori PortSwigger Web Security Academy
(Access Control, API Testing, Authentication, Business Logic).

> Tecniche da usare solo su laboratori, account propri o programmi
> VDP/BBP che lo consentono. Vedi [SECURITY.md](SECURITY.md).

| Percorso | Ruolo |
| :--- | :--- |
| [`core/`](core/) | 6 schede `.md` (~21.5 KB) indicizzate in `vdp-core` |
| [`prompts/`](prompts/) | System prompt puliti per i profili locali |
| [`scripts/recon_filter.py`](scripts/recon_filter.py) | Pre-filtro regex (solo stdlib Python) per JS |
| [`targets/_template/`](targets/_template/) | Template vuoto isolato (`.gitignore` protegge i dati) |

| Scheda in `core/` | Tema |
| :--- | :--- |
| [`ai-llm-agentic-patterns.md`](core/ai-llm-agentic-patterns.md) | Pattern AI, LLM, RAG e agenti |
| [`bizlogic-deep-patterns.md`](core/bizlogic-deep-patterns.md) | Business logic nei SaaS B2B |
| [`js-openapi-signal-dictionary.md`](core/js-openapi-signal-dictionary.md) | Dizionario dei segnali in JS, OpenAPI e HTTP |
| [`triage-severity-anti-fp.md`](core/triage-severity-anti-fp.md) | Triage, severity e falsi positivi |
| [`report-template.md`](core/report-template.md) | Template per i report VDP ([esempio compilato](https://github.com/piacentilorenzo000-pixel/appunti-bugbounty/blob/main/report/esempio-business-logic-05.md)) |
| [`pre-submit-checklist.md`](core/pre-submit-checklist.md) | Checklist prima dell'invio |

## ⚡ Comandi rapidi

```bash
# Clona
git clone https://github.com/piacentilorenzo000-pixel/ai-optimization-lab.git
cd ai-optimization-lab

# Isola un target di studio (gitignored in automatico)
cp -r targets/_template targets/<nome-programma>

# Pre-filtra un bundle JS pesante prima di passarlo a vdp-jsrecon
python3 scripts/recon_filter.py /percorso/bundle.js --max-per-cat 25
```

## 📖 Approfondimenti

| Pagina | Dentro trovi |
| :--- | :--- |
| 🧭 [Mappa dell'ecosistema](docs/mappa-ecosistema.md) | Come si collegano Open WebUI, Ollama, OpenRouter e script |
| 💻 [Stack locale: Qwen su RTX 4060](docs/stack-locale.md) | Variabili, curva VRAM/velocità, i 7 preset |
| 💰 [OpenRouter e audit costi](docs/openrouter-costi.md) | Impostazioni, log delle chiamate, prima e dopo |
| 🧩 [Skill Gemini per risparmiare](docs/skill-gemini.md) | Istruzioni riusabili e 4 regole per sprecare meno token |
| 🤖 [Da Gemini a Claude Pro](docs/claude-code.md) | Claude Code, sviluppo di skill e come ho imparato |
| 🚀 [Launcher nativo `OpenWebUI.exe`](docs/launcher-openwebui.md) | Il wrapper C# per Windows |
| 🐞 [Errori trovati e limiti](docs/errori-e-limiti.md) | Bug risolti e limiti del modello locale |

---

<div align="center">

Progetto personale di studio, su hardware consumer. · **Licenza: [MIT](LICENSE)**

</div>
