# Testing Guide

How to run the tests, and how to read a result. Build first: see
[Installation](Installation) (configure with `-DBUILD_TESTS=ON`).

*Snapshot of December 2026, branch `main`.*

## What "green" means here

The fork inherits Bitcoin Core's tests, and many of them fail on this code
base for known causes (about 30 for one cause: the mainnet genesis block is
not mined). Rather than hide them, the project keeps **lists of known
failures, each with its cause**. A run is green when nothing fails outside the
lists. A new failure turns it red. When your change fixes a listed failure,
remove it from the list in the same change.

| Level | Command | Known-failure list |
|---|---|---|
| Unit tests | `ctest --test-dir build` then the gate below | `ci/known_failing_unit_tests.txt` (50 of 161 test programs) |
| Functional tests | `build/test/functional/test_runner.py <test>.py` | none: the O tests must pass |
| Flow tests | `contrib/o-testenv/run_flow_tests.py --build build` | `test/functional/o_flow_known_issues.json` (8 steps) |

CI (`.github/workflows/ci.yml`) runs the build, the unit tests with their gate
and O functional tests on every pull request. It does not run the flow tests yet.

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
build/bin/test_bitcoin --run_test=o_basic_income_tests
build/bin/test_bitcoin --list_content 2>&1 | grep '^o_'
```

The O suites on `main`:

| Suite | What it checks | State |
|---|---|---|
| `o_transactions_envelope_tests` | byte form of the five O message types, written and read back | passes |
| `o_key_tests` | algorithm byte on keys; the hybrid secp256k1 + ML-DSA-44 provider key | passes |
| `o_signature_format_tests` | O signatures are in DER, the form the node checks | passes |
| `o_relay_size_tests` | O messages fit the default relay limit | passes |
| `o_state_on_accept_tests` | O databases written when a block joins the chain, undone when it leaves | passes |
| `o_monetary_state_tests` | stability state stored and recomputed per block | passes |
| `o_seeded_draw_tests` | recipients and endorsers drawn from a seed of block data | passes |
| `o_layer2_tests` | the Layer 2 payment state: replay, signatures, conversion, batches | passes |
| `o_basic_income_tests`, `o_basic_income_life_tests`, `o_basic_income_schedule_tests` | basic income arithmetic | pass |
| `o_restoration_tests` | restoration contract accounting | passes |
| `o_mobile_api_request_tests` | a malformed REST body is refused, not fatal | passes |
| `o_measurement_db_tests`, `o_business_db_tests`, `o_reward_tests`, `simple_o_tests` | older suites | pass |
| `o_integration_tests` | older suite, built since December 2026 | **on the known list**: 7 of 9 cases fail |
| `o_brightid_db_tests`, `user_consensus_tests`, `o_pow_pob_tests` | older suites | **on the known list** |

## Functional tests

Each one starts real nodes on a private local network.

```bash
build/test/functional/test_runner.py feature_o_databases.py feature_o_blockchain_sync.py
build/test/functional/feature_o_layer2_api.py        # one test, with its log
```

| Test | Nodes | What it walks |
|---|---:|---|
| `feature_o_databases.py` | 1 | the O databases open and survive a restart |
| `feature_o_blockchain_sync.py` | 2 | the databases stay in step across nodes |
| `feature_o_signing_commands.py` | 1 | the four O signing commands sign with the wallet's key |
| `rpc_o_state_commands_removed.py` | 1 | the three commands that wrote monetary state by hand are gone |
| `feature_o_layer2_api.py` | 2 | a wallet pays a merchant on Layer 2, with and without conversion; forged and replayed operations are refused |
| `feature_o_layer2_network.py` | 4 | a batch maker and followers that re-run its batches |

## Flow tests

The flow tests walk an O flow step by step and say, for each step, whether it
passed, failed for a listed cause, failed for a new cause, or was blocked by an
earlier step.

```bash
contrib/o-testenv/run_flow_tests.py --build build
```

It writes `REPORT.md` under `build/o_flow_reports/<time>/`. State on `main`:

| Test | Passes | Fails (listed) | Blocked |
|---|---:|---:|---:|
| `feature_o_flow_network` (4 nodes: blocks, restart, split, reorganisation) | 11 | 0 | 0 |
| `feature_o_flow_rpc_surface` (which commands exist, their help, their documented result) | 7 | 1 | 0 |
| `feature_o_flow_measurement` (verification, invitation, water price, exchange rate, validation) | 25 | 6 | 2 |
| `feature_o_flow_stabilization` (rates, stability status, agreement between nodes) | 11 | 0 | 0 |
| `feature_o_flow_volume` (600 payments and 60 O transactions) | 7 | 1 | 0 |

The six listed failures of the measurement flow have one root: no identity
provider exists on the test network, so no user is verified
([#55](https://github.com/cno127/o-blockchain/issues/55)).

**No test covers a stabilization mint**: none can occur
([#16](https://github.com/cno127/o-blockchain/issues/16)). The flow tests judge
agreement between nodes and the path of each transaction, not the economics.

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
