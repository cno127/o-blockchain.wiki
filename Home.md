# Welcome to the O Blockchain Wiki

> An open-source experiment: can a currency stay stable by measuring the price of water?
> **Status: early-stage prototype. We are looking for contributors, not customers.**

## What this project is

O is a research prototype of a **water-price-calibrated stablecoin**, built as a
Bitcoin Core fork by [O International](https://o.international), a French
nonprofit (association loi 1901). Nothing is for sale. There is no token sale,
no presale, no investment product — just code, an economic idea, and a list of
genuinely hard problems.

The idea in three sentences:

1. **1 O = the local price of one liter of potable water**, per currency zone
   (142 O-currencies: O_USD, O_EUR, O_JPY, …).
2. Randomly invited, verified humans **measure** water prices and observed
   exchange rates; the protocol publishes reference rates from those measurements.
3. Nobody is forced to follow the reference rate — but when actors drift from it,
   the protocol **mints coins for participants who stay aligned**, diluting those
   who don't. *The offender's sanction is the reward of the offended.*
   An incentive, not an order.

The full economic reasoning lives in the
[article series](https://o.international) — start with
[Why Proof of Work Was Built for Security, Not Speed](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet)
(the scalability architecture) and
[How to Secure Accurate Measurements Without Oracles](https://hackernoon.com/how-to-secure-accurate-measurements-in-a-decentralized-system-without-oracles)
(the measurement design).

## Where the code actually stands (honest version)

*Snapshot of December 2026, branch `main`. Every "works" below is checked by a
test that runs in CI; every "does not" links to its issue.*

The codebase is a fork of Bitcoin Core (the tree identifies itself as
development version 29.99); the O-specific code is under `src/consensus/`,
`src/measurement/`, `src/o_*/`, `src/primitives/o_*` and `src/rpc/o_*`. It builds on
Linux and runs on a local test network (regtest) of several nodes. There is no
public network, no coin, and the mainnet genesis block is not mined.

**What works**

- An O message (user verification, water price, exchange rate, validation,
  invitation) is signed by the wallet, relayed, mined and read by the other
  nodes.
- The identity and measurement databases follow the chain: written when a
  block joins it, undone when the block leaves, untouched by a refused block.
- Network-agreed draws (stabilization recipients, endorsers) are seeded from
  block data.
- The stability status of each currency is stored and recomputed block by
  block.
- Every O public key carries an algorithm byte; an identity provider's approval
  needs a secp256k1 and an ML-DSA-44 (post-quantum) signature.
- A [Layer 2 prototype](Layer-2-Prototype): one shared multi-currency payment
  state with signed operations, on test credits.
- The rules of [basic income](Basic-Income-Implementation) and of
  [planetary restoration](Planetary-Restoration-Implementation) as tested
  arithmetic. No node code calls them; no coin is created.
- CI is green on `main`, meaning: no test fails outside a tracked list of known
  failures. See the [Testing Guide](Testing-Guide).

**What does not work** (the first two stop the whole flow)

- **No user can be verified.** A verification needs an identity provider's
  signature and no provider exists on a test network
  ([#55](https://github.com/cno127/o-blockchain/issues/55)); who the real
  providers are is not decided. Invitations, measurements and validations are
  refused after that point.
- **No stabilization payment can be put in a block**
  ([#16](https://github.com/cno127/o-blockchain/issues/16)). No mint has ever
  happened in a test.
- A measurement is stored without checking its signature
  ([#19](https://github.com/cno127/o-blockchain/issues/19)).
- The size of a mint is computed in floating point
  ([#6](https://github.com/cno127/o-blockchain/issues/6)).
- The multi-currency output type exists but every Layer 1 amount is still a
  single-currency amount
  ([#8](https://github.com/cno127/o-blockchain/issues/8)).
- The Layer 2 prototype has no link to Layer 1, no proof of its state and no
  data-availability rule.

Every one of these is written up with code pointers in
**[Open Problems](Open-Problems)** — which is exactly where to look if you want
to contribute something that matters.

## Why contribute?

Because the unsolved problems are real distributed-systems problems, not
plumbing:

- **Deterministic randomness** — network-agreed sampling of reward recipients
  from consensus data only.
- **Durable consensus state** — committing monetary state to the chain so
  restarts and reorgs are safe.
- **Measurement security** — stratified sampling across jurisdictions,
  FX-triangle consistency checks, honest uncertainty when a region can't be
  measured.
- **A shared multi-currency Layer 2** — account-based deterministic executor
  with atomic FX across 142 currencies, settling commitments to L1.
- **Data availability at scale** — if payments batch off-chain, who stores the
  bytes and how are exits enforced?
- **Monetary simulation** — does incentive-based stabilization actually hold
  the peg under adversarial market behavior? Break it in a model before
  reality does.

If you work on consensus, payment systems, DA, zero-knowledge proofs, FX,
distributed systems or monetary simulation: **challenge the design.** Clone the
repo. Break the assumptions. Write a failing test. Propose a better rule.

→ **[Contributing](Contributing)** · **[Open Problems](Open-Problems)** ·
[Issues](https://github.com/cno127/o-blockchain/issues)

## Quick navigation

### Start here
- [Open Problems](Open-Problems) — the honest to-do list, with code pointers
- [Contributing](Contributing) — how to get a change merged
- [Installation](Installation) · [Testing Guide](Testing-Guide) — build, run a local network, read the test results
- [RPC Commands](RPC-Commands) — generated from the node's own help

### What the code holds today
- [Layer 2 Prototype](Layer-2-Prototype)
- [Basic Income: what is coded](Basic-Income-Implementation)
- [Planetary Restoration: what is coded](Planetary-Restoration-Implementation)

### How it's designed
*These pages were written in 2025 and describe the intended design. Each says
at its top how it stands against the code.*

- [Architecture Overview](Architecture-Overview) — system map
- [Stabilization System](Stabilization-System) — the incentive mechanism
- [Measurement System](Measurement-System-Overview) — water-price calibration
- [Invitation System](Invitation-System) — who gets asked, and why that's security
- [Transaction Types](Transaction-Types) — O-specific transactions
- [Currency Coverage](Currency-Coverage) — the 142 O-currencies

### Scaling (design, not benchmarks)
- [Scalability Overview](Scalability-Overview) — L1/L2 split, why we don't just
  shrink block time
- [Transaction Volume Analysis](Transaction-Volume-Analysis) — how big global
  payments actually are

### The goals (the reasoning; see "what is coded" above for the code)
- [Universal Basic Income](Universal-Basic-Income)
- [Climate Change Solution](Climate-Change-Solution)
- [Immigration Impact](Immigration-Impact)

## Key parameters (current prototype)

| Parameter | Value | Notes |
|---|---|---|
| Base | Bitcoin Core fork (development version 29.99) | C++, MIT license; binaries keep their upstream names |
| Block time | 10 minutes | conservative on purpose — see [article 19](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet) |
| Consensus | PoW (hybrid PoW/PoB explored) | |
| O-currencies | 142 | one per national currency + O_ONLY |
| Money unit | 100 units per O | two decimal places, in every O currency (decided December 2026) |
| Measurements | invitation-gated, 50–300/currency/day target | Gaussian-weighted aggregation |
| Retail throughput | **not an L1 goal** | a shared multi-currency Layer 2; a prototype exists, nothing is measured |

No marketing TPS. No claim that a prototype already carries the world.
Throughput numbers will be published **with their conditions** when there is
something real to measure.

## Community

- **Website**: [o.international](https://o.international)
- **Email**: support@o.international
- **Repo**: [github.com/cno127/o-blockchain](https://github.com/cno127/o-blockchain)

---

*O International is a nonprofit (association loi 1901). Code is MIT-licensed.
Nothing here is for sale.*

**Last updated:** 2026-12-12
