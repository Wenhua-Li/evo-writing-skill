# Subfield Pack: Genetic Programming, Symbolic Regression, and Hyper-Heuristics

Use this reference for manuscripts on genetic programming (GP), grammatical evolution (GE), symbolic regression, program synthesis, genetic improvement (GI), or GP-based hyper-heuristics (e.g., evolving dispatching rules or scheduling heuristics).

## 1. Core Problem Framing

Unlike fixed-length parameter optimization, GP evolves **variable-length executable structures** (syntax trees, linear instruction lists, graphs, or grammar-derived programs). Writing must address four core tensions: **program representation**, **code bloat (uncontrolled growth in program size)**, **generalization to unseen data/instances**, and **interpretability or deployability** of the evolved expressions or rules.

## 2. Canonical Terminology

- **GP paradigms:** `genetic programming (GP)`, `tree-based GP`, `linear genetic programming (LGP)`, `Cartesian genetic programming (CGP)`, `grammatical evolution (GE)`, `gene expression programming (GEP)`, `multiobjective genetic programming (MOGP)`, `strongly typed GP`, `semantic GP`, `geometric semantic GP (GSGP)`, `semantic backpropagation`, `symbolic regression`, `program synthesis`, `genetic improvement (GI)`.
- **Hyper-heuristics:** `hyper-heuristic`, `selection hyper-heuristic` (choosing among low-level heuristics) vs. `generation hyper-heuristic` (evolving new heuristics via GP), `dispatching rule`, `priority function`, `sequencing rule`, `routing rule`, `high-level search space` vs. `low-level heuristic`.
- **Representation & operators:** `function set`, `terminal set`, `context-free grammar (CFG)`, `production rules`, `ramped half-and-half initialization`, `subtree crossover`, `subtree mutation`, `point mutation`, `hoist mutation`, `protected division`, `constant optimization` (ephemeral random constants, nonlinear least squares), `depth limit`, `parsimony pressure`, `code bloat`, `intron` (non-coding / neutral code), `semantic diversity`, `phenotypic behavior`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** Symbolic regression suites (`SRBench`, `Nguyen`, `Keijzer`, `Vladislavleva`, `Korns`, `Feynman`, `UCI` datasets); program synthesis (`PSB1` / `PSB2`); hyper-heuristic / dispatching-rule suites (`DFJSS` dynamic flexible job-shop scheduling, uncertain `CARP`, `HyFlex`).
- **Representative baselines:** `standard GP`, `GSGP`, `NSGP` / `MOGP`, `SLIM-GSGP`, `Operon`, `PySR`, machine-learning regressors (`RF`, `XGBoost`, `MLP`, `SVR`), and manual domain dispatching rules (`SPT`, `EDD`, `ATC`, `WIQ`).
- **Reporting metrics:** **Out-of-sample test error** (`test RMSE`, `test MSE`, `NMSE`, `R^2`, classification accuracy, unseen scheduling instance cost), **program complexity** (`tree size` / `node count`, `tree depth`, `effective instruction length`), `training time`, and `generalization gap`.

## 4. Authentic Idioms and Collocations

- `evolve symbolic expressions over the specified function and terminal sets`
- `control code bloat through depth limits and parsimony pressure`
- `evaluate generalization on unseen test instances disjoint from the training set`
- `evolve dispatching rules via a genetic programming hyper-heuristic (GPHH)`
- `optimize numerical constants inside evolved expressions using local search`
- `report both test prediction error and median program size (number of nodes)`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Tree plot != interpretability:** Showing an evolved syntax tree or reporting fewer nodes does not prove human interpretability—keep claims bounded to `smaller expression size` or `fewer nodes` unless formal interpretability/domain evaluation is provided.
- **Training vs. test conflation:** Never report only training-set fitness as generalization performance; always distinguish training instances from held-out test instances.
- **Ignoring bloat cost:** Larger GP trees increase evaluation cost per generation and degrade generalization; report program size alongside accuracy whenever bloat control is discussed.
- **GSGP expression growth:** Geometric semantic operators can cause exponential tree growth unless simplification or compact representation is used; state that trade-off clearly when relevant.
