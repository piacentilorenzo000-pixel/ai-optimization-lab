# Errori trovati e limiti

**Italiano** · [English](en/bugs-and-limits.md) · [Torna al README](../README.md)

<details>
<summary><b>Apri: bug di configurazione risolti in questi giorni</b></summary>

| Errore | Causa |
| :--- | :--- |
| Input cloud >3K tok | Dump Modelfile + Apache 2.0<br>**Fix applicato:** Solo blocco `SYSTEM` |
| `presence_penalty: 1.5` | Penalizza nomi/CWE identici<br>**Fix applicato:** Impostato a `0` |
| `"4096"` stringa `tutor-8k` | Cast errato export/PS<br>**Fix applicato:** Convertito `int` in Python |
| Web/Img/Vid ON di default | Preset nuovi ereditano `true`<br>**Fix applicato:** Script verifica `false` |
| `localhost` lento in .NET | Timeout fallback IPv6<br>**Fix applicato:** Probe `127.0.0.1` / `::1` |

</details>

<details>
<summary><b>Apri: onestamente dove il modello locale sbaglia ancora</b></summary>

- **Test SaaS sintetico** (checkout + finalize + copilot RAG + `pk_live_`):
  ha azzeccato `discount_pct`, `/finalize` (`status: "approved"`),
  `org_a`, `document_ids / model` e scartato `pk_live_`, ma ha perso la
  race (`CWE-362`) su `credits_added` senza `Idempotency-Key`, i campi
  `unit_price / currency`, e ha sottostimato un cross-tenant BOLA come
  *Medio*.
- **Attrito RAG IT/EN:** `all-MiniLM-L6-v2` fatica mescolando italiano e
  keyword inglesi; se mancano citazioni, richiama `#vdp-core` a mano.
- **Regola d'oro:** un `200 OK` non dimostra nulla finché non lo verifichi
  in Burp Repeater.

</details>
