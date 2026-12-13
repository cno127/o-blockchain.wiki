# Planetary Restoration: what is coded

*What is in the code on `main`, December 2026. For the reasoning, see
[Climate Change Solution](Climate-Change-Solution) and the article
[Pay for Results, Not Promises](https://o.international/articles/can-crypto-create-a-better-incentive-model-for-planetary-restoration).
Tracking issue: [#52](https://github.com/cno127/o-blockchain/issues/52).*

> **No restoration work is paid by this code.** The accounting of a
> restoration contract is written as tested arithmetic in
> `src/o_restoration/`. The library is linked into the unit tests only: no
> node code calls it and no coin is created. The hard part of this feature,
> **who verifies a claim and how**, is not designed.

## The idea in one line

Define a restoration goal in physical units (a ton of CO₂ stored, a kg of
plastic removed, a surviving tree), and create coins for the performer only
when the result is verified.

## Decided

| Point | Decision |
|---|---|
| When coins are created | **On proof only.** Accepting a contract creates nothing and locks nothing. |
| Unit prices | Not set. They may have to follow market values, since cost depends on how the technology evolves. A price is data, never a constant in the code. |
| Currency | The performer is paid in the currency of the place of birth. **The price is the same for every country**, so nobody competes on revenue: the difference must come from technology and workflow. |
| Who verifies | Not defined. Several validation points: at least two ("two or three", December 2026). |
| A budget | Every unit of a budget can be paid for once. |

## What the code does

`accounting.h/.cpp`: whole numbers only, no clock, no signature.

- **A budget** is a cap in physical units for one category: the damage to undo.
  What is reserved by open contracts plus what is restored never passes it.
- **Accepting a contract** reserves a quantity of the budget. No coin.
- **Terms** carry the price per unit, the stages and the number of validation
  points; they are fixed when the contract is accepted.
- **Stages**: a contract is paid in parts, each with a share of the price and
  its own claim (the article's example: 30% at planting, 40% at 12 months, 30%
  at 24 months).
- **A claim** is confirmed by every validation point of the contract. One
  refusal refuses the claim. The verified quantity is the lowest confirmed.
- **A refused claim** pays nothing and may be made again until the deadline.
- **Payment of a stage**: verified quantity × price × the stage's share, in
  one reference, then converted into the performer's birth currency at a rate
  the caller supplies.
- **At the last stage** the reservation leaves the budget and the quantity
  verified there is counted as restored.
- **At the deadline** an unfinished contract expires. Stages already paid stay
  paid, and what they paid for stays used: a stage paid for a verified
  quantity uses that quantity times the share of the stage (30% paid on 1,000
  trees uses 300 trees of the budget). Only the rest of the reservation returns
  to the budget. Before this rule a budget could be paid many times over
  through contracts that expired after their first stage.

Example: 1,000 trees at an example price of 18.00 per tree. 1,000 planted
(5,400.00), 900 alive at 12 months (6,480.00), 850 alive at 24 months
(4,590.00). 850 trees are counted as restored.

The prices in the tests are the article's examples, used for the arithmetic.

## Open

Readings taken in the code and awaiting a decision:

1. **One price, converted.** The price is expressed in one reference and
   converted into the birth currency at payment. Which reference and which rate
   are not defined. The other reading, the same number of O in every currency,
   is the same code with a rate of 1.
2. The price of a contract is fixed when it is accepted, for all its stages.
3. The cap is in physical units, not in coins.
4. Every validation point must confirm, and the lowest quantity is paid. A
   majority or a median are the alternatives.
5. The deadline is hard: a claim still being verified at the deadline is lost.
6. No claw-back of stages already paid when a contract expires. What was paid
   and not restored never returns to the budget.
7. The budget is used in proportion to the share of the stage paid. The
   stricter reading uses the whole verified quantity at the first stage.
8. Rounding is down, twice; a unit started counts as a whole one when the budget is used.

Not designed, not coded:

- **The validation points**: who they are, what each one signs, what evidence a
  category asks for before the work (baseline) and after it (proof).
- The price list and how it follows the market.
- The damage ledger: who books the damage per category, how the cap is revised.
- Bonds against false claims, a dispute window, impact receipts.
- Messages on the chain. Carriage in a block exists for a stabilization mint
  (extra outputs on the miner's reward transaction) and could serve here.

## The risk to keep in view

A false identity earns one basic income. A false restoration claim earns
whatever it claims, up to the cap. A water price can be cross-checked by many
independent people; a ton of CO₂ stored at one site cannot. This feature is
decided by its verification design, and that is where critique is most useful.

## Tests

`o_restoration_tests`: 16 cases, among them a sequence of 3,000 events on forty
contracts after each of which the budget must equal what the contracts say and
the coins to create must equal the payments. Before the merge the file was also
checked against a second implementation in Python with exact arithmetic, and by
breaking each rule once to see the tests fail.
