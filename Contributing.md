# Contributing to O Blockchain

Thanks for being here. O is an early-stage prototype run by a nonprofit — there
is no company, no token sale, and no paid team waiting to fix things. The
project advances exactly as fast as people like you push it.

**You don't need to be a Bitcoin Core veteran.** Useful contributions include
failing tests, written design critiques, simulations, and documentation fixes —
not just C++.

## Where to start

1. Read [Open Problems](Open-Problems) — the honest list of what's broken or
   missing, with file/line pointers.
2. Pick something that matches your skills:
   - **C++ / consensus** → P0 items (a test identity provider, carriage of the
     protocol's own payments, the validation of a measurement, fixed-point math)
   - **Distributed systems / L2** → the [Layer 2 prototype](Layer-2-Prototype)
     and what it lacks (P3)
   - **Testing** → shorten the list of known failing tests, conservation tests,
     more flow steps (P4, see the [Testing Guide](Testing-Guide))
   - **Data science / economics** → monetary simulation of the stabilization
     incentive (P4.19 — no C++ required)
   - **Writing** → this wiki; anything unclear or overstated is a bug
3. Open an issue describing what you intend to do (a few sentences is enough),
   so nobody duplicates work.

## Ground rules

- **Honesty over polish.** Never claim a property the code doesn't have. A PR
  that *removes* an overstated claim is a good PR.
- **Correctness before throughput.** No performance work on the L2 until the
  L1 consensus items pass adversarial multi-node tests
  (see [Open Problems](Open-Problems)). The Layer 2 prototype in the tree is
  test equipment on test credits, not an exception to this rule.
- **CI must stay green.** A pull request may not add a failing test outside the
  tracked lists; if your change fixes a listed failure, remove it from the list
  in the same change.
- **Failing tests are contributions.** A regtest that demonstrates a consensus
  divergence is worth as much as the fix.
- **Economic design changes need discussion first.** Some questions (e.g.
  whether the peg ever corrects downward via a burn path, how "transaction
  volume" is defined) are economic-policy decisions, not just code. Raise them
  in an issue before implementing.

## Mechanics

1. Fork [cno127/o-blockchain](https://github.com/cno127/o-blockchain)
2. Create a feature branch
3. Follow Bitcoin Core coding standards (`doc/developer-notes.md` in the repo)
4. Add or update tests (`src/test/`, `test/functional/`)
5. Build: see [Installation](Installation); test on regtest:
   see [Testing Guide](Testing-Guide)
6. Open a pull request — explain *why*, link the Open Problem or issue

Small, reviewable PRs merge faster than heroic ones.

## Getting help

- [Architecture Overview](Architecture-Overview) for the system map
- [Open Problems](Open-Problems) for context on any known gap
- Open a GitHub issue for questions — there are no stupid ones; if the wiki
  didn't answer it, the wiki has a bug
- Email: support@o.international

## License

By contributing you agree your contributions are licensed under the MIT
License. O International is a French nonprofit (association loi 1901); nothing
in this project is for sale.
