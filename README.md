# AEGIS: payment scam interception agent

Kurukshetra 2.0, PS09: Agentic Guardian for Real-Time Payment Scam Interception.

AEGIS sits between "Pay" and the money leaving. It reads the payment, runs checks, explains its score, and then allows, asks for verification, holds, or blocks. Rule 0: no money moves while risk is unresolved.

Live demo: see the GitHub Pages link on this repo.
Run locally: open `index.html`. No install, no backend, works offline.

## What it does

| PS09 requirement | Where it is |
|---|---|
| Payment simulation interface | Left panel: payee, amount, time, request text, live-call and remote-access toggles, 4 one-click scenarios |
| Transaction-risk analysis | 7 signals: recipient history, account age, registered-name match, scam reports, amount anomaly, request language, session context, plus a coercion-pattern rule |
| Rule-based and LLM reasoning | Rules decide. Optional Gemini second opinion can only raise risk (max +15), never lower it |
| Recipient verification workflow | Registry lookup, account age, two required confirmations, optional Rs 10 test payment. Verified payees become trusted |
| Risk score and category | Dial 0-100 with Safe / Needs verification / Suspicious / High-risk |
| User confirmation step | Typed confirmation for overrides (`PAY ANYWAY`, `REVIEW`) |
| Pause / block mechanism | HOLD with cooling-off timer. BLOCK is automatic and is never released by the agent, only sent to a human reviewer |
| Explainable alerts | Scam cues highlighted in the text, matched scam playbook, per-signal points, and "what would change the verdict" counterfactuals |
| Audit history | SHA-256 hash-chained ledger, Verify chain, Tamper test, JSON export |

Extras: live policy sliders (thresholds, cooling-off, auto-approve), built-in self-test of the 4 scenarios, mobile layout.

## 2-minute demo script

1. (0:00) "Every UPI scam works because the victim pays before anyone checks. AEGIS checks first." Point at Rule 0 in the header.
2. (0:15) Scenario 1, Mom, Rs 1,500. Pay. Score 0, stamp ALLOW. "Trusted payee, normal amount, no friction. The agent decided alone."
3. (0:35) Scenario 2, new recipient Rahul. Score 34, VERIFY. Show the registry lookup, tick both boxes, send the Rs 10 test, then confirm. "Human in the loop, and he is now trusted." Pay him again: auto-approved.
4. (1:00) Scenario 3, fake electricity officer. Score 69, HOLD. Show highlighted words in the message and the matched playbook. "Pay anyway" is locked until the cooling-off ends, then needs a typed confirmation. Click "Cancel and report".
5. (1:25) Scenario 4, guaranteed-returns trading with a remote-access app at 2 AM. Score 100, BLOCK. Balance did not change. Show the counterfactual box: "Without X the score drops to...".
6. (1:45) Right side: Verify chain, then Tamper test to show the ledger catches edits. Drag the Block slider to show policy changes decisions. Click Run 4 scenarios for the self-test.
7. (2:00) Close: "Rules decide, the LLM can only add suspicion, a human releases anything risky, and every decision is explained and logged."

## Honest limits

- Payee registry and scam reports are mock data in the file. The Gemini layer is optional and needs your own key (kept in your browser only).
- Scoring weights are hand-set, not trained.

`aegis-v1.html` is the first version (dark dashboard), kept for reference.
