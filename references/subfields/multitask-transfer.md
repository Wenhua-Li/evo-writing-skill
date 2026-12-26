# Subfield Pack: Evolutionary Multitasking and Transfer Optimization (EMTO / ETO)

Use this reference for manuscripts solving multiple optimization tasks simultaneously (evolutionary multitasking / multifactorial optimization) or reusing knowledge from source tasks to solve target tasks (evolutionary transfer optimization / multiform optimization).

## 1. Core Problem Framing

Knowledge transfer across optimization tasks improves search convergence **only when tasks share useful structure** (inter-task similarity, overlapping optima, or aligned search subspaces). When tasks are unrelated or conflicting, indiscriminate transfer causes **negative transfer** and degrades performance relative to solving each task independently. Clearly distinguish **simultaneous multitasking** (solving $K$ tasks concurrently), **sequential transfer** (reusing historical source-task solutions/models for a new target task), and **multiform optimization** (using auxiliary problem formulations to aid a single target task).

## 2. Canonical Terminology

- **Core paradigms:** `evolutionary multitasking (EMT)`, `evolutionary multitask optimization (EMTO)`, `multifactorial optimization (MFO)`, `multifactorial evolutionary algorithm (MFEA)`, `evolutionary many-task optimization (EMaTO)`, `evolutionary transfer optimization (ETO)`, `multi-form optimization`, `sequential transfer`, `multisource transfer`, `auxiliary task`.
- **Canonical MFEA / EMTO concepts:** `unified search space` (typically $[0, 1]^D$), `encoding / decoding mapping`, `skill factor` ($\tau_i$), `factorial cost`, `factorial rank`, `scalar fitness`, `assortative mating`, `random mating probability (rmp)`, `vertical cultural transmission`, `implicit knowledge transfer` (via genetic crossover in a unified space) vs. `explicit knowledge transfer` (via learned mappings, domain adaptation, autoencoders, subspace alignment, or orthogonal transfer), `inter-task similarity`, `positive transfer`, `negative transfer`, `online transfer parameter estimation`, `dynamic resource allocation`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `CEC 2017 / 2019 / 2020 evolutionary multitasking benchmarks` (categorized by intersection of optima and inter-task similarity: `CI+HS`, `CI+MS`, `CI+LS`, `PI+HS`, `PI+MS`, `PI+LS`, `NI+HS`, `NI+MS`, `NI+LS`), multiobjective MTO suites (`MO-MTO`), many-task benchmarks (50+ tasks), and practical tasks (sparse reconstruction, dynamic flexible job-shop scheduling, satellite layout, constrained MOP auxiliary tasks).
- **Representative baselines:** `MFEA`, `MFEA-II`, `MFEA-AKT`, `G-MFEA`, `EMEA`, `SREMTO`, `MTEA-AD`, `MTDE`, `MTPSO`, `MO-MFEA`, `MO-MFEA-II`, `EMaTO-MKT`, plus the **single-task baseline** (identical optimizer run independently on each task with the same per-task FE budget).
- **Reporting metrics:** Per-task objective error (or `IGD`/`HV` for multiobjective tasks), standardized average score across tasks, transfer success rate / negative-transfer behavior across similarity levels, and **per-task vs. total function evaluations**.

## 4. Authentic Idioms and Collocations

- `solve multiple optimization tasks simultaneously within a unified search space`
- `estimate inter-task similarity online to adapt the random mating probability (rmp)`
- `suppress negative transfer when component tasks have low similarity or disjoint optima`
- `map solutions across heterogeneous decision spaces using an explicit linear or subspace mapping`
- `compare against single-task baselines under the same per-task evaluation budget`
- `allocate computational resources dynamically across tasks based on convergence progress`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Unfair FE accounting against single-task baselines:** If an EMTO algorithm solves $K$ tasks with $K \times B$ total FEs, each single-task baseline must receive budget $B$ per task—state the per-task budget explicitly.
- **Ignoring negative transfer:** Testing only high-similarity (`CI+HS` / `PI+HS`) pairs cannot justify general claims about robust transfer; negative-transfer performance on low-similarity (`NI+LS`) tasks must be reported.
- **Unreported transfer overhead:** Explicit mapping methods (autoencoders, kernel/subspace alignment, manifold learning) add non-trivial wall-clock overhead; report modeling cost separately from FEs.
- **Shifted-optimum artifacts:** In unified $[0,1]^D$ benchmarks, high-similarity optima can sit near the center of the search box; note whether zero-bias or shifted optima affect the comparison.
