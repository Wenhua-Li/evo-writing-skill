# Subfield Pack: Multimodal Multiobjective Optimization (MMOP)

Use this reference for manuscripts targeting multimodal multiobjective optimization problems (MMOPs), where multiple distinct Pareto-optimal solutions in the decision space map to identical or nearly identical objective vectors on the Pareto front.

## 1. Core Problem Framing

Unlike standard multiobjective optimization—which focuses on approximating the Pareto front (PF) in the objective space—MMOP requires locating **all equivalent Pareto-optimal sets (PSs)** in the decision space while maintaining convergence and diversity in both spaces. State explicitly whether the problem involves global PSs only or also **local Pareto fronts / local PSs**.

## 2. Canonical Terminology

- **Core problem terms:** `multimodal multiobjective optimization problem (MMOP)`, `multimodal multiobjective evolutionary algorithm (MMOEA / MMEA)`, `equivalent Pareto-optimal solutions`, `multiple Pareto-optimal sets (PSs)`, `overlapping objective vectors`, `local Pareto front`, `global Pareto front`, `decision-space diversity`, `objective-space diversity`, `imbalance between convergence and diversity`.
- **Algorithmic mechanisms:** `niching`, `speciation`, `ring topology`, `special crowding distance (SCD)`, `double-niched crowding`, `decision-space crowding distance`, `clustering-based environmental selection`, `affinity propagation clustering`, `hierarchy ranking`, `two-archive strategy`, `convergence-first vs. diversity-first selection`, `mating restriction`, `local neighborhood recombination`, `subset selection`.
- **Spatial precision:** Always distinguish **decision space** ($\Omega$ / $\mathbb{R}^D$, where PSs reside) from **objective space** ($\mathbb{R}^M$, where the PF resides). Never refer to "Pareto front diversity in the decision space."

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `MMF` suite (MMF1–MMF15), `SYM-PART`, `Omni-test`, `IDMP` (imbalanced/distance-based MMOPs), `CEC 2019 / 2020 MMOP` benchmark suites, `CMMOP` (constrained MMOPs), and domain tasks such as `space mission design`, `rocket engine design`, or `protein structure prediction`.
- **Representative baselines:** `DN-NSGA-II`, `MO_Ring_PSO_SCD`, `TriMOEA-TA&R`, `DNEA`, `MMOEA/DC`, `CPDEA`, `MMEA-WI`, `HREA`.
- **Performance indicators (specify space and direction):**
  - **Decision space:** `IGDX` (Inverted Generational Distance in decision space; lower is better), `PSP` (Pareto Set Proximity; higher is better), `CR` (Cover Rate; higher is better), `rPSP`.
  - **Objective space:** `IGDF` / `IGD` (lower is better), `HV` (Hypervolume; higher is better).

## 4. Authentic Idioms and Collocations

- `multiple distinct Pareto-optimal solutions correspond to the same objective vector`
- `maintain diversity in both the decision space and the objective space`
- `locate all equivalent Pareto-optimal sets simultaneously`
- `preserve solutions across disconnected niches in the decision space`
- `balance convergence and decision-space diversity when equivalent PSs differ in search difficulty`
- `evaluate decision-space approximation quality using IGDX and PSP`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Objective-only evaluation:** Showing only `IGD` or `HV` cannot support claims about locating multiple equivalent PSs; decision-space metrics (`IGDX`, `PSP`, or decision-space plots) are required.
- **Decision-space degradation:** Improving `IGDX` at the expense of objective-space convergence (`IGDF`/`HV`) must be reported candidly, without calling the result overall improvement.
- **Imbalanced MMOPs:** If equivalent PSs differ in convergence difficulty or basin size, state that property explicitly; uniform niching claims require evidence on imbalanced instances (e.g., `IDMP`).
- **Local vs. global PSs:** Clearly specify whether local Pareto-optimal solutions are intended targets or unwanted traps.
