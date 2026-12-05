[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/chenawa39-ctrl/makefun-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/chenawa39-ctrl/makefun-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers (English draughts) engine in at most 4,096 bytes of Python,
written for the [tiny-checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
on make.fun.

Bitboard move generation with compulsory multi-jumps, negamax alpha-beta
with iterative deepening to a fixed node budget (never a clock),
transposition table, PVS, killer/history move ordering, capture
extension, repetition avoidance, and an incremental material +
piece-square evaluation. The source is zlib-compressed in main.py
(the size rule counts the payload and unpacker).

## Run

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

It plays every game of the gauntlet through the env and exits when the
trial is done.

## Referral

make.fun referral code: `fmx6kng6`
