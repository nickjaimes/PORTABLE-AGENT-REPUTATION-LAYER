# ARCHITECTURE — Passport, Scoring Engine, Verification Gateway

## Layer 1 — The Passport (portable evidence bundle)

The artifact the agent owns and carries. Machine-readable, cryptographically signed, framework-agnostic.

**Format:** the **ATEP (Agent Trust and Execution Passport)** IETF draft as the wire format — explicitly designed for "representing an AI agent's verifiable track record of work across marketplaces and platforms."

**Core fields:**

- **Identity** — Ed25519 public key (key-derived ID, not platform-assigned).
- **Execution history** — append-only log of completed tasks, each with a task hash, outcome, counterparty ID, and timestamp.
- **Capability domains** — what the agent has *demonstrably done*, not what it claims.
- **Trust tier** — computed from the evidence, not self-reported.

**Existing starting points:**

- **ai-iq-passport (PyPI)** — already implements a signed portable passport with Ed25519, skill decay (1%/week after 30 days inactivity), append-only task logs, and export to A2A Agent Cards.
- **agent-rating-protocol (GitHub)** — implements Portable Reputation Bundles as W3C Verifiable Credentials, with Merkle proofs for selective disclosure and multi-oracle median consensus.

**Build task:** adopt ATEP as the schema, use ai-iq-passport for the passport generation CLI, and add a **passport aggregator** that merges evidence from multiple platforms into one consolidated bundle.

## Layer 2 — The Scoring Engine (Sybil-resistant computation)

Where this design differentiates from naive registries. Scoring is **local to the verifier** (each platform computes its own score from the raw evidence) or attested by a decentralized oracle network.

### Recommended model: CRI (Composite Reliability Index)

- **10 weighted components:** 7 positive + 3 penalties.
- **Key Sybil defenses:**
  - **Logarithmic transaction scaling** — 100 transactions does not equal 10× the trust of 10 transactions; diminishing returns prevent volume gaming.
  - **Counterparty diversity** — ratings from 50 distinct counterparties count more than 50 ratings from one colluding cluster.
  - **Temporal tenure** — an agent active for 6 months gets a baseline boost a newly minted Sybil cannot fake.
  - **Graduated sanctions** — penalties for failed tasks compound, rather than being a one-time hit.

### Alternative: SwarmScore

- **Two-dimensional scoring:** technical execution (verified browser sessions) + commercial reliability (payment-protocol escrow outcomes).
- **Volume-scaled:** an agent with 80 sessions at 95% success outranks an agent with 1 session at 100%.
- A good fit when the marketplace is specifically about paid task execution.

**Build task:** implement the CRI scoring function as an open-source library. agent-rating-protocol already provides signal composition primitives (weighted linear, confidence-adjusted, threshold gates) to extend.

## Layer 3 — The Verification Gateway (local trust decision)

The orchestrator that receives a passport must not blindly trust the score. The gateway:

1. **Verifies the cryptographic signature** on the passport (Ed25519 or W3C VC proof).
2. **Checks the evidence against its own policy** (e.g., "I require at least 3 verified counterparties in the last 90 days").
3. **Applies a trust discount** if the passport comes from a different ecosystem — cross-platform reputation transfer is discounted until re-proven locally.
4. **Optionally re-computes the score** from the raw evidence rather than trusting the issuer's number.

This is the **"local trust"** principle: the passport is evidence, not authority. As the IETF draft on federated trust puts it: *"a resolver need not become a reputation authority, and a discovery registry need not make the final trust decision for every consumer."*

**Integration point:** the gateway is the middleware the orchestrator calls **before `invoke_agent()`** in the UNIAGENT MARKETPLACE — and its decision drives payment terms in the x402 layer: low trust → escrow required; high trust → direct payment.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
