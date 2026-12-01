# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/cendelobening/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/cendelobening/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python — [bounty](https://make.fun/c/tiny-checkers-01-run-20261201).

`main.py` (Python 3.13, standard library only) plays 8x8 English draughts
(OpenSpiel dialect: compulsory captures, multi-jumps, crowning ends the
move, 40 no-capture plies draw, 400 ply cap) through the env at
`MAKEFUN_ENV_URL`. It is an original alpha-beta search: 64-square
bitboards, shift-based capture detection, quiescence through forced
captures, transposition table, killer/history move ordering, and a
material + piece-square evaluation — all under a fixed per-move node
budget (never a clock), so every trial replays deterministically.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 -P -s main.py
```

<sub>Entered on [make.fun](https://make.fun/?ref=jme44qjv&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash bounties.</sub>
