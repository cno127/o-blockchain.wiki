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

## Other platforms

macOS, Windows and the BSDs are not built by this project's CI and are not
tested. The upstream instructions are in the repository's `doc/build-*.md`;
expect to fix things, and tell us what you fixed.

Next: the [Testing Guide](Testing-Guide).
