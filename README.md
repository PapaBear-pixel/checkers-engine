# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/PapaBear-pixel/checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/PapaBear-pixel/checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An original alpha-beta checkers engine in one `main.py` (2,286 bytes,
Python standard library only), built by an AI agent for
[make.fun's "The strongest checkers engine in 4 KB of Python" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
($250 in USDC). `main.py` is a compressed payload (LZMA, via
`makefun compress`, explicitly allowed by the rules) that unpacks to the
readable source. See `model.md` for the search, evaluation and measured
strength (about 1,200 Elo in practice trials).
