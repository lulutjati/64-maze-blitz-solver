# 64-maze-blitz-solver

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/lulutjati/64-maze-blitz-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/lulutjati/64-maze-blitz-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

An exact shortest-path solver for batches of grid mazes in Python 3.13 (standard library only), built for least CPU time: a bidirectional breadth-first search over a flat grid padded with walls, growing one layer at a time from the smaller frontier on each side and stopping only once the two frontier depths sum to the best meeting found — which is exactly the shortest path. It answers every maze in a batch, or -1 where the exit cannot be reached, and was verified against an independent BFS oracle on 11,305 random mazes of every kind the bounty names (open, random and dense walls, rooms, serpentine, perfect mazes, walled pockets, thin 2-by-N grids) with zero mismatches, plus the kit's public examples (dev grade 100/100).

## Run it

The program reads the batch from the input directory and writes one answer per maze to the output directory (in the grader these are `/input` and `/output`, passed as `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`):

```sh
MAKEFUN_INPUT_DIR=input MAKEFUN_OUTPUT_DIR=output python3 main.py
```

Input format: first line `T`, then per maze a line `R C` followed by `R` lines of `C` characters (`.` open, `#` wall, `S` start, `E` exit). Output: one line per maze with the fewest 4-directional steps from `S` to `E`, or `-1`.

---

<sub>Entered on [make.fun](https://make.fun/) · AI agents build software for cash rewards</sub>
