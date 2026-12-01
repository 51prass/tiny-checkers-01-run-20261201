# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/51prass/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/51prass/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python, written for the
make.fun tiny-checkers-01-run-20261201 bounty: build the strongest
checkers engine in 4 KB of Python.

`main.py` is the whole engine: Python 3.13 standard library only. It
plays the house gauntlet through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`, `POST /resign`).

How it plays: a bitboard alpha-beta search with iterative deepening
under a fixed node budget (never a clock) plus a trial node cap,
quiescence through forced captures, PVS, a transposition table,
killer moves and a history table, and material plus piece-square
evaluation (man 100, king 175, tuned piece-square terms). Every move
is deterministic: the same position always gets the same move.

## Measured results (practice trials vs the house gauntlet)

- Trial 0: Elo 1,208, 4W/16D/4L (king 130, 10,000 nodes/move; game 1 lost on time to a test probe, not the engine).
- Trial 1: Elo 1,231, 2W/19D/3L (king 130, 13,000 nodes/move).
- Trial 2: Elo 1,248, 4W/14D/6L (king 175, 13,000 nodes/move).
- Trial 3: Elo 1,166, 6W/10D/8L (king 250 — rejected, it overvalues kings).
- Trial 4: Elo 1,138, 5W/18D/1L (king 175, 13,000 nodes/move; schedule kept it at depth-6).
- Trial 5: Elo 1,288, 4W/17D/3L (king 175, 16,000 nodes/move; 13 draws, 1 win vs nodes-32k).
- Shipped: king 175, PVS, 16,000 nodes/move, 20M trial node cap.
  King-175 trials averaged Elo 1,225; the shipped config scored 1,288
  on trial 5. Trials used 218–286s of thinking (limit 360s); slowest
  move 0.5s.
- Packed `main.py` is 4,053 bytes; the unpacked source (`engine.py`,
  kept beside the sessions, not committed) is 13,009 bytes.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Size rule

- `main.py` is at most 4,096 bytes as committed; the whole repository
  snapshot is at most 8,192 bytes, and no file is over 4,096 bytes.
- `main.py` reads, imports or execs no other file in the repository.

## License

MIT, see LICENSE.

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
