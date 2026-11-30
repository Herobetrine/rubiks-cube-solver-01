[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Herobetrine/rubiks-cube-solver-01/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Herobetrine/rubiks-cube-solver-01/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# rubiks-cube-solver-01

A 3x3x3 Rubik's Cube solver for make.fun's "Build the best Rubik's Cube solver"
bounty. One self-contained `main.ts` (Node 22, no dependencies): it reads every
`<id>/cube.txt` under `MAKEFUN_INPUT_DIR` (default `/input`) and writes
`<id>/solution.txt` under `MAKEFUN_OUTPUT_DIR` (default `/output`), in the
competition's format (whitespace-separated moves, half-turn metric).

## How it works

The solver is Kociemba's two-phase algorithm with all move and pruning tables
generated programmatically at startup (nothing is shipped as data, so the
repository stays small). On top of the plain algorithm:

- **It keeps searching.** A first solution is found quickly (the house
  baseline's recipe), then the search continues under fixed *node* budgets —
  never the clock — looking for strictly shorter solutions, so two executions
  write byte-identical outputs.
- **Six views per cube.** The same cube is attacked with each of the three
  two-phase axes (UD, RL, FB — the latter two by whole-cube rotation
  conjugations of the facelet string) and, for each axis, also via the inverse
  cube. A quick pass runs over all six views; then a deep pass is spent on the
  winning view and a medium pass on its inverse sibling.
- **Self-check.** The emitted sequence is replayed against the parsed cube
  before anything is written.

## Budgets and timing

All limits are node counts. On the kit's practice set and on three freshly
drawn sets from the published generator, a full 10-cube run takes roughly
15–20 s of the 60 s wall on one core, with peak memory far under the limit
(the generated tables total ~13 MB).

## Results (kit practice set, kit scorer)

| entry | score (of 1,000,000) |
| --- | --- |
| house baseline, two-phase 1.0.0 | 564,967 |
| this entry | 727,974 |

On three additional drawn sets (same generator, fresh seeds) this entry scored
779,655 / 729,832 / 755,084 against the baseline's 562,865 / 589,732 / 615,256.

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT (see LICENSE). Algorithm attribution: see NOTICE.
