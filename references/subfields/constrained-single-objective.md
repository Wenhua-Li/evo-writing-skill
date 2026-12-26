# Subfield Pack: Constrained Single-Objective Optimization (COP)

Use this reference for manuscripts solving single-objective constrained optimization problems (COPs), focusing on constraint-handling techniques (CHTs), feasibility–objective trade-offs, and equality/inequality constraints in continuous or mixed spaces.

## 1. Core Problem Framing

In constrained single-objective optimization, the core challenge is guiding the search toward **feasible regions**—which may be tiny, narrow, disconnected, or defined by tight equality constraints—without trapping the population at suboptimal feasible points before reaching the global constrained optimum. Always separate **feasibility** from **objective quality**.

## 2. Canonical Terminology

- **Problem formulation:** `constrained optimization problem (COP)`, `inequality constraint` ($g_j(x) \le 0$), `equality constraint` ($h_k(x) = 0$, relaxed via tolerance $\delta$ such as $|h_k(x)| - \delta \le 0$), `constraint violation` ($G(x)$ or `CV`), `overall constraint violation`, `feasible region`, `infeasible region`, `feasible solution`, `infeasible solution`, `feasible ratio` ($\rho$), `active constraint`, `boundary of the feasible region`, `disconnected feasible regions`, `expensive constrained optimization problem (ECOP)`.
- **Constraint-handling techniques (CHTs):**
  - `feasibility rules` / `superiority of feasible solutions (SF)` (Deb's rules)
  - `penalty function` (`static`, `dynamic`, `adaptive`, `self-adaptive`, `death penalty`, `penalty coefficient`)
  - `stochastic ranking (SR)` (probability $P_f$ balancing objective vs. violation comparisons)
  - `epsilon-constrained method` ($\varepsilon$-level comparison and $\varepsilon$ decay schedule)
  - `multiobjective-based constraint handling` (treating objective and constraint violation as a bi-objective problem, e.g., `ATM`, `CW`, `CMODE`)
  - `repair operator` / `gradient-based repair` / `feasibility-preserving operator`
  - `ensemble of constraint-handling techniques (ECHT)`

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `CEC 2006` (`g01`–`g24`), `CEC 2010` (`C01`–`C18`, 10D/30D), `CEC 2017` (`C01`–`C28`), `CEC 2020 real-world constrained optimization suite`, classical engineering design problems (welded beam, pressure vessel, tension/compression spring, speed reducer).
- **Representative baselines:** `SRES`, `epsilon-DE` ($\varepsilon$DEg), `CMODE`, `FROFI`, `ECHT-DE`, `LSHADE44`, `CAL-SHADE`, `CORCO`, `DeCODE`.
- **Reporting metrics:** `feasible rate (FR)` (percentage of runs finding a feasible solution), `success rate` (reaching target accuracy within budget), `mean / median / best / worst feasible objective value`, `mean constraint violation` (when runs remain infeasible), `equality tolerance` ($\delta$), `function evaluations (FEs)`.

## 4. Authentic Idioms and Collocations

- `balance objective minimization and constraint satisfaction during the search`
- `convert each equality constraint into an inequality constraint using tolerance delta`
- `retain infeasible solutions with low objective values and small constraint violations`
- `compare candidate solutions using the superiority of feasible solutions rule`
- `achieve a 100% feasible rate across 25 independent runs under the stated FE budget`
- `combine constraint-handling techniques with differential evolution`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Omitting equality tolerance $\delta$:** Always preserve the exact relaxation tolerance (e.g., $\delta = 10^{-4}$) when equality constraints are present; results are not comparable across different $\delta$ values.
- **Ignoring infeasible runs in averages:** Never report mean objective values computed over a mix of feasible and infeasible solutions without reporting the feasible rate and mean constraint violation.
- **Penalty-tuning overclaim:** Performance obtained after hand-tuning problem-specific penalty coefficients cannot be framed as a general or parameter-free result.
- **Repair cost:** Gradient-based or iterative repair consumes extra objective/constraint evaluations or derivatives; report that overhead explicitly.
