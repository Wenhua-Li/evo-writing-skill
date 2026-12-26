# Subfield Pack: Many-Objective Optimization (MaOP)

Use this reference for manuscripts solving many-objective optimization problems (MaOPs), typically involving four or more conflicting objectives ($M \ge 4$), where Pareto dominance loses selection pressure.

## 1. Core Problem Framing

As the number of objectives $M$ grows, the proportion of nondominated solutions in a finite population rises sharply, causing **loss of selection pressure** under standard Pareto dominance. Additional difficulties include **dominance-resistant solutions (DRSs)**, exponential growth in the solutions needed to cover a high-dimensional Pareto front, irregular (degenerate, disconnected, inverted, or incomplete) Pareto fronts, high hypervolume computation cost, and visualization limits.

## 2. Canonical Terminology

- **Core problem terms:** `many-objective optimization problem (MaOP)`, `many-objective evolutionary algorithm (MaOEA)`, `high-dimensional objective space`, `proportion of nondominated solutions`, `loss of selection pressure`, `dominance resistance`, `dominance-resistant solutions (DRSs)`, `active diversity promotion`, `irregular Pareto front` (`degenerate`, `disconnected`, `inverted`, `scaled`), `objective reduction`, `redundant objectives`, `preference articulation`, `knee region`.
- **Algorithmic paradigms:**
  - *Reference-based / decomposition:* `reference vectors`, `reference points`, `weight vectors`, `weight vector adaptation`, `Das and Dennis simplex-lattice design`, `scalarizing function` (`weighted sum`, `Tchebycheff`, `penalty-based boundary intersection (PBI)`, `angle-penalized distance (APD)`), `niche count`, `perpendicular distance`.
  - *Modified dominance:* `epsilon-dominance`, `fuzzy Pareto dominance`, `grid dominance`, `cone dominance`, `theta-dominance`, `strengthened dominance relation (SDR)`, `L-optimality`.
  - *Density & indicator:* `shift-based density estimation (SDE)`, `knee-point-driven selection`, `hypervolume contribution`, `R2 indicator`, `IGD-NS`.
- **Visualizations (supplementary to indicators):** `parallel coordinates plot`, `radar chart`, `RadViz`, `heat map`, `dimensionality reduction projection`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `DTLZ` (DTLZ1–DTLZ7), `WFG` (WFG1–WFG9), `MaF` (MaF1–MaF15, covering irregular PFs), `Minus-DTLZ` / `Inverted DTLZ`, `multiline distance minimization problems (ML-DMP)`.
- **Representative baselines:** `NSGA-III`, `MOEA/D`, `MOEA/DD`, `RVEA`, `KnEA`, `GrEA`, `HypE`, `Two_Arch2`, `VaEA`, `Theta-DEA`, `SRA`, `IBEA`.
- **Performance indicators:** `IGD`, `IGD+`, `HV` (exact or Monte Carlo approximation—must state sample count and reference point), `R2`, `Delta_p`.

## 4. Authentic Idioms and Collocations

- `suffer from severe loss of selection pressure as the number of objectives increases`
- `associate each candidate solution with its nearest reference vector based on acute angle`
- `penalize poorly converged solutions via shift-based density estimation`
- `adapt reference vectors online to match irregular or degenerate Pareto fronts`
- `approximate hypervolume using Monte Carlo sampling for problems with more than 10 objectives`
- `normalize objective values using the estimated ideal and nadir points`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Regular-PF bias:** Fixed uniformly distributed reference vectors work well on simplex-shaped PFs (DTLZ1–4) but struggle on inverted, degenerate, or disconnected PFs (MaF, Minus-DTLZ); do not claim generality from DTLZ alone.
- **Normalization and nadir estimation:** Misestimated nadir points distort reference-vector association; report normalization clearly.
- **Visualizations are not proof:** Parallel coordinates plots illustrate spread and range but cannot substitute for formal indicators (`HV`, `IGD+`) or statistical tests.
- **HV computation cost:** When $M \ge 8$ or $10$, state whether `HV` is exact or Monte Carlo approximated (and the reference point used).
