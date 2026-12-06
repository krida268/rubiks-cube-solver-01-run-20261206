# Rubik's Cube Solver

A deterministic 3x3x3 Rubik's Cube solver in a single `main.ts` (Node 22, no dependencies). It reads
`/input/<id>/cube.txt` facelet strings (Kociemba U,R,F,D,L,B order) and writes a half-turn-metric solution
to `/output/<id>/solution.txt` for each cube.

The solver runs Herbert Kociemba's two-phase algorithm (cubejs-derived coordinates and pruning tables,
MIT) strengthened with extra all-moves pattern-database pruning tables. Each cube is searched from
several views — the cube itself, its inverse, and all 24 whole-cube rotations — under a fixed node
budget, and a branch-and-bound IDA* pass then tries to shorten the best solution. Budgets count search
nodes only, never the clock, so repeated runs produce byte-identical output. Every candidate solution is
verified against the input cube before it is accepted.

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/krida268/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/krida268/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
Entering on make.fun? Start here: https://make.fun/r/enzt809f
