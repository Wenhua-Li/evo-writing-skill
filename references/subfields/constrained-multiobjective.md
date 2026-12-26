# Subfield Pack: Constrained Multiobjective Optimization (CMOP)

Use this reference for manuscripts addressing constrained multiobjective optimization problems (CMOPs), where algorithms must balance convergence, diversity, and feasibility across complex feasible and infeasible regions.

## 1. Core Problem Framing

CMOP difficulty arises from the geometric relationship between the **unconstrained Pareto front (UPF)** and the **constrained Pareto front (CPF)**, as well as the shape of the feasible region (disconnected, narrow, sparse, or separated by large infeasible barriers). State clearly whether constraints act in the decision space, the objective space, or both.

## 2. Canonical Terminology

- **Problem & geometry:** `constrained multiobjective optimization problem (CMOP)`, `constrained many-objective optimization problem (CMaOP)`, `constrained multiobjective evolutionary algorithm (CMOEA)`, `feasible region`, `infeasible region`, `infeasible barrier`, `disconnected feasible regions`, `feasible solution`, `infeasible solution`, `equality and inequality constraints`, `overall constraint violation (CV)`, `degree of constraint violation`, `constrained Pareto front (CPF)`, `unconstrained Pareto front (UPF)`, `feasible ratio`.
- **Constraint-handling techniques (CHTs):** `constrained dominance principle (CDP)`, `epsilon-constrained method` ($\varepsilon$-constrained), `stochastic ranking`, `adaptive penalty function`, `multiobjective constraint handling` (treating CV as an extra objective), `repair operator`, `push and pull search (PPS)`, `two-archive strategy` (convergence-oriented vs. diversity-oriented archive), `coevolutionary framework` (main population vs. auxiliary population), `multistage / two-stage search`, `feasibility-first selection`, `infeasible-solution utilization`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `MW` (Ma and Wang), `LIR-CMOP` (large infeasible regions), `DAS-CMOP` (difficulty-adjustable and scalable), `DOC` (decision and objective constraints), `C-DTLZ`, `DC-DTLZ`, `CF`, `CTP`, `real-world CMOPs` (e.g., `RWMOP`).
- **Representative baselines:** `NSGA-II-CDP`, `C-MOEA/D`, `C-TAEA`, `PPS`, `ToP`, `CCMO`, `CMOEA-MS`, `EMCMO`, `URCMO`, `MOEA/D-IEpsilon`.
- **Performance indicators:** `IGD` / `IGD+`, `HV` (computed strictly on **feasible** solutions unless stated otherwise), `feasible rate` / `feasibility ratio` (fraction of runs finding at least one feasible solution, or fraction of feasible solutions in the final population), `mean constraint violation`.

## 4. Authentic Idioms and Collocations

- `balance convergence, diversity, and feasibility simultaneously`
- `cross large infeasible regions to reach disconnected feasible subregions`
- `exploit promising infeasible solutions with small constraint violations`
- `evolve an auxiliary population without considering constraints to locate the UPF`
- `compare candidate solutions using the constrained dominance principle (CDP)`
- `compute IGD and HV over the feasible nondominated solutions obtained in each run`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Reporting IGD/HV without feasibility:** Never report objective indicators without stating how infeasible runs or partially feasible populations were handled (e.g., `NaN`, worst-value imputation, or feasible rate).
- **Conflating feasible with optimal:** A `feasible solution` satisfies all constraints; it is not automatically high-quality or Pareto-optimal.
- **Ignoring UPF–CPF relationship:** Methods that rely on an unconstrained auxiliary population can lose effectiveness when the UPF is far from the CPF or when feasible regions are tiny; state this boundary where supported by results.
- **Constraint evaluation cost:** If constraint evaluation is computationally expensive or repair consumes extra function evaluations, account for that cost separately.
