# OpenRouter and cost audit

[Italiano](../openrouter-costi.md) · **English** · [Back to the README](../../README.en.md)

- **URL:** `https://openrouter.ai/api/v1` *(plain text, never a Markdown link)*
- **Auth:** dedicated `Bearer` API key with a monthly cap (`$10 / month`)
- **Privacy:** ZDR `All models` ON · prompt logging OFF · Provisional blocked
- **Security:** cookie forwarding `OFF` · `web/image/video: OFF` everywhere

## First 5-call snapshot (`2026-12-27`)

| Metric | Observed value |
| :--- | :--- |
| Model / Provider | `z-ai/glm-5.4` · `Modal` |
| Tokens / Spend | `26.5K` (`~19.7K` in / `~6.7K` out) · **`$0.06`** |
| Speed / TTFT | `~187–398 tok/s` · `~0.31–0.81 s` |
| Cache hit / Blended | `0.0%` · `$2.16 / 1M` |
| Input per request | **`3,272–4,879 tok`** *(inflated, see below)* |

> [!WARNING]
> **Biggest cost lesson:** pasting full `ollama show --modelfile` into
> `tutor-cloud` included `FROM sha256-...`, `TEMPLATE`, and the entire
> **Apache 2.0 license** (~10k+ chars = ~2,000–2,500+ wasted input tokens
> per message). Always extract `ollama show --system <model>` only.

<!-- post-cleanup-openrouter-2026-12-27 -->
## Before and after cleaning up the prompt (2026-12-27)

I accidentally pasted the full output of `ollama show --modelfile` (Apache 2.0 license included) into `tutor-cloud`'s system prompt. The first 5 calls in my OpenRouter logs (05:33–05:34 AM and 06:24–06:25 PM) are all **before** the fix; the last one (07:28 PM) is the first run **after** stripping it down — same model (`GLM 5.4` on `Modal`), same dedicated API key.

| Comparison | Real delta |
| :--- | :--- |
| Input / request | **−79.2% (4.8× less)**<br>Before (5 req): 3,272–4,879 tok (avg 3,946)<br>After (07:28 PM): **819 tok** |
| Avg cost / request | **−75.3% (4.0× cheaper)**<br>Before (5 req): **$0.01148** ($0.05739 total)<br>After (07:28 PM): **$0.00284** |
| Similar output (05:34 AM vs 07:28 PM) | **−83.2% in · −67.6% cost**<br>Before (5 req): 4,879 in / 438 out → **$0.00876**<br>After (07:28 PM): 819 in / 384 out → **$0.00284** |
| Shortest reply (05:33 AM vs 07:28 PM) | **4× less output, yet 1.8× costlier**<br>Before (5 req): 3,326 in / 96 out → **$0.00508**<br>After (07:28 PM): 819 in / 384 out → **$0.00284** |
| Calls per $10/month | **3.1×–4.0× more calls**<br>Before (5 req): ~871 (avg) / ~1,142 (05:34 AM)<br>After (07:28 PM): **~3,526** |
| Speed · TTFT · Finish | Steady on `Modal`<br>Before (5 req): 187.1–397.5 tok/s · 0.31–0.81s · 5× `stop`<br>After (07:28 PM): 243.3 tok/s · 0.33s · `stop` |

> [!TIP]
> **The wildest row:** 05:33 AM only generated 96 tokens (4× shorter than the 07:28 PM check), yet cost almost twice as much because **91.7% of the bill was input, and about 69% of the bill was avoidable prompt bloat**. Across those 5 pre-fix calls alone, the bloated prompt burned `15,635` extra input tokens (~$0.02189, or **38.2%** of the entire pre-fix spend).

<details><summary>Full breakdown and fair check on the two longer replies</summary>

- The 06:24 PM (3,360 out, $0.0211) and 06:25 PM (2,042 out, $0.0143) calls also had much longer answers. Holding their output constant and swapping only the input to 819 tok would still have cut them from ~$0.02107 to ~$0.01593 (−24.4%) and from ~$0.01425 to ~$0.01013 (−28.9%).
- **24h total (all 6 calls):** 20,549 in / 7,131 out (27,680 tok), ~$0.06023 ($0.06015 exact at `Modal`'s `$1.40/1M` input, `$4.40/1M` output, `0` cached tokens).
- On the 07:28 PM call, the exact cost is `$0.0028362`, and 122 of the 384 output tokens were `reasoning_tokens`.

</details>
