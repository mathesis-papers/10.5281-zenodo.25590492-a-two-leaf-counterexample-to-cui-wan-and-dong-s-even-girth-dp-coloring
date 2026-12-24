# A two-leaf counterexample to Cui, Wan and Dong's even-girth DP-coloring problem

**Authors:** Haobo Ma, Wenlin Zhang

We answer Cui, Wan and Dong’s Problem 1 (arXiv:2602.06747v1, §1, p. 2) in the negative by adding two leaves to a theta graph. The resulting eight-vertex linear hypergraph has Berge girth four and equal DP and ordinary coloring counts for every integer k ≥ 2. An exact formula for the difference of these counts explains why the placement of the leaves matters.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25590493](https://doi.org/10.5281/zenodo.25590493)
- Concept DOI: [https://doi.org/10.5281/zenodo.25590492](https://doi.org/10.5281/zenodo.25590492)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [cui-wan-dong-2026-problem-1](https://mathesis-omega-research.apps.chrono-ai.fun/papers/cui-wan-dong-2026-problem-1?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A two-leaf counterexample to Cui, Wan and Dong's even-girth DP-coloring problem. Mathesis, version 2. https://doi.org/10.5281/zenodo.25590493

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/10faae66ff52d6bccc1261e8edfd1c0fe129fbb2/D5/S0/Certificates/Hypergraphs/CuiWanDongProblem1.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/10faae66ff52d6bccc1261e8edfd1c0fe129fbb2/D5/S0/Certificates/Hypergraphs/CuiWanDongProblem1.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
