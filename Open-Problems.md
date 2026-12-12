# Open Problems

This page is the project's honest to-do list. If you want to contribute where
it matters most, pick something here. Each item has code pointers so you can go
straight to the source.

*Snapshot of December 2026, branch `main`. The live list is the
[issue tracker](https://github.com/cno127/o-blockchain/issues); where this page
and an issue disagree, the issue is right.*

Easy entry points (including a no-C++ one) are tagged
[`good first issue`](https://github.com/cno127/o-blockchain/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
Items marked **waits on a decision** need a word from the project lead before
code: they are economic or design choices, not engineering ones.

The order follows
[Why Proof of Work Was Built for Security, Not Speed](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet):
**correctness before throughput.**

---

## The two things that stop the flow today

### A. No user can be verified on a test network
*Issue [#55](https://github.com/cno127/o-blockchain/issues/55) — ready, help wanted*

A user verification needs the signature of an identity provider. The list of
providers a chain starts with (`o_launch_identity_providers`,
`src/consensus/params.h`) is empty on every chain and no command adds one. So
no user becomes a verified user, and everything that needs one is refused
after it: invitations, water prices, exchange rates, validations.

Two separate things are missing. **Who the real providers are** is a design
decision, still open. **A test provider on the local test network only**, with
a key published in the repository, is test equipment and decides nothing: that
is the deliverable of #55, and it unblocks seven steps of the flow tests.

### B. The protocol's own payments cannot be put in a block
*Issue [#16](https://github.com/cno127/o-blockchain/issues/16) — consensus-critical, waits on a decision*

A stabilization payment, an invitation payment or a reward has no input, and a
transaction without input is refused (`bad-txns-vin-empty`). At a height where
a mint is due the validator answers `bad-stabilization-missing`. No mint has
ever happened in a test. Pull request
[#38](https://github.com/cno127/o-blockchain/pull/38) holds the failing tests
that show it.

Waiting on a decision: **the rule for the amount of a mint** (today it is
computed from the outputs of the very block that carries it). Basic income and
planetary restoration payments will use the same carriage.

---

## P0 — Consensus correctness

### 1. Deterministic selection of recipients — fixed, one test missing
*Issue [#3](https://github.com/cno127/o-blockchain/issues/3)*

Fixed on `main`: recipients of a stabilization payment and endorsers are drawn
with a seed made of block data, `SHA256(previous block hash ‖ currency ‖
height)`, from a sorted list of candidates
(`src/consensus/stabilization_helpers.cpp`, `src/consensus/user_consensus.cpp`;
test `o_seeded_draw_tests`).

Still open: a two-node test that mines through a stabilization event and shows
both nodes agree. It cannot be written before item B.

### 2. Validation of stabilization payments — duplicate removed
*Issue #4 closed*

The always-true duplicate validator is deleted. The validator blocks really go
through (`StabilizationConsensusValidator`,
`src/consensus/stabilization_consensus.cpp`) recomputes the expected payments
and compares them. What it has never been shown to do is refuse a block with a
false payment, because no block can carry a payment at all: see item B.

### 3. Durable monetary state — stored; its hash in the block is to do
*Issue [#5](https://github.com/cno127/o-blockchain/issues/5) — waits on item 4*

Done: the stability status of each currency is stored in a database,
recomputed when a block joins the chain and undone when it leaves
(`src/consensus/o_block_undo.cpp`; test `o_monetary_state_tests`). The three
commands that wrote this state by hand on one node are removed.

To do: commit a hash of that state in the coinbase transaction (the option
chosen), so that two nodes that disagree find out. The byte form of the state
needs whole numbers first: item 4.

### 4. Fixed-point consensus math
*Issue [#6](https://github.com/cno127/o-blockchain/issues/6) — waits on a decision (rounding)*

Deviation, stability ratio and the amount of a mint are computed in `double`
(`src/consensus/stabilization_helpers.cpp`). Floating point is not reproducible
bit for bit across platforms and compilers, which is unacceptable where coin
issuance is sized.
*Direction:* whole-number arithmetic with explicit scaling. Keep the **signed**
deviation: whether the peg ever corrects downward (a burn path) is an open
economic question, and the code should not erase the sign.

### 5. O state and block reorganisations — done
*Issue #15 closed*

The identity and measurement databases are written when a block joins the
chain and undone from a per-block journal when it leaves; a refused block and
a block that is only being checked write nothing (test
`o_state_on_accept_tests`).

### 6. Measurements are stored without a signature check
*Issue [#19](https://github.com/cno127/o-blockchain/issues/19) — ready*

`src/consensus/o_tx_validation.cpp` still carries `TODO: Validate signature`
on the water-price, exchange-rate and validation paths, and stores a
measurement as validated with full confidence. An invitation is never marked
used, so it can be replayed. (The two signatures of a user verification, the
user's and the provider's, are checked.)

### 7. Money unit — decided, audit to do
*Issue [#22](https://github.com/cno127/o-blockchain/issues/22) — ready*

Decided: **100 units per O**, two decimal places, in every O currency. The
scale inherited from Bitcoin (100,000,000 units) is still what several
commands display. To do: the list of every place an amount is shown or range
checked, and a test that the display matches the unit.

### 8. Mainnet genesis block
*Issue [#27](https://github.com/cno127/o-blockchain/issues/27) — decided: it waits*

The mainnet genesis block has a placeholder nonce and does not pass its own
proof-of-work check. About 30 inherited unit-test programs fail for this one
cause. Decided: the genesis is not mined until the first users are fixed.
Raised with it and not settled: how a miner's earnings relate to difficulty as
hardware changes.

---

## P1 — Definitions the architecture depends on

### 9. What is "transaction volume"?
*Issue #7 closed (decided)*

Decided: volume is what Layer 1 carries, per currency; no figure reported by
Layer 2 enters the mint formula. Not implemented:
`GetTransactionVolumeInCurrency` (`stabilization_helpers.cpp`) is still a
placeholder that takes 10% of a block's value, and whether change counts
(gross or net) must be written down as a consensus rule. Tied to items B and 10.

### 10. Multi-currency outputs in the live path
*Issue [#8](https://github.com/cno127/o-blockchain/issues/8) — blocked*

`CMultiCurrencyTxOut` exists and is not used: every Layer 1 amount is a
single-currency amount. Before it is wired in, its transaction hash must cover
every currency amount (today two transactions that differ only in their
non-Bitcoin amounts would share an id). Until then "142 currencies on one
chain" is a design, not a property of the code.

### 11. Currency-exchange commands
*Issue [#21](https://github.com/cno127/o-blockchain/issues/21) — waits on a decision*

`exchangecurrency` always fails. `getcrossocurrencyrate` computes its answer from a
table of fiat rates written in the source, not from a measured rate. Whether an exchange is
a swap between two holders or a burn and a mint is not decided.

---

## P2 — Measurement security (article: [Measurements Without Oracles](https://hackernoon.com/how-to-secure-accurate-measurements-in-a-decentralized-system-without-oracles))

What exists: invitation-gated submissions, expiry, per-currency targets,
Gaussian-weighted aggregation with confidence tiers
(`src/measurement/measurement_system.h`). None of it can be exercised end to
end before item A.

### 12. Stratified, objective-driven invitation sampling
*Issue [#9](https://github.com/cno127/o-blockchain/issues/9)*

"Who is asked is part of the security model": strata by geography and
jurisdiction, invitation probability driven by the shortfall, adaptive volume
when few answer. Current selection is closer to a uniform draw.

### 13. FX-triangle consistency ("impossible worlds" detection)
*Issue [#10](https://github.com/cno127/o-blockchain/issues/10) — good first issue*

Cross-rate closure checks within a tolerance, flags for correlated submissions
from tight clusters. Not implemented.

### 14. Indirect integrity for regions that cannot be measured
*Issue [#11](https://github.com/cno127/o-blockchain/issues/11)*

When a currency cannot be measured directly (crisis, censorship, too few
reporters), derive an implied value from measured foreign legs, publish it
with an honest uncertainty band, and let later direct samples challenge it.

---

## P3 — Layer 2: the shared multi-currency payment executor

The chosen architecture: one conservative Layer 1 for monetary policy and
settlement; one **shared, account-based, deterministic payment executor** for
retail volume, with a payment and its conversion as one operation.

A [prototype](Layer-2-Prototype) is in the tree. It was built ahead of the P0
items on a decision of November 2026, as test equipment on test credits, to
give a wallet and a merchant something to talk to. The rule of the article
stands for anything that carries value: **no Layer 2 with value before the P0
items pass adversarial multi-node tests.**

| # | Work | State |
|---|---|---|
| 15 | Deterministic executor: byte form, ordering, replay | prototype, with replay tests |
| 16 | A payment with conversion as one state transition | prototype: a swap with an account that agreed to convert, at rates the batch carries |
| 17 | Who makes the batches, how that party is chosen, replaced, and held to account | not started; the prototype has one maker and its announcements are not signed |
| 18 | Data availability: who stores the bytes, how retrieval is guaranteed | not started |
| 19 | Link to Layer 1: deposits, withdrawals, the state root posted to the chain, exits enforced | not started; a deposit is a test credit |
| 20 | Benchmarks with published conditions | none; only after 17 to 19 |

---

## P4 — Testing and tooling (good entry points)

*Issue [#24](https://github.com/cno127/o-blockchain/issues/24) — good first issue*

21. **Shorten the list of known failing tests.** CI passes when nothing fails
    outside `ci/known_failing_unit_tests.txt` (50 names, grouped by cause).
    Each name removed with its fix is a contribution. See the
    [Testing Guide](Testing-Guide).
22. `o_rpc_tests.cpp` is not built: its cases call commands that do not exist.
23. A sanitizer job in CI.
24. Seven commands are written in `src/rpc` and never registered
    (`registeruser`, `getuserstatus`, `listverifiedusers`, `getuserstats`,
    `submitendorsement`, `doescountryrequirekyc`,
    `getallowedverificationmethods`).
25. Per-currency conservation tests: no O is created or destroyed except by a
    defined issuance event ([#10](https://github.com/cno127/o-blockchain/issues/10)).
26. Monetary simulation: does incentive-based stabilization hold the peg under
    adversarial actors, thin liquidity, coordinated deviation?
    ([#12](https://github.com/cno127/o-blockchain/issues/12) — no blockchain
    skills needed, this is data science.)
27. Mobile REST API: remaining routes
    ([#20](https://github.com/cno127/o-blockchain/issues/20)).

---

## P5 — Basic income and planetary restoration

Both have their rules written as tested arithmetic, called by nothing in the
node. Both wait on item B for carriage and on item A for real recipients, and
both carry a list of readings awaiting a decision.

- [Basic income: what is coded](Basic-Income-Implementation) — issue
  [#48](https://github.com/cno127/o-blockchain/issues/48)
- [Planetary restoration: what is coded](Planetary-Restoration-Implementation) —
  issue [#52](https://github.com/cno127/o-blockchain/issues/52)

---

## How to claim a problem

Comment on the issue with your approach in a few sentences, and start. Design
discussion happens in the issue; pull requests are welcome at any stage —
failing tests and written analyses are contributions too. See
[Contributing](Contributing).
