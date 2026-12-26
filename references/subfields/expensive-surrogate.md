# Subfield Pack: Expensive, Surrogate-Assisted, and Data-Driven EC (SAEA)

Use this reference for manuscripts solving computationally expensive black-box optimization problems (EOPs / EMOPs) or offline/online data-driven evolutionary optimization, where exact objective or constraint evaluations are severely limited.

## 1. Core Problem Framing

The core trade-off is reducing the number of **exact (expensive) function evaluations** while managing **surrogate approximation error** and **model training/inference overhead**. Distinguish **online data-driven / surrogate-assisted optimization** (where new exact evaluations can be queried during the search) from **offline data-driven optimization** (where only a fixed historical dataset is available and no new exact evaluations occur during optimization).

## 2. Canonical Terminology

- **Problem & setting:** `computationally expensive optimization problem (EOP)`, `expensive multiobjective optimization problem (EMOP)`, `surrogate-assisted evolutionary algorithm (SAEA)`, `metamodel`, `data-driven evolutionary optimization (DDEO)`, `offline data-driven optimization`, `online data-driven optimization`, `multifidelity optimization`, `exact function evaluation` (`real evaluation` / `high-fidelity evaluation`), `surrogate prediction`, `approximation error`, `model uncertainty`, `curse of dimensionality`.
- **Surrogate models:** `Kriging` / `Gaussian process (GP)`, `radial basis function (RBF)` / `RBF network (RBFN)`, `polynomial response surface (PRS)`, `support vector regression (SVR)`, `random forest`, `classification-based surrogate`, `rank-based / pairwise-comparison surrogate`, `ensemble of surrogates`, `global surrogate` vs. `local surrogate`.
- **Sampling & model management:** `Design of Experiments (DoE)`, `Latin hypercube sampling (LHS)`, `model management strategy` (`generation-based`, `individual-based`, `population-based`), `prescreening`, `infill sampling criterion` (`infill criterion`), `acquisition function`, `Expected Improvement (EI)`, `Lower Confidence Bound (LCB)`, `Probability of Improvement (PoI)`, `multipoint / batched infill`, `parallel evaluation`, `archive of evaluated solutions`, `model update` / `retraining`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** Low-budget `Ellipsoid`, `Rosenbrock`, `Ackley`, `Griewank`, `Rastrigin`, `CEC` functions (10D–100D+ with 200–1,000 exact FEs); `ZDT`, `DTLZ`, `WFG`, `UF` (typically 200–500 exact FEs); engineering problems (`CFD`, `FEA`, `airfoil design`, `trauma system design`, `blast furnace`).
- **Representative baselines:** `EGO`, `ParEGO`, `MOEA/D-EGO`, `SMS-EGO`, `K-RVEA`, `GPEME`, `CSEA`, `SA-COSO`, `SHPSO`, `TT-DDEA`, `DDEA-SE`, `ESA`.
- **Reporting metrics:** Solution quality (`best/mean objective value`, `IGD`, `IGD+`, `HV`) at fixed exact FE budgets (e.g., 200, 300, 500, 1,000 exact FEs), **plus** `surrogate training/prediction time` (wall-clock overhead).

## 4. Authentic Idioms and Collocations

- `operate under a tightly limited budget of exact function evaluations`
- `initialize the archive using Latin hypercube sampling (LHS)`
- `construct a global Kriging model to approximate each objective function and estimate prediction uncertainty`
- `select promising candidate solutions for exact evaluation using the expected improvement (EI) infill criterion`
- `mitigate false optima caused by surrogate approximation errors`
- `report model-building and infill-optimization overhead alongside exact function evaluations`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Generations != exact FEs:** Never claim an SAEA is "efficient" because it runs for 20 generations; specify the exact number of true evaluations (initial DoE samples + infill queries).
- **Hidden model overhead:** Kriging scales as $O(n^3)$ in the number of training samples $n$ and becomes costly in high dimensions; never omit surrogate training/prediction time when claiming low computational cost.
- **Online vs. offline leakage:** In offline data-driven optimization, never evaluate candidate solutions on the true simulator during search—the true function is used **strictly** for post-hoc validation of final output solutions.
- **High-dimensional claims:** Surrogates built for 10–30 variables do not automatically generalize to 100–500 variables; bind scalability claims to tested dimensions.
