# Scalability Overview

> **This page reflects the architecture published in
> [Why Proof of Work Was Built for Security, Not Speed](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet).**
> It supersedes earlier wiki pages that proposed shortening block time or
> multiplying block size — that is explicitly **not** the plan.

## The honest starting point

- O today is a Bitcoin Core fork with 10-minute blocks: Layer 1 carries a few
  transactions per second, like Bitcoin. That figure is inherited, not measured here.
- A global transactional currency plausibly needs **hundreds of thousands of
  TPS at peak** — treat that as an engineering headroom target, not a claim.
- **We have not demonstrated that capacity.** No benchmark exists yet, and none
  will be published without its full conditions (hardware, topology, data
  availability, failure model).

The gap is five to six orders of magnitude. No safe change to block time or
block size closes it.

## Why we don't just make L1 faster

Bitcoin's parameters are security decisions, not oversights:

- **Faster blocks** → competing blocks before the network converges → wasted
  work, more reorgs, weaker effective security, and an advantage for large
  miners with fast private links → centralization pressure.
- **Bigger blocks** → more bandwidth, CPU, storage and memory per full node →
  fewer people can validate independently → an open network drifts toward a
  private database run by a few data centers.

A payment system can always buy throughput with centralization.
That is the trade-off O refuses.

**Layer 1 should not carry every cup of coffee.**

## The chosen architecture

Not 142 separate blockchains (that fragments security and liquidity, and turns
every cross-currency payment into a bridge risk). Instead:

### Layer 1 — security, monetary policy, final settlement
Stays conservative (10-minute PoW). Records only what must be globally agreed:

- currency definitions
- water-price and exchange-rate measurements
- reference rates
- authorized issuance and distributions
- deposits and withdrawals
- identity-provider commitments
- payment-layer state commitments

Monetary policy is intentionally slower than retail payments. It needs to be
reproducible and secure, not fast.

### Layer 2 — one shared multi-currency payment executor
Retail payments live in a separate **account-based** payment state:

- transactions ordered in batches; independent nodes replay the same bytes and
  reach the same state
- batch commitments settle periodically to L1
- **one shared state**, because O is multi-currency by design: a customer can
  pay in O_USD while the merchant receives O_EUR — debit, conversion and credit
  must succeed or fail **as one operation**. Atomic FX is not a feature; it is
  part of being a global transactional currency.

### Payment channels: useful later, not the foundation
Lightning-style channels work for repeated bilateral payments, but they require
liquidity management, inbound capacity and monitoring. As the *only* payment
network across 142 currencies they would make global access and large
distributions harder. They can sit on top later.

### Trust, stated honestly
A first payment-layer prototype may use a single sequencer, then a committee.
That is acceptable for testing without real value — but a committee signature
does not prove state transitions are valid. Production requires fraud proofs or
validity proofs, enforceable withdrawals, and a real data-availability design.
At the target scale, even 150–300 bytes per transaction is **terabytes per
day** — DA is a first-order architecture choice, not a storage detail.

## Correctness comes before throughput

Before any scaling work, independent nodes must reach the same monetary result.
That means:

- deterministic stabilization decisions
- fixed-point arithmetic instead of consensus-critical floating point
- durable monetary state that survives restart
- correct rollback during reorgs
- a real multi-currency asset representation
- canonical transaction hashes that include every currency amount
- per-currency conservation tests
- adversarial multi-node testing

None of these are finished — see **[Open Problems](Open-Problems)** for
file-level status and how to help.

## What exists today

- ✅ LevelDB-backed persistent storage for the user registry and measurement
  history (replacing earlier in-memory maps) — a prototype-scale foundation,
  not a proven 8-billion-user system
- ✅ A [Layer 2 prototype](Layer-2-Prototype) (December 2026): the shared
  multi-currency payment state with signed operations, a payment with
  conversion as one operation, one batch maker and followers that re-run its
  batches. Test credits only: no link to Layer 1, no proof of its state, no
  data-availability rule. It was built ahead of the P0 items as test equipment,
  so that the design can be criticised on code.
- ❌ No benchmarks, and several P0 consensus items still open

## The engineering path (in order)

1. Make L1 monetary logic deterministic and reorg-safe
2. Finish the multi-currency settlement representation
3. Build the shared deterministic payment executor
4. Add atomic FX
5. Publish and replay batch data (data availability)
6. Prove withdrawals and state transitions
7. Benchmark the complete system under realistic failures
8. Partition execution only if measurements show it's necessary

No marketing TPS. A direction, a codebase, and a list of hard problems that can
be tested one by one. Want one? → [Open Problems](Open-Problems)
