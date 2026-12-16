# Installation

O Blockchain is a fork of Bitcoin Core and builds the same way. The binaries
keep their upstream names (`bitcoind`, `bitcoin-cli`, `test_bitcoin`).

This is a research prototype: there is no network to join and nothing here has
value. What you build is a node for a local test network (regtest).

## Linux (the recipe CI runs, Ubuntu 24.04)

```bash
sudo apt-get install -y build-essential cmake ninja-build pkgconf python3 \
    libevent-dev libboost-dev libsqlite3-dev

git clone https://github.com/cno127/o-blockchain.git
cd o-blockchain

cmake -B build -G Ninja -DBUILD_GUI=OFF -DWITH_ZMQ=OFF -DWITH_USDT=OFF \
    -DBUILD_BENCH=OFF -DBUILD_FUZZ_BINARY=OFF -DBUILD_TESTS=ON -DWERROR=OFF
cmake --build build -j "$(nproc)"
```

The binaries are in `build/bin/`. A first build takes about 15 minutes on 4 cores.

## Linux without root, or without system Boost

```bash
contrib/o-testenv/build.sh build                  # node and client, into ./build
BUILD_TESTS=ON contrib/o-testenv/build.sh build   # same, with the tests configured
cmake --build build -j "$(nproc)"                 # then build the test programs
```

The script builds Boost, libevent and SQLite from the repository's own
`depends/` folder, then the node. It needs `gcc`/`g++`, `make`, `curl`,
`patch`, `pkg-config`, `python3`, `cmake` (3.22 or later) and `ninja` on the
PATH. The last two install without root: `uv tool install cmake` and
`uv tool install ninja`.

## Run a local test network

```bash
build/bin/bitcoind -regtest -daemon
build/bin/bitcoin-cli -regtest createwallet test
build/bin/bitcoin-cli -regtest generatetoaddress 101 "$(build/bin/bitcoin-cli -regtest getnewaddress)"
build/bin/bitcoin-cli -regtest listcurrencies     # the O currencies the node knows
build/bin/bitcoin-cli -regtest help               # every command, O commands included
build/bin/bitcoin-cli -regtest stop
```

To try the [Layer 2 prototype](Layer-2-Prototype), start the node with
`-olayer2prototype=1`.

## A test network with verified users

A user becomes a verified user when a block carries a verification approved by
an identity provider. No provider is chosen for the real network. On a test
network only, the node accepts provider keys given at start-up, and whoever
runs the test network signs the verifications. A main network node refuses the
option and stops.

```bash
# once, by whoever runs the test network (needs the Python package cryptography, 45 or later)
contrib/o-testenv/o_provider_tool.py newkey --id testnet-operator --out provider.json
#   prints  -otestidentityprovider=testnet-operator:<key>   to start EVERY node with

# for each user: the user gives a public key of their wallet, the operator approves it
contrib/o-testenv/o_provider_tool.py approve --key provider.json --user-id alice \
    --country FRA --currency OEUR --pubkey <the user's public key>
#   prints the submituserverificationtx command the user runs in their own wallet
```

To know:

- Every node of one test network needs the same provider list, or the nodes
  stop agreeing on who is verified.
- `provider.json` holds the secret, unencrypted. It is test equipment.
- A verification is larger than what a node relays by default: start the nodes
  with `-datacarriersize=4000`.
- Nobody is invited to measure in a currency until 10 people born in it are
  verified (the minimum pool of a test network; 100 on the main network). On a
  local regression network the minimum is 1, and `-ominmeasurerpool=<n>`
  sets another.
- The measurement commands take the public key to sign with as their last
  argument; it must be the key the user is verified with.

More: `contrib/o-testenv/README.md`, section 5.

## Other platforms

macOS, Windows and the BSDs are not built by this project's CI and are not
tested. The upstream instructions are in the repository's `doc/build-*.md`;
expect to fix things, and tell us what you fixed.

Next: the [Testing Guide](Testing-Guide).
