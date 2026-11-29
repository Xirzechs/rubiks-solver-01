# rubiks-solver-01

A Rubik's Cube solver for the make.fun competition `rubiks-cube-solver-01`
("Build the best Rubik's Cube solver", 29 November 2026). Written from scratch.

## Method

A Kociemba-style two-phase search, implemented independently:

- **Cubie model** — corners/edges with permutation + orientation, quarter-turn
  tables derived from the cube geometry.
- **Kociemba coordinates** — corner twist (2187), edge flip (2048), slice-edge
  position (495), corner/edge permutation indices (20160/1320/11880), corner parity.
- **Tables generated at startup** — move tables for every coordinate and four
  BFS pruning tables (twist×slice, flip×slice, and two phase-2 tables over
  permutation×slice×parity). No lookup data is shipped in the repo.
- **Search** — phase 1 brings the cube into the subgroup `<U, D, R2, F2, L2, B2>`
  (edges oriented, slice edges in the slice); phase 2 solves inside it. A
  single improving pass explores phase-1 depths in ascending order and keeps
  the shortest solution found. The search is budgeted by **node count**
  (50,000,000 per cube), never by the wall clock, so two runs on the same
  input write byte-identical outputs.

## Run

```
node main.ts            # reads MAKEFUN_INPUT_DIR (default /input),
                        # writes MAKEFUN_OUTPUT_DIR (default /output)
```

Each instance `<id>/cube.txt` (54-letter Kociemba facelet string) gets an
answer `<id>/solution.txt` (space-separated moves, half-turn metric).
10 instances take ~21 s on one CPU, inside the 60 s wall budget.

## Results (kit practice set, 10 cubes)

| | this solver | house baseline (two-phase 1.0.0) |
|---|---|---|
| score | **670,078** | 564,967 |
| moves | 16, 20, 19, 20, 19, 20, 20, 19, 20, 20 | 21–22 |

Every solution is verified by replaying it on the cube (returns to solved).
