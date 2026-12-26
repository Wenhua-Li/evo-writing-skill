# Subfield Pack: Dynamic and Non-Stationary Optimization (DOP / DMOP)

Use this reference for manuscripts solving dynamic optimization problems (DOPs) or dynamic multiobjective optimization problems (DMOPs), where objective functions, constraints, decision variables, or the number of objectives change over time.

## 1. Core Problem Framing

The objective in dynamic optimization is **not** a single static convergence event, but **continuously detecting and tracking** moving optima or time-varying Pareto fronts/sets (`POF` / `POS`) across environmental changes under tight per-environment budgets. Specify **what** changes (objectives, constraints, landscape topology, or objective count), **how severely** ($n_t$), **how frequently** ($\tau_t$), and whether the algorithm knows when a change occurs or must detect it.

## 2. Canonical Terminology

- **Problem & change taxonomy:** `dynamic optimization problem (DOP)`, `dynamic multiobjective optimization problem (DMOP)`, `dynamic constrained multiobjective optimization problem (DCMOP)`, `dynamic multiobjective evolutionary algorithm (DMOEA)`, `non-stationary environment`, `time-varying objective function`, `changing Pareto front (PF(t) / POF(t))`, `changing Pareto set (PS(t) / POS(t))`, `change severity` ($n_t$), `change frequency` ($\tau_t$), `abrupt change` vs. `gradual change`, `periodic / recurrent change`, `time-linkage problem` (current decisions affect future environments), `changing number of objectives`, `Robust Optimization Over Time (ROOT)`.
- **Change-handling mechanisms:** `change detection` (`re-evaluation of detector/sentry solutions`, `population-based detection`), `change response strategy`, `diversity introduction` (`hypermutation`, `random immigrants`), `diversity maintenance` (`multipopulation`, `exclusion`, `anti-convergence`), `memory / archive reuse` (explicit or implicit memory for recurrent environments), `prediction-based response` (`population prediction strategy (PPS)`, `Kalman filter`, `autoregressive model`, `transfer learning / domain adaptation`, `manifold transfer`, `centroid/knee-point prediction`).

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `Moving Peaks Benchmark (MPB)`, `GDBG` (Generalized Dynamic Benchmark Generator), `GMPB` (single-objective); `FDA` (FDA1–FDA5), `dMOP` (dMOP1–dMOP3), `DF` (CEC 2018 DF1–DF14), `JY`, `F5–F10` (multiobjective).
- **Representative baselines:** `mQSO`, `CPSO`, `SPSO`, `AMSO` (DOP); `DNSGA-II`, `PPS`, `Tr-DMOEA`, `SGEA`, `KT-DMOEA`, `MMTL-DMOEA`, `AE-DMOEA`, `RMMEDA` (DMOP).
- **Performance indicators:**
  - *Single-objective DOP:* `offline error` (lower is better), `offline performance`, `best-before-change error`, `tracking accuracy`.
  - *Multiobjective DMOP:* `MIGD` (mean IGD across all time steps; lower is better), `MHV` (mean HV across all time steps; higher is better), `DMIGD`, `stability / reactivity` metrics.

## 4. Authentic Idioms and Collocations

- `track the moving Pareto-optimal set across successive environmental changes`
- `detect environmental changes by re-evaluating a fixed subset of detector solutions`
- `reinitialize part of the population when a change is detected`
- `predict the initial population for the new environment from historical centroids`
- `control change severity n_t and change frequency tau_t across test configurations`
- `report mean IGD (MIGD) and mean HV (MHV) averaged over all environmental changes`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Static evidence for dynamic claims:** Static-benchmark convergence does not validate a dynamic optimizer; evaluation must span multiple environmental changes across varied $(\tau_t, n_t)$ pairs.
- **Oracle vs. detected changes:** State explicitly whether environmental changes are signaled to the algorithm or detected via re-evaluations—and count detector re-evaluations in the evaluation budget.
- **Linearity / predictability assumptions:** Prediction-based DMOEAs excel when changes follow smooth or correlated dynamics but can suffer negative transfer under abrupt, random, or non-stationary shifts; note that scope clearly.
- **Evaluation timing:** Specify whether metrics are recorded just before each environmental change or continuously across generations.
