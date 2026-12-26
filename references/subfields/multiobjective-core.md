# Subfield Pack: Multiobjective Optimization (Core EMO)

Use this reference for general multiobjective optimization (MOP / MOEA / EMO) manuscripts focusing on 2–3 objectives, dominance/decomposition/indicator frameworks, environmental or mating selection, variation operators, preference/knee-point methods, or general MOEA theory and indicators.

## 1. Core Problem Framing

Multiobjective optimization simultaneously minimizes or maximizes conflicting objective functions to obtain a well-converged, well-distributed **approximation set** of the true **Pareto front (PF)**. State the minimization/maximization convention explicitly and explain how each algorithmic mechanism affects **convergence**, **diversity**, or **computational complexity**.

## 2. Canonical Terminology

- **Foundations:** `multiobjective optimization problem (MOP)`, `multiobjective evolutionary algorithm (MOEA)`, `evolutionary multiobjective optimization (EMO)`, `decision space`, `objective space`, `decision vector`, `objective vector`, `Pareto dominance`, `weak dominance`, `strict dominance`, `nondominated solution`, `nondominated set`, `Pareto-optimal set (PS)`, `Pareto front (PF)` (never `Pareto frontier`), `approximation set`, `ideal point`, `nadir point`, `utopian point`, `extreme points / extreme solutions`, `knee point / knee region`, `trade-off solutions`.
- **Design paradigms:**
  - *Dominance-based:* `fast nondominated sorting`, `Pareto front rank`, `crowding distance`, `strength Pareto fitness`, `k-th nearest neighbor density`.
  - *Decomposition-based:* `decomposition`, `scalarizing subproblems`, `weight vectors`, `neighborhood`, `weighted sum`, `Tchebycheff approach`, `PBI`, `replacement size`.
  - *Indicator-based:* `hypervolume contribution`, `indicator-based selection`, `epsilon-indicator`, `R2 indicator`, `subset selection`.
- **Algorithmic stages:** `mating selection`, `reproduction / variation` (`SBX`, `polynomial mutation`, `DE operators`), `environmental selection`, `external archive`, `truncation operator`, `preference articulation` (`a priori`, `interactive`, `a posteriori`), `reference point`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `ZDT` (ZDT1–ZDT6), `UF` (CEC 2009), `DTLZ`, `WFG`, `BT`, `IMF`, `MOP` (complicated PS shapes).
- **Representative baselines:** `NSGA-II`, `MOEA/D`, `MOEA/D-DE`, `SPEA2`, `IBEA`, `SMS-EMOA`, `PAES`, `PESA-II`, `NSGA-III`.
- **Performance indicators (state direction, normalization, and reference point/set):**
  - *Combined convergence + diversity:* `Hypervolume (HV)` (higher is better), `IGD` / `IGD+` (lower is better), `R2`, `epsilon-indicator`.
  - *Convergence only:* `Generational Distance (GD)` (lower is better).
  - *Diversity/spread only:* `Spacing (SP)`, `Spread` ($\Delta$), `Pure Diversity (PD)`.
  - *Pairwise comparison:* `Set Coverage` ($C$-metric).

## 4. Authentic Idioms and Collocations

- `approximate the true Pareto front with balanced convergence and diversity`
- `partition the combined population into nondominated fronts`
- `decompose the MOP into a set of scalar optimization subproblems`
- `select parents from the local neighborhood of each subproblem`
- `normalize objective vectors before computing IGD+ and HV`
- `obtain a higher mean HV value under the specified reference point`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **PS vs. PF confusion:** `PS` lies in decision space; `PF` lies in objective space. Do not call the algorithm's output the "true Pareto front"—call it the `obtained nondominated set` or `approximated Pareto front`.
- **Single-indicator overclaim:** Winning on `IGD` alone does not guarantee Pareto compliance or better `HV`; note indicator properties and reference-set sensitivity.
- **Preference / knee methods:** When targeting a decision-maker's region of interest (ROI) or knee region, evaluate with preference-aware metrics (`R-HV`, `R-IGD`) and do not judge the method by full-PF spread unless intended.
- **Objective vs. fitness:** Do not call raw objective vectors "fitness" without defining how objectives are scalarized or ranked into fitness.
