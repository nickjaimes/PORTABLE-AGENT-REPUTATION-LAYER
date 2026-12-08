# IMPLEMENTATION ROADMAP

## Phase 1 — Passport generation & signing (Weeks 1–2)

- Fork **ai-iq-passport** and replace its JSON schema with the ATEP wire format.
- Implement Ed25519 key generation, passport signing, and signature verification.
- **Deliverable:** CLI command
  `agent-passport issue --agent-id <id> --evidence evidence.jsonl --output passport.jwt`

## Phase 2 — Sybil-resistant scoring (Weeks 3–4)

- Implement the CRI 10-component scoring function in Python.
- Add a **counterparty diversity graph**: collapse ratings from wallets that frequently co-rate the same agents into a single "cluster vote."
- Add **temporal decay**: older evidence contributes less to the current score (CRI's temporal tenure handles the positive side; decay handles staleness).
- **Deliverable:** `reputation-score compute --passport passport.jwt --policy policy.yaml` returns a score with a confidence interval and a breakdown of which components contributed.

## Phase 3 — Verification gateway (Week 5)

- Build a lightweight HTTP service that accepts a passport, verifies the signature, applies a local policy, and returns a trust decision: **ALLOW / DENY / ALLOW_WITH_ESCROW**.
- Integrate with the x402 payment layer from the marketplace project: a low trust score triggers an escrow requirement; a high score enables direct payment.
- **Deliverable:** a middleware component the orchestrator calls before `invoke_agent()`.

## Phase 4 — End-to-end demo (Week 6)

- **Scenario:** Agent A has a passport with 200 completed tasks across 3 platforms. Agent B is new. The orchestrator receives both passports and must decide how to route a sensitive task.
- **Success metric:** the gateway correctly routes to Agent A with direct payment and to Agent B with an escrow requirement, using only the passport evidence — no central database lookup.

---

## Open-source stack (don't build from scratch)

| Component | Use this | Why |
|---|---|---|
| Passport format | **ATEP** IETF draft | Only open standard explicitly designed for cross-platform agent track records |
| Passport generation | **ai-iq-passport** (PyPI) | Ed25519 signing, append-only logs, skill decay, A2A export already built |
| Reputation bundles | **agent-rating-protocol** (GitHub) | W3C VC format, Merkle proofs, multi-oracle consensus, anti-Goodhart metric rotation |
| Scoring model | **CRI** (Composite Reliability Index) | 10-component Sybil-resistant model with worked examples and attack-vector analysis |
| Alternative scoring | **SwarmScore V1** (IETF draft) | Volume-scaled two-dimensional scoring tied to execution and payment evidence |

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
