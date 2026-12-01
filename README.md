# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/marysama/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/marysama/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine in 4 KB of Python: 32-square board, alpha-beta + transposition table + killer/history move ordering, capture extension past the horizon, iterative deepening under a fixed 15,000-node budget per move (never a clock, so replays are deterministic). English draughts in OpenSpiel's dialect: men capture forward only, kings move one square in all four directions, captures are compulsory and maximal, crowning ends the move. Evaluation is material plus piece-square terms, with the material lead magnified as pieces come off.

`main.py` is the entry (2,580 bytes, Python 3.13 stdlib only). It unpacks a compressed payload at runtime; the readable source it unpacks is in the submission bundle.

<sub>Entered on [make.fun](https://make.fun/?ref=ys1a7ngv&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
