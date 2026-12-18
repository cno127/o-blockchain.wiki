# Open Problems

This page is the project's honest to-do list. If you want to contribute where
it matters most, pick something here. Each item has code pointers so you can go
straight to the source.

*Snapshot of 13 December 2026, branch `main`. The live list is the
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

## What moved in December 2026

Two things stopped the whole flow at the start of the month. Both are done:

- **A user can be verified on a test network.** A node of a test network
  accepts identity provider keys given at start-up
  (`-otestidentityprovider`), and a main network node refuses the option
  (issue #55, closed). Who the real providers are is still not decided.
- **An identity keeps its country and birth currency, and its key can be
  replaced.** A renewal is accepted while the verification runs; the identity
  provider links a new key at most once in 30 days and the old key stops
  counting; a key belongs to one identity, and a key an identity has left is
  never accepted again; a key linked by mistake is corrected once, within 7
  days; an earlier verification sent again is not accepted. Details in the [User Creation Guide](User-Creation-Guide).
- **A stabilization mint can be put in a block.** It travels as extra outputs
  on the miner's reward transaction and every node checks it. See
  [Stabilization: what is coded](Stabilization-Implementation).

With them, the measurement flow walks end to end on two nodes: verification,
invitation, water price, exchange rate, validation.

Also done: **a water price is a price per liter, whatever the bottle.** The
signed message carries the container (a quantity and a unit; the US and the
imperial fluid ounce, pint, quart and gallon are separate units), the node
works out the price of one liter in whole numbers, and the averages read that.
Decided: only one container of 0.9 to 1.1 liters is a measurement, which
covers the usual bottle where sizes are not metric.

## The two things between the code and a working measurement loop

### A. Nobody is invited by the protocol, and nobody is paid for measuring
*Issue [#16](https://github.com/cno127/o-blockchain/issues/16) — rules decided, amounts wait on a decision*

The rules were decided in December 2026: nobody invites; the people asked are
drawn at random from the pool of eligible users; the number sent follows a
target per currency and the measured rate of invitations to measurements; a
measurement is paid once validated; validators are drawn and invited like
measurers, two validations are needed and a third when the two disagree (this
replaced "one no discards" on 15 December); validators are paid, less than the
measurer; the answer time is 24 hours online
and 72 hours offline; someone who holds an unanswered invitation stays in the
draw.

Coded since December 2026:

- The pool of eligible users (verified, verification still running at the time
  of the block, active, born in the currency) and a draw seeded from block
  data, the same on every node (`src/measurement/o_invitation_draw.h`).
- Every block carries its invitations as outputs of the miner's reward
  transaction, drawn from that pool. Every node computes them from the state
  the block before left and refuses a block that carries others
  (`src/measurement/o_block_invitations.h`). Invitations go out at every block
  until the day's number of measurements is reached. Someone who holds an
  unanswered invitation stays in the draw, with no limit per person.
- A currency is invited only from a minimum number of eligible users: 100 on
  the main network, 10 on the test networks (decided December 2026). Under
  it nobody is invited, for the water price or for the exchange rate, so the
  currency has no measurement and is neither minted nor fined. The pool is
  counted at every block. On a local regression network the minimum is 1,
  or what `-ominmeasurerpool=<n>` gives.
- How many a block sends, per currency and per kind of measurement:
  1. what is missing of the 200 measurements wanted in the last 24 hours;
  2. divided by the share of invitations answered. That share is measured on
     invitations whose time to answer is over: those made during the day that
     ended 72 hours before, and how many of them served. Under 20 of them (and
     so for the first four days of a chain) one answer for two is assumed. It
     is never taken above one answer per invitation, nor below one for ten;
  3. less the invitations still out (not served, made in the last 72 hours);
  4. at most 50 per draw and 1,000 per block.

  The share follows a change in how people answer three days late. Where
  nobody answers, a currency has at most 2,000 invitations out for one kind.
  The 200 a day, the 50 and the 1,000 are settings, generous for a test
  network, not decided amounts; the floor of one for ten is decided.
- Nobody invites: an invitation carried by an ordinary transaction is not
  stored and no measurement can use it. The command that built such a
  transaction (`submitinvitetx`) is removed.
- An invitation serves once, and the answer has 24 hours (a link as proof) or
  72 hours (a picture and a place), counted from the block that carried the
  invitation. An invitation is dated by its block, not by what its sender wrote.

Not coded:

- An invitation that runs out unanswered is never removed from the node's
  database.
- The older invitation code (`src/measurement/measurement_helpers.cpp`,
  `SelectUsersForCurrency`, `SelectWeightedRandom`) is still there behind hand
  commands; nothing it makes reaches the chain.
- The list of measurements to pay is a placeholder that is always empty
  (`GetUnrewardedMeasurements`, `src/consensus/measurement_rewards.cpp`).
- The counts the rules need (invitations sent, measurements received) are kept
  in memory or read from the node's clock; they must come from the chain.

The amounts (50 O for a measurement, 10 O and 80 O for a validation in the
code today) are not decided.

### B. A measurement counts without being validated
*Issue [#19](https://github.com/cno127/o-blockchain/issues/19) — ready*

A measurement is stored as validated, with full confidence, the moment it
reaches a block. A validator's yes or no is never read, and a validator is not
chosen: any verified user can validate.

The rule is decided (15 December 2026) and not coded: validators are drawn and
invited by the block, like measurers; they check the link (online) or the
picture (offline); two validations are needed, and a third validator is drawn
when the two disagree; the measurer never validates their own measurement; a
validator has the same time to answer as a measurer and is replaced when the
time runs out; a measurement does not count until it has its validations.

Coded since December 2026:

- A water price, an exchange rate and a validation are refused unless they are
  signed by the key they name (the measurer, the validator), over every field
  of the message (`src/consensus/o_tx_validation.cpp`). Before, the signature
  was carried and never checked, and since every invitation travels in the
  open in its block, anybody could answer anybody's invitation.
- An invitation serves once.
- A reported exchange rate is at most one billion fiat units for one O, the
  ceiling of a water price. A proof and the notes of a validation are at most
  500 bytes, and the currency codes of an exchange rate have 3 to 5
  characters (`src/primitives/o_transactions.h`). The sizes are settings of
  the code, not decided rules.
- A stored rate is read back as it was written (it was cut, not rounded).
- An exchange rate invitation for a currency covers one pair, in one order:
  the O currency into its fiat currency ("OUSD" into "USD"). A rate of another
  pair is not stored and does not use the invitation.

- A measurement is dated by the block that stores it, not by the date its
  sender wrote. That date decides which day and which week the measurement
  counts in.
- What the node reports (averages, recent measurements) is taken at the later
  of the node's clock and the time of the last block it applied: a block may
  be dated ahead of a node's clock.

Not coded, from the review of 13 December 2026: a reported exchange rate is
not compared with the average.

---

## P0 — Consensus correctness

### 1. Deterministic selection of recipients — fixed, one test missing
*Issue [#3](https://github.com/cno127/o-blockchain/issues/3) — ready*

Fixed on `main`: recipients of a stabilization payment and endorsers are drawn
with a seed made of block data, `SHA256(previous block hash ‖ currency ‖
height)`, from a sorted list of candidates
(`src/consensus/stabilization_helpers.cpp`, `src/consensus/user_consensus.cpp`;
test `o_seeded_draw_tests`).

Still open, and possible now that a block can carry a mint: a test with
several nodes that mines through a stabilization event and shows the nodes
agree.

### 2. Validation of stabilization payments — done on one node
*Issue #4 closed*

Every node computes the mint a block should carry and refuses a block that
carries another one, none when one is due, or one when none is due
(`CheckBlockMint`, `src/consensus/o_coinbase_mint.cpp`; test
`o_coinbase_mint_tests`, which alters a block's mint in a dozen ways and reads
the reason for each refusal). The test runs on one node: see item 1.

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

The gap, the stability ratio and the amount of a mint are computed in `double`
(`src/consensus/o_stability.h`, `src/consensus/stabilization_helpers.cpp`).
Floating point is not reproducible bit for bit across platforms and compilers,
which is unacceptable where coin issuance is sized.
*Direction:* whole-number arithmetic with explicit scaling. Keep the **signed**
deviation: whether the peg ever corrects downward (a burn path) is an open
economic question, and the code should not erase the sign.

### 5. O state and block reorganisations — done
*Issue #15 closed*

The identity and measurement databases are written when a block joins the
chain and undone from a per-block journal when it leaves; a refused block and
a block that is only being checked write nothing. If a block's records cannot
be stored or put back, the node stops instead of going on with databases that
no longer match its chain (test `o_state_on_accept_tests`).

Since December 2026 the journal of a block is stored once, before the block's
records are written, instead of once per record; and a journal that is stored
and cannot be read stops the node instead of counting as "no journal".

Left:

- When a disk fails in the middle of an undo, the journal is kept, and nothing
  finishes the undo at the next start.
- Each record is still written, and confirmed by the disk, on its own.
- A journal above 32 MiB cannot be read back (the node stops). A proof is at
  most 500 bytes, so it takes a very large block to reach that size.
- After an unclean stop, blocks are applied a second time on databases that
  already hold later blocks. Whether that can leave two nodes with different
  records is not established (review of 13 December 2026).
- Nothing removes the journal of an old block, or an old invitation.

### 6. Money unit — decided, audit to do
*Issue [#22](https://github.com/cno127/o-blockchain/issues/22) — ready*

Decided: **100 units per O**, two decimal places, in every O currency. The
scale inherited from Bitcoin (100,000,000 units) is still what several
commands display. To do: the list of every place an amount is shown or range
checked, and a test that the display matches the unit.

### 7. Mainnet genesis block
*Issue [#27](https://github.com/cno127/o-blockchain/issues/27) — decided: it waits*

The mainnet genesis block has a placeholder nonce and does not pass its own
proof-of-work check. About 30 inherited unit-test programs fail for this one
cause. Decided: the genesis is not mined until the first users are fixed.
Raised with it and not settled: how a miner's earnings relate to difficulty as
hardware changes.

### 8. Who the identity providers are
*No issue yet — waits on a decision*

A user is verified by an approval signed by an identity provider, with two
signatures (secp256k1 and ML-DSA-44). The list a chain starts with is empty.
A test network gets its providers at start-up; a real network has none. Who
they are, how a key is rotated or revoked, and what a provider must check are
not decided.

---

## P1 — Definitions the architecture depends on

### 9. What is "transaction volume"?
*Issue #7 closed (decided)*

Decided: volume is what Layer 1 carries, per currency; no figure reported by
Layer 2 enters the mint formula. Half done: a coin moved several times inside
one block counts once, and a block's own mint is left out. Not done:
`GetTransactionVolumeInCurrency` (`stabilization_helpers.cpp`) still returns
one tenth of what the block moves, for any currency. A real figure needs
item 10.

### 10. Multi-currency outputs in the live path
*Issue [#8](https://github.com/cno127/o-blockchain/issues/8) — blocked*

`CMultiCurrencyTxOut` exists and is not used: every Layer 1 amount is a
single-currency amount. Before it is wired in, its transaction hash must cover
every currency amount (today two transactions that differ only in their
non-Bitcoin amounts would share an id). Until then "142 currencies on one
chain" is a design, not a property of the code.

### 11. Currency-exchange commands
*Issue [#21](https://github.com/cno127/o-blockchain/issues/21) — waits on a decision*

`exchangecurrency` always fails. Whether an exchange is a swap between two
holders or a burn and a mint is not decided. (The rate itself is decided and
coded: the ratio of the two water prices, test `o_cross_rate_tests`.)

---

## P2 — Measurement security (article: [Measurements Without Oracles](https://hackernoon.com/how-to-secure-accurate-measurements-in-a-decentralized-system-without-oracles))

What exists: submissions tied to an invitation for one kind of measurement and
one currency, expiry judged by the block's time, per-currency targets,
Gaussian-weighted aggregation with confidence tiers
(`src/measurement/measurement_system.h`). Items A and B above come first.

### 12. Stratified, objective-driven invitation sampling
*Issue [#9](https://github.com/cno127/o-blockchain/issues/9)*

"Who is asked is part of the security model": strata by geography and
jurisdiction, invitation probability driven by the shortfall, adaptive volume
when few answer. Nothing is drawn today: see item A.

### 13. FX-triangle consistency ("impossible worlds" detection)
*Issue [#10](https://github.com/cno127/o-blockchain/issues/10) — good first issue*

Cross-rate closure checks within a tolerance, flags for correlated submissions
from tight clusters. Not implemented.

### 14. Indirect integrity for regions that cannot be measured
*Issue [#11](https://github.com/cno127/o-blockchain/issues/11)*

When a currency cannot be measured directly (crisis, censorship, too few
reporters), derive an implied value from measured foreign legs, publish it
with an honest uncertainty band, and let later direct samples challenge it.

### 15. Smaller measurement faults, known and not fixed

- The daily average behind the hand command `calculatedailyaverages` looks
  water prices up under the O currency code, and has no test.
- A user verification is larger than what a node relays by default (its
  approval is a 2,490-byte signature): test networks start their nodes with
  `-datacarriersize=4000`.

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
| 16 | Deterministic executor: byte form, ordering, replay | prototype, with replay tests |
| 17 | A payment with conversion as one state transition | prototype: a swap with an account that agreed to convert, at rates the batch carries |
| 18 | Who makes the batches, how that party is chosen, replaced, and held to account | not started; the prototype has one maker and its announcements are not signed |
| 19 | Data availability: who stores the bytes, how retrieval is guaranteed | not started |
| 20 | Link to Layer 1: deposits, withdrawals, the state root posted to the chain, exits enforced | not started; a deposit is a test credit |
| 21 | Benchmarks with published conditions | none; only after 18 to 20 |

---

## What a block costs as the network grows

From the review of 14 December 2026, read in the code, not measured. None of
it is felt with a few users.

Done in December 2026:

- The journal of a block is stored once, not once per record.
- The table of users is read once and kept until a user changes. It was read
  several times per block, and once more per stable currency for a mint.

Not done:

- Each record of a block (an invitation, a measurement, the status of a
  currency) is still written, and confirmed by the disk, on its own.
- Every block recomputes the 7-day averages of every currency from the full
  records, whether or not the currency received a measurement.
- Nothing removes an old invitation, its index keys, or the journal of an old
  block. Every node would have to remove the same things at the same block.
- One log line is written per invitation and per measurement.
- When a currency is unstable, a mint copies the keys of every user of every
  stable currency, for each unstable currency.
- The whole table of users is held in memory.

---

## P4 — Testing and tooling (good entry points)

*Issue [#24](https://github.com/cno127/o-blockchain/issues/24) — good first issue*

22. **Shorten the list of known failing tests.** CI passes when nothing fails
    outside `ci/known_failing_unit_tests.txt` (49 names, grouped by cause).
    Each name removed with its fix is a contribution. See the
    [Testing Guide](Testing-Guide).
23. Run the flow tests in CI. They need the Python package `cryptography`
    (version 45 or later) to sign as a test identity provider.
24. A sanitizer job in CI.
25. Two commands are written in `src/rpc/o_user_verification_rpc.cpp` and
    never registered (`doescountryrequirekyc`,
    `getallowedverificationmethods`).
26. Per-currency conservation tests: no O is created or destroyed except by a
    defined issuance event ([#10](https://github.com/cno127/o-blockchain/issues/10)).
27. Monetary simulation: does incentive-based stabilization hold the peg under
    adversarial actors, thin liquidity, coordinated deviation?
    ([#12](https://github.com/cno127/o-blockchain/issues/12) — no blockchain
    skills needed, this is data science.)
28. Mobile REST API: remaining routes
    ([#20](https://github.com/cno127/o-blockchain/issues/20)).

---

## P5 — Basic income and planetary restoration

Both have their rules written as tested arithmetic, called by nothing in the
node. Both could now travel the way a mint does, and both carry a list of
readings awaiting a decision.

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
