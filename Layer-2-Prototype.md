# Layer 2 Prototype

*What is in the code on `main`, December 2026. For the reasoning, see
[Scalability Overview](Scalability-Overview).*

> **Test equipment, not a payment network.** The prototype moves test credits
> that an account gives itself. It has no link to Layer 1, proves nothing about
> its state to anyone, and the node refuses to start it on mainnet. It exists
> so that a wallet and a merchant have something real to talk to, and so that
> the design can be criticised on code instead of on slides.

## What it is

One **shared, account-based payment state for every O currency**, as the
[scalability article](https://hackernoon.com/why-proof-of-work-was-built-for-security-not-speed-and-how-we-scale-o-coin-to-the-whole-planet)
describes it: operations are ordered in batches, and any node that replays the
same bytes computes the same state.

| Part | File | What it does |
|---|---|---|
| Executor | `src/o_layer2/payment_state.h/.cpp` | Applies the operations of a batch in order and gives the root of the resulting state. Whole numbers only, ordered containers only, one byte form per batch. |
| Signatures | `src/o_layer2/op_auth.h/.cpp` | An account is a public key; every operation is signed by the account it names. |
| Service | `src/o_layer2/service.h/.cpp` | What a node runs: a queue of signed operations, a batch maker or a follower, payment requests of merchants, a log replayed at restart. |
| Commands | `src/rpc/o_layer2_rpc.cpp` | Eleven `l2…` commands, see [RPC Commands](RPC-Commands). |

Start a node with it: `bitcoind -regtest -olayer2prototype=1`.

## Operations

| Operation | Effect |
|---|---|
| `DEPOSIT` | A test credit the account signs for itself. In the design: value arriving from Layer 1. |
| `WITHDRAW` | A test debit. In the design: value leaving for Layer 1. |
| `PAY` | From one account to another, one currency. |
| `PAY_CONVERT` | The payer pays in one currency, the payee receives another, through a converter account. One operation: every leg succeeds or none does. |
| `SET_CONVERTER` | An account agrees, or stops agreeing, to convert at the rates of the batch. |

## Rules it enforces

- **An account id** is `SHA256(algorithm byte, key length, key bytes)`.
- **A signature** covers the instance of the payment state and the exact bytes
  of the operation, which hold the account's nonce. An operation cannot be
  changed, used twice, or moved to another instance. Signatures are ECDSA in
  strict DER with a low S, so a signature has one byte form.
- **A batch with one bad signature is refused whole.**
- **A conversion creates and destroys nothing**: it is a swap with a named
  account that agreed to convert and holds the other currency. The supply of
  each currency is conserved by every payment.
- **The payer names the worst result it accepts**: below it, the payment fails
  and nothing moves.
- **A merchant's payment request** is paid by the first applied payment to
  that payee, under that request's id, that delivers at least the amount.
- **Followers trust nothing**: a follower re-runs every operation of a batch,
  checks every signature again, and applies the batch only if its own root is
  the one announced.

## What it is not

| Missing | Consequence |
|---|---|
| Link to Layer 1 | A deposit is not checked against the chain; the state root is not posted to it. |
| Proof of a state transition | Nobody outside can check a batch without replaying it. |
| Data-availability rule | Nothing guarantees the bytes of a batch can be had. |
| A defined batch maker | One maker per instance; its announcements are not signed; nothing says who it is or what happens when it is wrong. |
| A transport between nodes | A batch travels by a command (`l2getbatch` on one node, `l2receivebatch` on another); something outside the node carries it. |
| Fees, rewards, quotas | Anyone with a key may fill the queue up to its fixed size. |
| Crash safety | The log is replayed at restart; no write is forced to disk. |

## Left open on purpose

These are economic or design choices; the code takes the smallest position
that lets it run and names it.

- **Who converts.** Today a consenting account. Whether the protocol itself
  should be that party (a mint and a burn at the reference rate) is not decided.
- **Where the rates come from.** Each batch carries its rate table as data; a
  test command sets it. In the design: the reference rates Layer 1 publishes.
- **Rounding.** The payee receives the floor of paid × rate; the remainder,
  less than one unit, stays with the converter.
- **When a batch is made.** On a command today.
- **How long a signed operation stays usable.** No expiry field.

## Tests

- `o_layer2_tests` (unit): replay gives the same root, every rule above, fixed
  roots for a fixed sequence of operations.
- `feature_o_layer2_api.py`: a wallet pays a merchant with and without
  conversion on a real node; replayed, altered and forged submissions are
  refused; the node restarts into the same state.
- `feature_o_layer2_network.py`: a maker and followers on four nodes.

In each functional test the keys are held by the test, and the byte form and
the signed hash are written a second time in Python, independently of the node.

## Where to help

See P3 in [Open Problems](Open-Problems): the batch maker, data availability
and the link to Layer 1 are not started.
