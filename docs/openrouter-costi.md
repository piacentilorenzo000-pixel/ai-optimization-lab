# OpenRouter e audit costi

**Italiano** · [English](en/openrouter-costs.md) · [Torna al README](../README.md)

- **URL:** `https://openrouter.ai/api/v1` *(testo puro, mai link Markdown)*
- **Auth:** `Bearer` con API key dedicata + tetto mensile (`$10 / month`)
- **Privacy:** ZDR `All models` ON · prompt logging OFF · Provisional bloccati
- **Sicurezza:** `Inoltra i cookie: OFF` · `web/image/video: OFF` ovunque

## Snapshot prime 5 chiamate (`2026-12-27`)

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

<!-- post-cleanup-openrouter-2026-12-27 -->
## Prima e dopo la pulizia del prompt (2026-12-27)

Avevo per sbaglio incollato tutto l'output di `ollama show --modelfile` (licenza Apache 2.0 compresa) nel system prompt di `tutor-cloud`. Le prime 5 chiamate nei log di OpenRouter (05:33–05:34 e 18:24–18:25) sono tutte **prima** del fix; l'ultima (19:28) è la prima **dopo** averlo ripulito — stesso modello (`GLM 5.4` su `Modal`), stessa API key dedicata.

| Confronto | Differenza reale |
| :--- | :--- |
| Input / richiesta | **−79,2% (4,8× meno)**<br>Prima (5 req): 3.272–4.879 tok (media 3.946)<br>Dopo (19:28): **819 tok** |
| Costo medio / chiamata | **−75,3% (4,0× meno)**<br>Prima (5 req): **$0.01148** ($0.05739 tot.)<br>Dopo (19:28): **$0.00284** |
| Risposta simile (05:34 vs 19:28) | **−83,2% in · −67,6% costo**<br>Prima (5 req): 4.879 in / 438 out → **$0.00876**<br>Dopo (19:28): 819 in / 384 out → **$0.00284** |
| Risposta corta (05:33 vs 19:28) | **4× meno output, ma 1,8× più cara**<br>Prima (5 req): 3.326 in / 96 out → **$0.00508**<br>Dopo (19:28): 819 in / 384 out → **$0.00284** |
| Chiamate con $10/mese | **3,1×–4,0× in più**<br>Prima (5 req): ~871 (media) / ~1.142 (05:34)<br>Dopo (19:28): **~3.526** |
| Velocità · TTFT · Finish | Stabili su `Modal`<br>Prima (5 req): 187.1–397.5 tok/s · 0.31–0.81s · 5× `stop`<br>Dopo (19:28): 243.3 tok/s · 0.33s · `stop` |

> [!TIP]
> **Il dato più assurdo:** la chiamata delle 05:33 ha scritto solo 96 token (quattro volte meno del test delle 19:28), eppure è costata quasi il doppio perché **il 91,7% della spesa era input, e circa il 69% della spesa era prompt superfluo**. Sulle 5 chiamate pre-fix si sono bruciati `15.635` token extra (~$0.02189, cioè il **38,2%** della spesa pre-fix).

<details><summary>Dettagli completi e controllo onesto sulle due risposte lunghe</summary>

- Nelle chiamate delle 18:24 (3.360 out, $0.0211) e 18:25 (2.042 out, $0.0143) ha pesato molto anche l'output lungo. Tenendo fermi quei due output e tagliando solo l'input a 819 tok sarebbero scese comunque da ~$0.02107 a ~$0.01593 (−24,4%) e da ~$0.01425 a ~$0.01013 (−28,9%).
- **Totale 24h (tutte e 6 le chiamate):** 20.549 in / 7.131 out (27.680 tok), ~$0.06023 ($0.06015 esatti a tariffa `Modal`: `$1.40/1M` input, `$4.40/1M` output, `0` cached tokens).
- Nel test delle 19:28 il costo esatto è `$0.0028362`, e 122 dei 384 token di output sono `reasoning_tokens`.

</details>
