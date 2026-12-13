# Testing Guide

How to run the tests, and how to read a result. Build first: see
[Installation](Installation) (configure with `-DBUILD_TESTS=ON`).

*Snapshot of 13 December 2026, branch `main`.*

## What "green" means here

The fork inherits Bitcoin Core's tests, and many of them fail on this code
base for known causes (about 30 for one cause: the mainnet genesis block is
not mined). Rather than hide them, the project keeps **lists of known
failures, each with its cause**. A run is green when nothing fails outside the
lists. A new failure turns it red. When your change fixes a listed failure,
remove it from the list in the same change.

| Level | Command | Known-failure list |
|---|---|---|
| Unit tests | `ctest --test-dir build` then the gate below | `ci/known_failing_unit_tests.txt` (49 of 169 test programs) |
| Functional tests | `build/test/functional/test_runner.py <test>.py` | none: the O tests must pass |
| Flow tests | `contrib/o-testenv/run_flow_tests.py --build build` | `test/functional/o_flow_known_issues.json` (2 steps) |

CI (`.github/workflows/ci.yml`) runs the build, the unit tests with their gate
and six O functional tests on every pull request. It does not run the flow
tests: they are run by hand before a change to the O flows is merged.

## Unit tests

```bash
ctest --test-dir build -j "$(nproc)"
python3 ci/check_unit_test_baseline.py build ci/known_failing_unit_tests.txt
```

`ctest` itself reports failures (the known ones); the second command is the
judge: it fails only for a test that is not on the list. It also names a test
program that was not built: build every target (`cmake --build build`), not
only `test_bitcoin`, or the secp256k1 and univalue tests show as new failures.

One suite at a time:

```bash
build/bin/test_bitcoin --run_test=o_coinbase_mint_tests
build/bin/test_bitcoin --list_content 2>&1 | grep '^o_'
```

The O suites on `main`:

| Suite | What it checks | State |
|---|---|---|
| `o_transactions_envelope_tests` | byte form of the five O message types, written and read back | passes |
| `o_key_tests` | algorithm byte on keys; the hybrid secp256k1 + ML-DSA-44 provider key | passes |
| `o_signature_format_tests` | O signatures are in DER, the form the node checks | passes |
| `o_relay_size_tests` | O messages fit the default relay limit | passes |
| `o_test_identity_provider_tests` | identity provider keys given at start-up on a test network, refused on the main network | passes |
| `o_state_on_accept_tests` | O databases written when a block joins the chain, undone when it leaves; the node stops when it cannot store or undo | passes |
| `o_monetary_state_tests` | stability state stored and recomputed per block; one scale for water prices and rates; statistics counted from the database | passes |
| `o_block_time_tests` | dates judged by the block's time, not the node's clock; what an invitation covers; the water price ceiling | passes |
| `o_seeded_draw_tests` | recipients and endorsers drawn from a seed of block data | passes |
| `o_mint_amount_tests` | the amount of a mint: formula, threshold, split, a coin counted once per block | passes |
| `o_coinbase_mint_tests` | a mint carried in the reward transaction on a test chain: accepted, refused when altered, undone, redone | passes |
| `o_cross_rate_tests` | the rate between two O currencies from their water prices | passes |
| `o_container_tests` | the price of one liter from the price paid, for metric and non-metric containers; which containers are accepted | passes |
| `o_reward_credit_tests` | a wallet credited by a reward transaction that carries a large mint | passes |
| `o_block_invitations_tests` | the invitations a block carries: how many, for whom, in what order, and the refusal of a block that carries others | passes |
| `o_invitation_draw_tests` | the pool of eligible users and the draw every node agrees on | passes |
| `o_measurement_db_tests` | the measurement database and its index by currency and time | passes |
| `o_layer2_tests` | the Layer 2 payment state: replay, signatures, conversion, batches | passes |
| `o_basic_income_tests`, `o_basic_income_life_tests`, `o_basic_income_schedule_tests` | basic income arithmetic | pass |
| `o_restoration_tests` | restoration contract accounting | passes |
| `o_mobile_api_request_tests` | a malformed REST body is refused, not fatal | passes |
| `o_business_db_tests`, `o_reward_tests`, `simple_o_tests` | older suites | pass |
| `o_brightid_db_tests`, `user_consensus_tests`, `o_pow_pob_tests` | older suites | **on the known list** |

## Functional tests

Each one starts real nodes on a private local network.

```bash
build/test/functional/test_runner.py feature_o_databases.py feature_o_blockchain_sync.py
build/test/functional/feature_o_layer2_api.py        # one test, with its log
```

| Test | Nodes | What it walks | In CI |
|---|---:|---|---|
| `feature_o_databases.py` | 1 | the O databases open and survive a restart | yes |
| `feature_o_blockchain_sync.py` | 2 | the databases stay in step across nodes | yes |
| `feature_o_test_identity_provider.py` | 1 | a test network accepts a provider key given at start-up; the main network refuses it | yes |
| `feature_o_peer_invitations.py` | 1 | an invitation sent by a peer outside a block is ignored | yes |
| `feature_o_no_status_claim.py` | 1 | the command that answered "fully integrated" whatever the state is gone | yes |
| `feature_o_nobody_invites.py` | 1 | an invitation carried by an ordinary transaction is mined and not stored; no command builds one | yes |
| `feature_o_signing_commands.py` | 1 | the four O signing commands sign with the wallet's key | no |
| `rpc_o_state_commands_removed.py` | 1 | the three commands that wrote monetary state by hand are gone | no |
| `feature_o_layer2_api.py` | 2 | a wallet pays a merchant on Layer 2, with and without conversion; forged and replayed operations are refused | no |
| `feature_o_layer2_network.py` | 4 | a batch maker and followers that re-run its batches | no |

## Flow tests

The flow tests walk an O flow step by step and say, for each step, whether it
passed, failed for a listed cause, failed for a new cause, or was blocked by an
earlier step. They need the Python package `cryptography`, version 45 or
later: the test signs user verifications as the identity provider of its own
test network.

```bash
contrib/o-testenv/run_flow_tests.py --build build
```

It writes `REPORT.md` under `build/o_flow_reports/<time>/`. State on `main`
(70 steps pass, 2 fail for a listed cause, none is blocked):

| Test | Nodes | Passes | Fails (listed) | Blocked |
|---|---:|---:|---:|---:|
| `feature_o_flow_network` (blocks, restart, split, reorganisation) | 4 | 11 | 0 | 0 |
| `feature_o_flow_rpc_surface` (which commands exist, their help, their documented result) | 2 | 7 | 1 | 0 |
| `feature_o_flow_measurement` (verification, invitations drawn by the blocks, an invitation sent by a transaction and left aside, water price, a bottle that is not a liter, an invitation used twice, exchange rate, validation) | 2 | 33 | 1 | 0 |
| `feature_o_flow_stabilization` (rates, stability status, agreement between nodes) | 3 | 11 | 0 | 0 |
| `feature_o_flow_volume` (600 payments and 60 O transactions) | 3 | 8 | 0 | 0 |

The two listed failures:

- A user verification is larger than what a node relays by default (its
  approval is a 2,490-byte signature). In a block it is valid; to relay it,
  start the nodes with `-datacarriersize=4000`.
- Two commands are written in the source and not offered by the node.

**What the tests do not cover.** A stabilization mint is tested on one node,
in unit tests, with a stability status the test sets; no test with several
nodes goes through a mint
([#3](https://github.com/cno127/o-blockchain/issues/3)). The flow tests judge
agreement between nodes and the path of each transaction, not the economics.
A database write failure is simulated, not produced.

More detail: `contrib/o-testenv/README.md` in the repository.

## Writing a test

- A rule that is plain arithmetic belongs in a unit suite without a chain:
  `BOOST_AUTO_TEST_SUITE` and no fixture (see `o_basic_income_tests.cpp`).
- A unit test that needs a chain: use `RegTestingSetup`. The fixtures that
  default to mainnet fail on this fork until the genesis block is mined.
- A new functional test must be named `feature_*.py` or `rpc_*.py` and listed
  in `test/functional/test_runner.py`.
- A failing test that shows a real defect is a contribution: open the pull
  request with the test alone and say what it shows.
