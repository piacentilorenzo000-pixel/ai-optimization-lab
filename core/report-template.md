# Template Report VDP

## Title
[<Classe>] <Azione / Impatto> su <Endpoint o Feature>

## Severity & Rationale
- Severity proposta: <Critical/High/Medium/Low>
- Impatto reale (finanziario / tenant isolation / authz / integrità):

## Summary
2-3 righe secche sull'invariante di business violata e sulla causa radice.

## Steps to Reproduce
1. Prerequisiti (es. 2 account di test: Org A Admin, Org B User)
2. Richiesta baseline vs richiesta modificata
3. Risultato atteso vs risultato effettivo

## HTTP Proof of Concept (sanitizzato)
~~~http
<REQUEST/RESPONSE SENZA COOKIE O TOKEN REALI>
~~~

## Impact
Cosa può fare un attaccante reale rispettando la gravità effettiva (senza esagerare).

## Remediation
Fix lato server concreto (validazione invariante, vincolo DB, RBAC, atomicity).
