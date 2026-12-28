# Bugs caught and limits

[Italiano](../errori-e-limiti.md) · **English** · [Back to the README](../../README.en.md)

<details>
<summary><b>Open: real issues fixed so far</b></summary>

| Issue | Root cause |
| :--- | :--- |
| Cloud input >3K tok | Modelfile + Apache 2.0 bloat<br>**Fix:** Keep `SYSTEM` block only |
| `presence_penalty: 1.5` | Penalizes exact IDs / CWEs<br>**Fix:** Set to `0` everywhere |
| `"4096"` string `num_predict` | PS/export type mismatch<br>**Fix:** Cast to `int` in Python |
| Web/Img/Vid ON on new presets | UI defaults to `true`<br>**Fix:** Enforce `false` via script |
| Slow `.NET` `localhost` check | IPv6 fallback timeout<br>**Fix:** Probe `127.0.0.1` & `::1` |

</details>

<details>
<summary><b>Open: honestly where the local model still misses</b></summary>

- **Synthetic SaaS test** (checkout + finalize + RAG copilot + `pk_live_`):
  caught `discount_pct`, `/finalize` (`status: "approved"`), `org_a`,
  `document_ids / model` and filtered `pk_live_`, but missed the `CWE-362` race
  on `credits_added` without `Idempotency-Key`, `unit_price / currency`,
  and underrated cross-tenant BOLA as *Medium*.
- **RAG IT/EN friction:** `all-MiniLM-L6-v2` struggles with mixed-language
  queries; manually call `#vdp-core` when citations are empty.
- **Golden rule:** a `200 OK` proves nothing until verified in Burp.

</details>
