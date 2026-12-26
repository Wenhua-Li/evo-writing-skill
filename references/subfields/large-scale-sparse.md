# Subfield Pack: Large-Scale and Sparse Optimization (LSGO / LSMOP)

Use this reference for manuscripts addressing high-dimensional continuous optimization (`LSGO`, hundreds to thousands of decision variables), large-scale multiobjective/many-objective optimization (`LSMOP` / `LSMaOP`), or **sparse** large-scale multiobjective optimization where most optimal decision variables are zero.

## 1. Core Problem Framing

As the number of decision variables $D$ grows into the hundreds or thousands, the search space expands exponentially while the evaluation budget grows slowly. Standard variation operators that perturb all variables jointly produce few improving moves, and interaction among variables makes naive coordinate-wise search fail. For **sparse** problems, the additional difficulty is locating the small subset of nonzero variables without wasting evaluations on dense candidates.

## 2. Canonical Terminology

- **Problem structure:** `large-scale global optimization (LSGO)`, `large-scale multiobjective optimization problem (LSMOP)`, `high-dimensional decision space`, `curse of dimensionality`, `separability` (`fully separable`, `partially separable`, `fully nonseparable`, `overlapping subcomponents`), `variable interaction`, `interdependent variables`, `convergence-related variables`, `diversity-related variables`, `sparse Pareto-optimal solutions`, `sparsity level`, `nonzero decision variables`.
- **Major algorithmic routes:**
  - *Divide-and-conquer / decomposition:* `cooperative coevolution (CC)`, `context vector`, `subcomponent`, `variable grouping` (`random grouping`, `differential grouping (DG / DG2)`, `recursive differential grouping (RDG)`, `decision variable analysis (DVA)`, `decision variable clustering`, `contribution-based resource allocation (CBCC)`).
  - *Problem transformation & dimensionality reduction:* `problem transformation`, `weighted optimization framework (WOF)`, `problem reformulation`, `weight variables`, `manifold learning`, `autoencoder`, `random embedding`, `subspace search`.
  - *Direct search & specialized operators:* `competitive swarm optimizer (CSO)`, `level-based learning swarm optimizer (LLSO)`, `social learning PSO`, `pairwise competition`, `binary-real hybrid encoding` (for sparse problems: binary mask + real vector), `prior-information-guided initialization`, `sparse genetic operators`.

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `CEC 2010 / 2013 LSGO` (1,000D); `LSMOP` (LSMOP1–LSMOP9), `IMF`, `BT`, `WFG` / `DTLZ` scaled to 100–5,000D; `SMOP` (SMOP1–SMOP8) and real-world sparse tasks (feature selection, neural network training, portfolio optimization, sparse signal reconstruction, community detection).
- **Representative baselines:** `DECC-G`, `DECC-DG`, `CBCC`, `CCFR`, `CSO`, `LLSO`, `SHADE-ILS` (LSGO); `MOEA/DVA`, `LMEA`, `WOF`, `LSMOF`, `LMOCSO`, `DGEA`, `FDV` (LSMOP); `SparseEA`, `SparseEA2`, `PM-MOEA`, `MOEA/PSL`, `S-ECSO` (sparse LSMOP).
- **Indicators & cost:** Final error / objective value (LSGO); `IGD`, `IGD+`, `HV` (LSMOP); **decomposition / grouping FEs**, **total FEs**, and **runtime/memory scaling across $D$**.

## 4. Authentic Idioms and Collocations

- `decompose the high-dimensional decision space into interacting subcomponents`
- `detect pairwise variable interactions via differential grouping`
- `allocate computational budget across subcomponents according to their fitness contributions`
- `include the function evaluations consumed during variable grouping in the total budget`
- `encode each solution with a binary mask and a real vector to preserve sparsity`
- `reduce the dimensionality of each search update without fixing variable groups permanently`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Unaccounted decomposition FEs:** Variable-interaction detection (e.g., `DG`, `DVA`) consumes function evaluations; always include grouping FEs in the total FE budget for fair comparison.
- **Scalability overclaim:** Never call an algorithm `scalable` without specifying the tested dimension range (e.g., $D \in \{100, 500, 1000\}$) and showing how indicator quality, FEs, and runtime behave as $D$ increases.
- **Separability bias:** Algorithms that assume clean separability or non-overlapping groups can degrade on fully nonseparable or overlapping problems; report this boundary explicitly.
- **Sparse vs. dense scope:** Sparse-specialized operators rely on most optimal variables being zero and may lose accuracy on dense problems; state the sparsity assumption clearly.
