# Subfield Pack: Bilevel, Noisy, Uncertain, and Robust Optimization

Use this reference for manuscripts addressing bilevel / hierarchical optimization problems (BOPs), optimization under fitness noise or parameter uncertainty, robust single- or multiobjective optimization, or Robust Optimization Over Time (ROOT).

## 1. Core Problem Framing

These two closely related areas demand explicit modeling of **problem structure and uncertainty**:
- **Bilevel optimization:** An upper-level (leader) optimization problem contains a lower-level (follower) optimization problem as a constraint. Every upper-level decision vector $x_u$ requires locating the corresponding lower-level optimal response $x_l^*(x_u)$, making nested evaluation computationally intensive and inducing nonconvexity and disconnectedness.
- **Uncertain / noisy / robust optimization:** Objective values, decision variables, or environmental parameters are subject to noise or perturbation. Distinguish **finding a robust solution** (insensitive to perturbations in decision variables or environment) from **handling noisy fitness evaluations** (estimating true quality under measurement noise).

## 2. Canonical Terminology

- **Bilevel optimization:** `bilevel optimization problem (BOP)`, `upper-level (leader) problem`, `lower-level (follower) problem`, `upper-level decision variables` ($x_u$), `lower-level decision variables` ($x_l$), `nested structure`, `rational reaction set` / `lower-level optimal response mapping`, `optimistic formulation` vs. `pessimistic formulation`, `bilevel feasibility`, `Karush-Kuhn-Tucker (KKT) reformulation`, `surrogate-assisted bilevel EA`, `upper-level function evaluations (UL-FEs)`, `lower-level function evaluations (LL-FEs)`, `variable interaction between upper and lower levels`.
- **Noisy, uncertain, and robust optimization:** `fitness noise` (additive/multiplicative, Gaussian/uniform), `decision-variable perturbation`, `environmental parameter uncertainty`, `interval uncertainty`, `effective objective function` (expected value or worst-case value over a perturbation neighborhood), `robust solution`, `robust optimal solution`, `robust Pareto front`, `noise handling`, `explicit averaging / resampling`, `adaptive resampling`, `optimal computing budget allocation (OCBA)`, `fitness inheritance / neighborhood averaging`, `Robust Optimization Over Time (ROOT)`, `survival time`, `average fitness over time`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Bilevel benchmarks & baselines:** `SMD` (SMD1–SMD12), `TP` (TP1–TP10), `DS` (multiobjective bilevel), Stackelberg game models; baselines such as `BLEAQ`, `BLEAQ2`, `BL-CMA-ES`, `SABLA`, `B-NSGA-II`, `DBEA`, `N-BLEA`.
- **Noisy / robust benchmarks & baselines:** Noisy `BBOB` / `CEC` suites, Deb-Gupta robust multiobjective test problems, interval MaOPs, `MPB` configured for `ROOT`.
- **Reporting metrics:**
  - *Bilevel:* `upper-level accuracy` ($|F - F^*|$), `lower-level accuracy` ($|f - f^*|$), `lower-level feasibility`, and **both `UL-FEs` and `LL-FEs`**.
  - *Noisy / robust:* `true (noise-free) objective value` of returned solutions, `worst-case` or `expected objective under perturbation`, `variance / risk measure`, `sampling cost`, `survival time` (for ROOT).

## 4. Authentic Idioms and Collocations

- `minimize the upper-level objective subject to the optimality of the lower-level problem`
- `approximate the lower-level optimal response mapping using local quadratic or Kriging surrogates`
- `report upper-level and lower-level function evaluations separately`
- `allocate additional re-evaluations adaptively to solutions with overlapping confidence intervals`
- `evaluate robustness under decision-variable perturbations within radius delta`
- `distinguish nominal optimality from worst-case or expected performance under uncertainty`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Hiding lower-level FEs:** In bilevel optimization, reporting only upper-level generations or UL-FEs hides the dominant cost; both `UL-FEs` and `LL-FEs` must be clear.
- **Unverified lower-level optimality:** A slightly suboptimal lower-level solution can make an upper-level solution appear artificially better than the true bilevel optimum; always check lower-level accuracy and feasibility.
- **Confusing algorithm variance with robustness:** Low standard deviation across random seeds of a deterministic test function shows algorithmic consistency, **not** robustness to noise or perturbations. Reserve `robust` / `robustness` for explicit perturbation or uncertainty models.
- **Missing noise/perturbation specification:** Always keep the noise distribution, variance/signal-to-noise ratio, perturbation radius, and resampling count intact.
