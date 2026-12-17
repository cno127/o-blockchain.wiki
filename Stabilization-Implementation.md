# Stabilization: what is coded

*What is in the code on `main`, December 2026. For the reasoning, see
[Stabilization System](Stabilization-System) (the 2025 design page) and the
[article series](https://o.international/articles/). Tracking issues:
[#16](https://github.com/cno127/o-blockchain/issues/16),
[#6](https://github.com/cno127/o-blockchain/issues/6),
[#3](https://github.com/cno127/o-blockchain/issues/3).*

> **Nothing here has value, and the economics are untested.** A mint has been
> created, checked, undone and redone in unit tests on a one-node test chain,
> with a stability status the test sets by hand. No test with several nodes
> goes through a mint yet. The volume the formula uses is a placeholder (one
> tenth of what a block moves, whatever the currency), and the formula runs in
> floating point. Whether the mechanism holds a peg is an open research
> question ([#12](https://github.com/cno127/o-blockchain/issues/12)).

## The idea in one line

When the measured exchange rate of an O currency stays away from the rate its
water price says it should have, new coins are created for users of the
currencies that stayed aligned.

## Decided

| Point | Decision (December 2026) |
|---|---|
| Amount of a mint | The gap between the theoretical rate and the measured rate, **as a percentage**, times the volume of the offending currency. It grows with the gap. |
| Minimums and maximums | None. The formula is paid in full: no floor or ceiling per recipient, nothing dropped. |
| When a currency is unstable | Past 5% "for now", meant to become the margin of error of the water price average once measurements flow. |
| Rate between two O currencies | The ratio of their water prices, fixed by rule, with no margin and no fiat exchange rate: 1.50 USD and 15 pesos a liter give 10 OMXN per OUSD. |
| A currency whose national currency disappeared | Stable when water costs 1 O; it exchanges 1:1 with the other O currencies. |
| Volume | What Layer 1 carries. No figure reported by a Layer 2 enters the formula. |
| Where the payments travel | As extra outputs on the miner's reward transaction. |
| Limit on the amount | None. The limit of 21 trillion O inherited from Bitcoin does not apply to a mint. What remains is the size of the number: 90 quadrillion O per block, all currencies together. The part above it is not created and not carried to the next block. |

## What the code does

- **Stability status.** Each currency has a status stored in a database,
  recomputed when a block joins the chain from the measurements of the 7 days
  that end at the block's time, and put back when the block leaves
  (`src/consensus/o_block_undo.cpp`). Dates are judged by the block's time,
  never by a node's clock.
- **When a mint is due.** A currency past the threshold
  (`STABILITY_THRESHOLD`, `src/consensus/o_stability.h`) for 24 hours,
  counted by the time of the blocks (`UNSTABLE_SECONDS`, `IsMintDue`,
  `src/consensus/stabilization_mining.h`). The record of a currency keeps the
  time of the block that found it unstable and the time of the last block
  that checked it; the mint is due when the second is 24 hours after the
  first. A currency that was stable in between starts a new wait. It was 144
  blocks, whatever time they took, until December 2026.
- **When a currency is judged.** Enough new values trigger the calculation:
  at least 10 water prices and 10 exchange rates dated in the 24 hours that
  end at the block (`MIN_NEW_MEASUREMENTS`, `NEW_MEASUREMENTS_SECONDS`). The
  averages are then taken over the last 7 days, those new values included,
  and the currency is judged stable or unstable. Without them a currency
  that was judged becomes neither: nothing is created for it, its users are
  not among the recipients, its record keeps the last calculated values,
  and the 24-hour wait starts again when the average comes back (decided 16
  December 2026). Before, 5 values anywhere in the last 7 days were enough,
  and an unstable currency no longer measured kept being minted on its last
  known gap.
- **The amount.** `MintForGap(volume, gap)` in the same file. A coin moved
  several times inside one block counts once.
- **The recipients.** Drawn with a seed made of block data (previous block
  hash, currency, height) from a sorted list, so every node draws the same
  names. The amount is split between them to the last unit.
- **Carriage.** The miner adds, after its own outputs, a marker
  (`OP_RETURN "OMNT" <currency> <count>`) followed by the payments, one group
  per currency (`src/consensus/o_coinbase_mint.cpp`). At most 5,000 payments a
  block; several currencies in one block share them equally.
- **The check.** Every node computes the mint a block should carry and refuses
  a block that carries another one, one that carries none when one is due, and
  one that carries one when none is due. The miner's own outputs stay held to
  fees plus subsidy.
- **Large amounts.** One payment holds at most 21 trillion O, so a larger share
  reaches its recipient as several payments, and the recipients are fewer so
  that the payments still fit in the block.
- **Undo.** Removing the block removes its payments like any other coin.

## Open

Readings taken in the code and awaiting confirmation:

1. The number of recipients: one per O minted, between 10 and 50,000, within
   the 5,000 payments a block can hold.
2. "No margin" on the rate between two O currencies means equality to six
   decimal places, the precision a transaction carries.
3. Two real payments in a row inside one block (A pays B, B pays C) count once
   in the volume. The same coins moved once in every block still count in every
   block: that cannot be told apart from real activity with chain data.
4. The 90 quadrillion O a block can carry is shared equally between the
   currencies that mint in that block; a currency that needs less does not pass
   its part to another.

Not done:

- **The volume of a currency.** `GetTransactionVolumeInCurrency` still returns
  one tenth of what the block moves, for any currency. A real figure needs
  amounts that name their currency
  ([#8](https://github.com/cno127/o-blockchain/issues/8)).
- **Whole-number arithmetic.** The gap and the amount are computed in `double`
  ([#6](https://github.com/cno127/o-blockchain/issues/6)).
- **The other side.** What happens when a currency is above its reference is
  not decided; the code keeps no burn path.
- **A test with several nodes through a mint**
  ([#3](https://github.com/cno127/o-blockchain/issues/3)).
- **A hash of the monetary state in the block**
  ([#5](https://github.com/cno127/o-blockchain/issues/5)).
- Invitations and measurement rewards do not use this carriage yet: see
  [Open Problems](Open-Problems), item A.

## Tests

All run in CI.

| Suite | Cases | What it checks |
|---|---:|---|
| `o_mint_amount_tests` | 10 | the formula, the threshold, the split between recipients, a coin counted once per block, the stop at the size of the number |
| `o_coinbase_mint_tests` | 15 | on a test chain: the miner's block carries the mint, a block with another mint is refused for a named reason, the block is removed and taken back, a mint too large for one payment, two currencies in one block |
| `o_cross_rate_tests` | 9 | the rate between two O currencies from their water prices |
| `o_block_time_tests` | 8 | dates judged by the block's time, not a node's clock |
| `o_monetary_state_tests` | 9 | the stability status stored and recomputed per block; water prices and rates compared on one scale |
| `o_seeded_draw_tests` | 5 | the draw from a seed of block data |
| `o_reward_credit_tests` | 2 | a wallet credited by a reward transaction that carries a large mint |
