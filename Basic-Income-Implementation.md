# Basic Income: what is coded

*What is in the code on `main`, December 2026. For the reasoning, see
[Universal Basic Income](Universal-Basic-Income) and the articles
[How Universal Basic Income Can Work With O Coin](https://o.international/articles/how-universal-basic-income-ubi-can-work-with-o-coina-water-price-stable-currency)
and
[Reversing Immigration With Simple Coding](https://o.international/articles/reversing-immigration-with-simple-coding-no-walls-laws-taxes-or-conflicts).
Tracking issue: [#48](https://github.com/cno127/o-blockchain/issues/48).*

> **No basic income is paid by this code.** The rules are written as tested
> arithmetic in `src/o_basic_income/`. The library is linked into the unit
> tests only: no node code calls it and no coin is created. Paying it needs
> a decision on who the real identity providers are (a test network has its
> own since December 2026) and node code that does not exist. The carriage a
> stabilization mint uses, extra outputs on the miner's reward transaction,
> could serve.

## The loop of the article, as functions

| File | Question it answers |
|---|---|
| `accrual.h/.cpp` | What is a person owed, month by month? |
| `life_record.h/.cpp` | What does the record of a life hold, and which events change it? |
| `schedule.h/.cpp` | In which block does a month's payment run? |

Whole numbers and calendar dates only: no clock, no database, no floating
point. The same inputs give the same answer on every machine.

## Decided

| Point | Decision |
|---|---|
| Amounts | Constants for now: **420 O a month under 18, 700 O a month from 18** |
| Currency | Paid in the **birth currency**, never converted |
| Birth date | The public record holds the **month** only, never the day |
| Death | Established by the liveness protocol (for now a mix of social validation). **A death is final.** |
| Balance accrued before 18 | Locked, then released in **equal parts between 18 and 40** |
| Payment day | **The 1st of the month** |
| Custodians | Rules to come |

## The rules

**What a person is owed**

- One payment per person on the first day of each month (UTC).
- A month is paid only if the person was verified as a living human at
  00:00:00 of its first day. No back payment: not before registration, not for
  a lapse.
- 420 O while under 18 on the payment day, 700 O from 18.
- A payment received under 18 is locked. A payment received from 18 is
  spendable at once.
- The locked total is released in 264 equal monthly parts, from the first
  payment day at 18 to the last one before 40. After *n* parts the released
  amount is floor(total × n / 264): parts differ by at most one unit and the
  last one releases the exact remainder.

Example: born 15 January 2000 and verified since birth. February 2000 to
January 2018: 216 payments of 420 O, 90,720 O locked. From 1 February 2018:
700 O a month, plus 343.63 O released each month. On 1 January 2040 nothing is
left locked.

**The record of a life**

- Of a birth date the record keeps one number, the first month in which the
  person is alive on the 1st. Every rule depends on the birth date through
  that number only, so the day of birth is never published.
- A verified period starts when the chain accepts the verification, never at a
  time written inside it: a registration cannot be backdated into back payments.
- A verification accepted while a period is open extends it. One accepted after
  the end opens a new period; the gap is not paid.
- An end that is not a death (liveness lost, verification withdrawn) closes the
  period at the time it is accepted and can be followed by a new verification.
- A death closes the period and every later event on the record is refused.

**When a month runs**

- In the first block whose chain time is at or after 00:00:00 UTC of the 1st.
- If the chain passes several 1sts between two blocks, every one of those
  months runs in that block, oldest first. None is skipped, none runs twice.
- The months a block runs depend on that block's two times only: taking a
  block off the chain undoes exactly those months.

## Open

Readings taken in the code and awaiting a decision (each is one named rule):

1. The release is monthly (264 parts). "Equal parts" could mean 22 yearly parts.
2. A payment received from 18 is spendable at once; only the earlier balance is staged.
3. A lapse of verification is not paid back after renewal.
4. The release of the locked balance follows the calendar, also after
   verification ends. What happens to a locked balance at death is not decided.
5. The two articles differ: 420 O for everyone, or 420 O under 18 and about
   700 O after. The code follows the second.
6. Which time of the chain dates a block for the 1st of the month. A block's
   own timestamp can go back; the median time of the blocks before it cannot.

Not decided and not coded: who the identity providers are, the liveness
protocol itself, who may declare a death and on what evidence (it is final, so
that rule is the only safeguard against a wrong declaration), custodians.

Not done in the node: the birth month on the signed identity message, renewal
of a verification (today a verification for an already verified user is
skipped), the end and death messages, the spend rules on chain, carriage.

## Tests

`o_basic_income_tests`, `o_basic_income_life_tests`,
`o_basic_income_schedule_tests`: 39 cases. Before they were merged each file was
also checked against a second implementation of the same rules written in
Python on thousands of random lives, and by breaking each rule once to see the
tests fail.
