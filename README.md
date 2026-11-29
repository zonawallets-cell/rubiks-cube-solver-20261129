# Rubik's Cube Solver

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A fast two-phase (Kociemba) Rubik's Cube solver, built for the
[make.fun bounty "Build the best Rubik's Cube solver, 29 November 2026"](https://make.fun).

## What it does

`main.ts` (Node 22, pure stdlib, no dependencies) reads ten scrambled cubes
from `/input/i001..i010/cube.txt` — each a 54-letter facelet string in
Kociemba order — and writes a move string for each to
`/output/<id>/solution.txt`, solving all ten inside one 60-second wall
budget. Solutions use the half-turn metric (U, U2, U' each count one move).

## How it works

- **Two-phase (Kociemba) search.** Phase 1 reaches the subgroup
  `<U, D, R2, F2, L2, B2>` (corners and edges oriented, slice edges in the
  middle layer) by IDA* over the twist / flip / slice coordinates, pruned by
  exact pair-distance tables (slice–twist, slice–flip). Phase 2 finishes
  inside the subgroup over the corner/edge permutation coordinates.
- **Multi-view search.** The cube is solved from 12 rotated views (two
  rotations per axis orientation). A rotated view changes the two-phase
  subgroup, so different views find different-length solutions; the
  shortest solution over all views wins. View order, search caps and node
  budgets are fixed, so two runs produce byte-identical output.
- **Fixed node budgets, never the clock.** The search counts nodes, so the
  output is deterministic. Table generation (move tables + pruning tables)
  runs once at startup; the whole set is solved in ~29s on the practice set.

## Practice-set score

`grade-local` on the kit's practice set: **684,838 / 1,000,000**
(10/10 answered, deterministic across two runs).

Per-instance solution lengths: i001 16, i002 19, i003 20, i004 20, i005 17,
i006 20, i007 20, i008 19, i009 20, i010 20 moves (par 14–16).

## Layout

- `main.ts` — the whole solver: cube model, coordinates, move/pruning
  tables, two-phase search, multi-view driver.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file for the make.fun entry.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
