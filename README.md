# Rubik's Cube Solver — Kociemba Two-Phase

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![make.fun · rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/charlyies/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![make.fun · reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/charlyies/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver in a single file of plain JavaScript, written for the
[make.fun bounty rubiks-cube-solver-01-run-20261129](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129).
It reads ten scrambled cubes and writes a short solving sequence for each.

## How it works

The solver is Herbert Kociemba's two-phase algorithm, built from scratch in
this repository:

- **Phase 1** turns the cube into a member of the subgroup where every
  corner and edge is oriented and the middle-layer edges sit in the middle
  layer. It searches depth-first with pruning tables built by breadth-first
  search over the twist, flip and slice coordinates.
- **Phase 2** finishes the cube using only moves that keep it inside that
  subgroup (quarter turns of U and D, half turns of the other four faces),
  again depth-first with pruning tables over the corner and edge coordinates.
- The search is staged: it first secures a solution of at most 22 moves,
  then targets at most 20, then tries once more to shave a move off.
  Everything is budgeted by node count, never by the wall clock, so two runs
  on the same cubes write byte-identical answers.

The whole program is one file, `main.ts`, using only Node's built-in
modules. It builds its tables at startup (about two seconds) and then solves
a set of ten cubes in about thirty seconds, inside the competition's
sixty-second limit.

## Practice results

On the kit's practice set (ten cubes), the official scorer gives:

- **Score: 679,844 / 1,000,000** — every instance answered, all solved.
- Solution lengths: 16, 20, 19, 20, 19, 19, 20, 19, 19, 20 moves.
- That beats the practice reference of 665,843 and the house baseline
  (make.fun's own two-phase solver) of 564,967.
- Two runs on the same set write byte-identical `solution.txt` files.
- Thirty extra random scrambles (16–18 moves) were all solved, median
  19 moves.

## Run it

```sh
MAKEFUN_INPUT_DIR=<dir with i001..i010/cube.txt> \
MAKEFUN_OUTPUT_DIR=<output dir> \
node main.ts
```

Each instance is a directory holding `cube.txt` (the 54-letter facelet
string in Kociemba's order, faces U, R, F, D, L, B). The answer is
`solution.txt` in the matching output directory: moves separated by white
space, or an empty file when every search failed.

## License

MIT — see `LICENSE`.
