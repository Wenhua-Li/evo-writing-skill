# Subfield Pack: Single-Objective Multimodal Optimization and Niching (MMO)

Use this reference for manuscripts addressing single-objective multimodal optimization (MMO), where the goal is to locate multiple global optima—or multiple high-quality local optima—simultaneously across a multimodal fitness landscape.

## 1. Core Problem Framing

Unlike unimodal or global single-objective optimization (which seeks a single best solution), multimodal optimization requires **forming and maintaining stable subpopulations (niches)** around distinct optima simultaneously without letting the population collapse onto a single peak. State explicitly whether the target is all global optima or both global and specified local optima.

## 2. Canonical Terminology

- **Problem concepts:** `multimodal optimization (MMO)`, `multimodal fitness landscape`, `multiple global optima`, `multiple local optima`, `basin of attraction`, `peak`, `niche`, `subpopulation`, `species`, `decision-space diversity`, `premature collapse onto a single peak`.
- **Niching and speciation mechanisms:** `niching`, `speciation`, `fitness sharing`, `crowding` (`deterministic crowding`, `probabilistic crowding`, `restricted tournament selection (RTS)`), `clearing`, `clustering-based niching` (`k-means`, `affinity propagation`, `nearest-better clustering (NBC)`), `ring topology`, `locally informed particle swarm (LIPS)`, `species-based PSO (SPSO)`, `neighborhood-based mutation` (`DE/nrand/1`, `NCDE`, `NSDE`), `hill-valley detection`, `dynamic archive`, `tabu/repulsion region`, `multiobjectivization` (recasting MMO as a multiobjective problem to preserve diversity).
- **Parameters to specify:** `niche radius` ($\sigma_{\text{share}}$ or $r$), `neighborhood size`, `cluster count`, `species seed`, `accuracy level` ($\varepsilon$).

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `CEC 2013 niching benchmark suite` (`F1`–`F20`, spanning 1D–20D with known global optima), composite multimodal test functions, multi-solution discrete problems (e.g., multi-solution TSP).
- **Representative baselines:** `CDE`, `SDE`, `NCDE`, `NSDE`, `dADE/nrand`, `LIPS`, `R2PSO`, `R3PSO`, `FER-PSO`, `LoTFWA`, `NEA2`, `PNPCDE`, `ANDE`, `RSCMSA`.
- **Performance indicators (must state accuracy level $\varepsilon$ and MaxFEs):**
  - `Peak Ratio (PR)`: average fraction of known global optima found within accuracy threshold $\varepsilon$ across independent runs (higher is better).
  - `Success Rate (SR)`: fraction of runs that locate all known global optima within $\varepsilon$ (higher is better).
  - `Maximum Peak Ratio (MPR)` or `found peaks` when peak quality varies.

## 4. Authentic Idioms and Collocations

- `locate multiple global optima simultaneously within the stated accuracy level`
- `maintain stable niches across distinct basins of attraction`
- `avoid requiring a predefined niche radius that depends on problem geometry`
- `restrict recombination to neighboring individuals within the same species`
- `report peak ratio (PR) and success rate (SR) at five accuracy levels from 1e-1 to 1e-5`
- `prevent duplicate convergence to previously located peaks`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Omitting accuracy thresholds $\varepsilon$:** `PR` and `SR` depend strongly on $\varepsilon$ and `MaxFEs`; never report `PR` without both.
- **Hidden niche-size sensitivity:** Calling a niching algorithm "parameter-free" when it relies on a fixed neighborhood size $k$ or cluster count is inaccurate; state how neighborhood scale is set.
- **Conflating MMO with MMOP:** Single-objective MMO searches for multiple optima of one scalar objective; multimodal multiobjective optimization (MMOP) searches for multiple equivalent Pareto-optimal sets across conflicting objectives. Keep the acronyms and metrics separate (`PR`/`SR` vs. `IGDX`/`PSP`).
- **Unknown peak counts:** When evaluating problems where the number of optima is unknown, state explicitly how distinct optima are identified and deduplicated.
