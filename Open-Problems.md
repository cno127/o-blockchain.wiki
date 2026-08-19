# Open Problems

This page is the project's honest to-do list. If you want to contribute where
it matters most, pick something here. Each item has code pointers so you can go
straight to the source.

**Every problem below has a tracking issue** — browse them all with the
[`open-problem` label](https://github.com/cno127/o-blockchain/issues?q=is%3Aissue+is%3Aopen+label%3Aopen-problem).
Easy entry points (including a no-C++ one) are tagged
[`good first issue`](https://github.com/cno127/o-blockchain/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

The list follows the order published in
[Why Proof of Work Was Built for Security, Not Speed](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet):
**correctness before throughput.**

---

## P0 — Consensus correctness (blocks everything else)

### 1. Deterministic stabilization recipient selection ⚠️ consensus-breaking
*Tracking issue: [#3](https://github.com/cno127/o-blockchain/issues/3)*

`src/consensus/stabilization_helpers.cpp` (`RandomSample`, ~line 433) uses an
**unseeded** `FastRandomContext` to pick which users receive minted stabilization
coins. Consensus requires every node to regenerate byte-identical stabilization
transactions — with an unseeded RNG each node picks different recipients, so the
chain cannot converge with more than one miner.

*Direction:* seed the draw from consensus data only, e.g.
`SHA256(prev_block_hash ‖ currency_code ‖ height)`, and canonically sort the
candidate set before sampling. The same pattern is now also applied to
endorser selection in `src/consensus/user_consensus.cpp` (decided
consensus-critical — see issue #13, fixed in `04792b4d1e`).

*Great first proof:* write a 2-node regtest that mines through a stabilization
event and asserts both nodes stay in sync. Today that test should FAIL — that
failing test is a valuable contribution by itself.

### 2. Real stabilization validation ⚠️ consensus-breaking
*Tracking issue: [#4](https://github.com/cno127/o-blockchain/issues/4)*

`ValidateStabilizationTransactions` (`stabilization_helpers.cpp`, ~line 465)
currently returns `expected >= 0` — always true. Nodes never check that a
block's stabilization outputs match what the rules say they should be.
*Direction:* recompute the expected stabilization transaction set and compare
byte-for-byte against the block. Depends on #1 (otherwise "expected" differs
per node).

### 3. Durable monetary state ⚠️ consensus-breaking
*Tracking issue: [#5](https://github.com/cno127/o-blockchain/issues/5)*

`src/consensus/stabilization_mining.h` (~lines 201–202): currency stability
status and stabilization history are plain in-memory `std::map`s. They vanish on
restart and are never rolled back on reorg, so nodes can disagree about which
currencies are unstable and since when.
*Direction:* persist to a LevelDB (the codebase already does this for the user
registry — see `o_brightid_db`), add disconnect/undo handling, and commit a
state hash into the block (coinbase or defined OP_RETURN) so divergence is
detectable.

### 4. Fixed-point consensus math
*Tracking issue: [#6](https://github.com/cno127/o-blockchain/issues/6)*

Deviation, stability ratio and the mint amount are computed in `double`
(`stabilization_helpers.cpp` ~lines 117–128, 210–230). Floating point is not
bit-reproducible across platforms/compilers, which is unacceptable in a
consensus path that sizes coin issuance.
*Direction:* integer arithmetic with explicit scaling (e.g. parts-per-million
deviations). Preserve the **signed** deviation — whether the peg ever corrects
downward (a burn path) is an open economic question, and the code should not
silently erase the sign.

### 5. Reorg-safe stabilization records
`RecordStabilizationTransaction` only ever appends. Nothing removes records
when a block is disconnected. Tied to #3.

---

## P1 — Definitions the architecture depends on

### 6. What is "transaction volume"?
*Tracking issue: [#7](https://github.com/cno127/o-blockchain/issues/7)*

**Decided (Aug 2026, see the tracking issue): Bitcoin-style — volume is what
Layer 1 actually carries.** Mint sizing uses real on-chain L1 value per
currency; no L2-reported volume enters the formula (closes the
inflated-volume attack). What remains is implementation:
`GetTransactionVolumeInCurrency` (`stabilization_helpers.cpp` ~line 194) is
still a placeholder returning 10% of a block's total value — the real
per-currency sum is blocked by #7 below (currency-tagged outputs), and the
gross-vs-net-of-change definition must be documented as a consensus rule.

### 7. Multi-currency outputs in the live path
*Tracking issue: [#8](https://github.com/cno127/o-blockchain/issues/8)*

`CMultiCurrencyTxOut` exists (`src/primitives/multicurrency_txout.cpp`) but
stabilization rewards still pay out via legacy single-currency `CTxOut`
(acknowledged in a comment at `stabilization_helpers.cpp` ~line 263). Until the
currency id is part of every output's serialized value — and therefore of the
txid — "142 currencies on one chain" is a design, not a property of the code.

---

## P2 — Measurement security (article: [Measurements Without Oracles](https://hackernoon.com/how-to-secure-accurate-measurements-in-a-decentralized-system-without-oracles))

What exists: invitation-gated submissions, expiry, per-currency targets,
Gaussian-weighted aggregation with confidence tiers
(`src/measurement/measurement_system.h`).

What the design calls for that is not built yet:

### 8. Stratified, objective-driven invitation sampling
*Tracking issue: [#9](https://github.com/cno127/o-blockchain/issues/9)*

"Who is asked is part of the security model": strata by geography/jurisdiction,
shortfall-driven invitation probability, adaptive volume when conversion drops.
Current selection is closer to a uniform draw from the eligible pool.

### 9. FX-triangle consistency ("impossible worlds" detection)
*Tracking issue: [#10](https://github.com/cno127/o-blockchain/issues/10)*

Cross-rate closure checks within tolerance, coordination flags for correlated
submissions from tight clusters. Not implemented.

### 10. Indirect integrity for unmeasurable regions
*Tracking issue: [#11](https://github.com/cno127/o-blockchain/issues/11)*

When a currency lane can't be measured directly (crisis, censorship, too few
reporters), derive an implied value from measured foreign legs, publish it with
an honest uncertainty band ("imputed / low-sample / disputed"), and let later
direct samples challenge it. Currency *disappearance* is handled
(`currency_disappearance_handling.cpp`); graph-based imputation is not.

---

## P3 — Layer 2: the shared multi-currency payment executor

The chosen architecture (see the scalability article and
`doc/o-global-payments-architecture-v1.md` in the repo): one conservative L1
for monetary policy and settlement; one **shared, account-based, deterministic
payment executor** for retail volume, with **atomic FX** across O-currencies,
settling batched state commitments to L1. Payment channels are a possible later
optimization, not the foundation.

Open design work, roughly in order:

11. Deterministic executor spec — transaction format, ordering, replay rules.
12. Atomic multi-currency FX as a single state transition.
13. Data availability — at global scale, even 150–300 bytes/tx is terabytes per
    day. Who stores it, how is retrievability guaranteed?
14. Exit/withdrawal enforcement on L1 — deposit nullifiers, solvency proofs,
    challenge games or validity proofs. A committee signature is a prototype
    device, not a security claim.
15. Benchmarks with published conditions (hardware, topology, failure model) —
    only after 11–14.

**Rule from the article: no L2 implementation before P0 items 1–5 pass
adversarial multi-node tests.**

---

## P4 — Testing & tooling (great entry points)

16. Per-currency conservation tests — assert no O is created or destroyed
    except by defined issuance events.
17. Multi-node regtest harness for stabilization events (see #1).
18. Restart/reorg fuzzing of monetary state (see #3/#5).
19. Monetary simulation — model whether incentive-based stabilization holds
    the peg under adversarial actors, thin liquidity, or coordinated deviation.
    (No blockchain skills needed — this is data science.)

---

## How to claim a problem

Comment on the problem's tracking issue with your approach in a few sentences,
and start. Also tracked but not sectioned above: reorg-safety of stabilization
records ([#5](https://github.com/cno127/o-blockchain/issues/5)), conservation
tests ([#10](https://github.com/cno127/o-blockchain/issues/10)), monetary
simulation ([#12](https://github.com/cno127/o-blockchain/issues/12) — no C++
needed), and the endorser-selection determinism question
([#13](https://github.com/cno127/o-blockchain/issues/13) — **decided Case A /
consensus-critical and fixed in `04792b4d1e`**; wire-up of the seed at the
future call site remains). Design discussion
happens in the issue; PRs welcome at any stage — failing tests and written
analyses are contributions too. See [Contributing](Contributing).
