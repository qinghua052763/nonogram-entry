# Nonogram Solver

![make.fun](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)

Entry for [make.fun bounty nonogram-solver-01-run-20261202](https://make.fun/bounty/nonogram-solver-01-run-20261202).

Owner: qinghua052763

## What it does

`main.ts` solves nonogram puzzles: reads `puzzle.txt` (width, height, row clues, column clues) from `MAKEFUN_INPUT_DIR/<id>/` and writes `solution.txt` (`#` filled, `.` empty) to `MAKEFUN_OUTPUT_DIR/<id>/`.

- Small/medium puzzles: exact line solving (DP per line) + probing + depth-first backtracking.
- Large puzzles (60-70): belief propagation with weighted line marginals + agreement decimation, deterministic with fixed iteration budgets.

No network, no clock reads, deterministic output. Node 22, standard library only.

## Local test

```sh
mkdir -p /tmp/nono-out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=/tmp/nono-out node main.ts
```

Practice result: 9/10 solved (score 900000 on practice set), ~30s total.

## License

MIT
