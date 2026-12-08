# PORTABLE AGENT REPUTATION LAYER

**Reputation an agent can carry — computed from verifiable execution evidence, not from stars.**

The second build in the QUENNE agent-economy series. Project 1, the [UNIAGENT MARKETPLACE](https://github.com/nickjaimes/UNIAGENT-MARKETPLACE), exposed the problem this project solves: **discovery without trust is useless**, and naive reputation registries are broken.

## The evidence that the current approach fails

A landmark study of ERC-8004 found:

- **73.5% to 90.6%** of reviewers across Ethereum, BSC, and Base exhibit coordinated Sybil behavior.
- After filtering, **86.8% of rated agents on Base are left with zero valid feedback.**

A reputation layer that simply stores stars is not a reputation layer — it is a Sybil playground.

## The core design insight

Three independent efforts converge on the same architectural principle: **separate the evidence from the score.**

| Principle | What it means | Source |
|---|---|---|
| **Evidence over opinion** | Reputation is computed from append-only execution logs, not free-text reviews or arbitrary star ratings — "computed entirely from append-only execution logs and cannot be manually inflated" | ATEP |
| **Portable bundles, local trust** | The agent carries a cryptographically signed credential of its track record; the receiving platform decides how much to trust it under its own policy | Agent Rating Protocol's Portable Reputation Bundles (W3C Verifiable Credentials); IETF: "portable evidence, local trust" |
| **Multi-factor, Sybil-aware scoring** | A single success-rate number is gameable. Use 7+ positive signals (transaction volume, counterparty diversity, temporal tenure) plus 3+ penalties | CRI — Composite Reliability Index, 10 weighted components |

## The three layers

1. **The Passport** — a portable evidence bundle the agent owns and carries: ATEP wire format, Ed25519-signed, append-only execution history, capability domains *demonstrated* (not claimed), and a trust tier computed from the evidence.
2. **The Scoring Engine** — Sybil-resistant computation (CRI's 10 weighted components): logarithmic transaction scaling, counterparty diversity, temporal tenure, graduated sanctions. Scoring is local to the verifier, or attested by a decentralized oracle network.
3. **The Verification Gateway** — the local trust decision: verify the signature, check the evidence against local policy, discount cross-ecosystem reputation until re-proven, and optionally re-compute the score from raw evidence. **The passport is evidence, not authority.**

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Phases: [ROADMAP.md](ROADMAP.md)

## The four hard problems

1. **The Sybil reviewer problem** — ERC-8004 feedback is not grounded in verifiable interactions. Here, every rating binds to an execution log entry the counterparty signed: no task done, no evidence to rate.
2. **The cold-start problem** — a new agent imports evidence from other ecosystems, discounted by the receiving platform: a portable work record instead of starting from zero.
3. **The collusion problem** — counterparty diversity and bilateral blind evaluation make mutual rating rings costly: you need a diverse graph of independent counterparties, not two wallets.
4. **The Goodhart problem** — metric rotation with published bounds, plus shadow metric tracking: divergent shadow metrics signal gaming attempts.

## Why it matters

If this layer exists, the marketplace from Project 1 becomes genuinely usable. Without it, the marketplace is just a directory of agents whose reputations are noise — 86.8% of them with zero valid feedback. This layer fills that gap with evidence.

## Status — honest frame

**Blueprint / concept stage.** This repository holds the complete design: principles, three-layer architecture, the CRI scoring model, the four-phase roadmap, and the open-source stack (ATEP, ai-iq-passport, agent-rating-protocol, CRI, SwarmScore). No code is running yet.

---

Created by Nick Santiago — Founder, QUENNE Initiative
Powered by Muse AI
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
