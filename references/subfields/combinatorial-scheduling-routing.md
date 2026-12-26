# Subfield Pack: Combinatorial, Scheduling, Routing, and Discrete Optimization

Use this reference for manuscripts solving discrete and combinatorial optimization problems, including routing, scheduling, graph/tree problems, packing, assignment, and hybrid memetic or ant-colony algorithms.

## 1. Core Problem Framing

Combinatorial optimization operates on discrete, often NP-hard structures (permutations, graphs, trees, assignments, schedules) where **representation legality, neighborhood structure, and problem-specific local search** dominate performance. Explain how candidate solutions are encoded, whether variation operators preserve feasibility or require repair, and how evolutionary global search interacts with local search.

## 2. Canonical Terminology

- **Problem classes:** `combinatorial optimization problem`, `discrete optimization`, `NP-hard`, `traveling salesman problem (TSP)`, `vehicle routing problem (VRP / CVRP / VRPTW)`, `capacitated arc routing problem (CARP)`, `job-shop scheduling problem (JSSP)`, `flexible job-shop scheduling problem (FJSP)`, `permutation flowshop scheduling problem (PFSP)`, `knapsack problem`, `quadratic assignment problem (QAP)`, `minimum spanning tree (MST)`, `graph coloring`, `bin packing`, `cutting stock`, `facility location`, `set covering`.
- **Representations & operators:** `permutation-based encoding`, `binary encoding`, `direct graph/tree representation` (e.g., `node-depth-degree representation`), `random-key encoding`, `order crossover (OX)`, `partially mapped crossover (PMX)`, `edge recombination crossover (ERX)`, `edge assembly crossover (EAX)`, `swap`, `insert`, `inversion`, `2-opt`, `3-opt`, `Or-opt`, `relocate`, `critical-path neighborhood`, `feasibility-preserving operator`, `repair heuristic`, `decoding scheme` (e.g., `split procedure` for routing, active/semi-active schedule decoding).
- **Algorithmic paradigms:** `memetic algorithm (MA)`, `ant colony optimization (ACO)` (`pheromone trail`, `pheromone evaporation`, `heuristic information`, `solution construction`), `variable neighborhood search (VNS)`, `iterated local search (ILS)`, `tabu search (TS)`, `simulated annealing (SA)`, `large neighborhood search (LNS)`, `destroy-and-repair`.
- **Domain objectives:** `makespan` ($C_{\max}$), `total weighted tardiness`, `total flow time`, `total route distance/cost`, `number of vehicles`, `energy consumption`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `TSPLIB` (TSP), `Solomon` / `Gehring-Homberger` / `Augerat` / `Uchoa` (VRP/CVRP/VRPTW), `gdb` / `val` / `egl` / `Beullens` (CARP), `Taillard` / `Brandimarte` / `Fattahi` / `Demirkol` (scheduling), `QAPLIB` (QAP), `DIMACS` (graph coloring).
- **Representative baselines:** Problem-specific state-of-the-art heuristics (e.g., `LKH` for TSP, `HGS` for CVRP, `MAENS` for CARP), exact solvers (`CPLEX`, `Gurobi`, branch-and-bound on small/medium instances), and comparable memetic/ACO/GA baselines.
- **Reporting metrics:** `best-known solution (BKS)`, `percentage gap to BKS` (or `relative percentage deviation (RPD)`), `best / mean / standard deviation` across independent runs, `wall-clock time` (with CPU model, language, and thread count), and `instance scale` (nodes, edges, jobs, machines).

## 4. Authentic Idioms and Collocations

- `represent each candidate schedule as an operation-sequence and machine-assignment pair`
- `apply problem-specific local search along the critical path to reduce makespan`
- `preserve tour legality without requiring a separate repair step`
- `balance global exploration via crossover with local exploitation via variable neighborhood search`
- `report the best and mean percentage gaps relative to the best-known solutions (BKS)`
- `compare all methods under the same wall-clock time limit on identical hardware`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Invalid continuous-to-discrete transfers:** Never describe applying continuous operators (like standard DE or PSO) to permutations or graphs without explaining the encoding/decoding map and its locality/redundancy effects.
- **Weak-baseline bias:** Comparing a specialized memetic algorithm only against vanilla GA or PSO on TSP/VRP/FJSP while ignoring strong domain heuristics or exact solvers on small instances weakens validity; keep comparison scope explicit.
- **Misleading FE comparisons:** When local search evaluates incremental move deltas (partial updates) much faster than full objective evaluations, comparing by raw full-evaluation counts is misleading; preserve wall-clock time and hardware conditions clearly.
- **Instance-class boundaries:** Performance on small or structured instances does not guarantee scaling to large or tightly constrained instances; state the tested instance sizes.
