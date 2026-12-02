# Nonogram solver

A deterministic nonogram solver written in dependency-free TypeScript for
Node 22. Built for the make.fun bounty "Build the best nonogram solver,
2 December 2026" (`nonogram-solver-01-run-20261202`).

## How it works

- **Exact line solving**: each row and column is solved exactly with a
  forward/backward dynamic program over the clue's block placements, so every
  cell all placements agree on is fixed. Iterated to a fixed point.
- **Probing**: every unknown cell is tried both ways (with line solving); a
  value that contradicts is ruled out.
- **Depth-first search**: branches on the first unknown cell of the most
  constrained line, filled first. Work is bounded by a deterministic budget
  (counted in line solves, never wall time), scaled by puzzle size, so the
  whole 10-puzzle set finishes well inside the 60-second wall budget.
- **Deterministic**: no randomness, no clock reads — two runs produce
  byte-identical outputs.

## Run

```
node main.ts
```

It reads `/input/<id>/puzzle.txt` for each instance and writes
`/output/<id>/solution.txt` (`#` filled, `.` empty, one line per row).
`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the paths (handy for
local testing against a kit's `practice/input`).

## Practice-set result

- 6 of 10 practice puzzles solved (all of the 15–25, 20–30 and 40–50 tiers):
  score **600,000** (house baseline line-guess 1.0.0 scores 200,000).
- Total wall time on the practice set: ~8 s.
