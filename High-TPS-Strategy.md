# High TPS Strategy (superseded)

<!-- status-2026-12 -->
> **Historical note, kept for the record.** It describes the project at an earlier date and is not maintained. For the current state see [Home](Home) and [Open Problems](Open-Problems).
>
> Every throughput, capacity and cost figure on this page is an estimate or a target. Nothing here was measured. Shortening the block time or enlarging blocks is not the plan: see [Scalability Overview](Scalability-Overview).

> ⚠️ **This page is superseded.** Earlier drafts here explored shortening block
> time (down to 1–2 seconds) and multiplying block size. After analysis, that
> direction was **rejected**: it trades decentralization and reorg-safety for
> throughput and still falls orders of magnitude short of a global payment
> target.

The current, published scaling architecture is:

- **Layer 1 stays conservative** (10-minute PoW) — monetary policy, issuance,
  settlement, and payment-state commitments only.
- **Retail throughput moves to one shared, account-based multi-currency
  Layer 2 executor** with deterministic replay and atomic FX, settling batched
  commitments to L1.
- **Correctness before throughput** — no L2 implementation before the open L1
  consensus items are fixed and tested multi-node.

Read the full reasoning:

- Wiki: [Scalability Overview](Scalability-Overview)
- Article: [Why Proof of Work Was Built for Security, Not Speed](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet)
- Repo design doc: `doc/o-global-payments-architecture-v1.md`
- Want to help build it? → [Open Problems](Open-Problems)
