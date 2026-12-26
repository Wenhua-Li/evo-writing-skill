# Subfield Pack: Continuous Black-Box Metaheuristics (DE, PSO, ES, EDA, Memetic)

Use this reference for manuscripts focusing on continuous real-parameter optimization algorithms, variation operators, parameter adaptation, and hybrid metaheuristics—specifically Differential Evolution (`DE`), Particle Swarm Optimization (`PSO`), Evolution Strategies (`ES`/`CMA-ES`), Estimation of Distribution Algorithms (`EDA`), and continuous Memetic Algorithms (`MA`).

## 1. Core Problem Framing

Continuous black-box optimization targets high-accuracy minimization of nonseparable, ill-conditioned, rotated, or multimodal real-valued functions under fixed function-evaluation budgets. Because each algorithm family has strict technical terminology and update mechanics, never blur paradigms or hide concrete update rules behind biological or software metaphors.

## 2. Canonical Terminology by Paradigm

- **Differential Evolution (DE):** `target vector`, `donor vector` (or `mutant vector`), `trial vector` (standard DE term—keep intact), `mutation strategy` (`DE/rand/1`, `DE/best/1`, `DE/current-to-pbest/1`, `DE/current-to-rand/1`), `scale factor` ($F$), `crossover rate` ($Cr$), `binomial crossover` vs. `exponential crossover`, `external archive` (storing inferior replaced solutions), `success-history-based parameter adaptation` (`SHADE`, `L-SHADE`, `JADE`, `SaDE`, `jDE`), `linear population size reduction (LPSR)`, `one-to-one greedy selection`.
- **Particle Swarm Optimization (PSO):** `particle`, `position vector`, `velocity vector`, `velocity clamping`, `inertia weight` ($w$), `acceleration coefficients` ($c_1, c_2$), `personal best (pbest)`, `global best (gbest)`, `local best (lbest)`, `neighborhood topology` (`ring`, `von Neumann`, `star`, `dynamic topology`), `exemplar selection`, `comprehensive learning (CLPSO)`, `social learning`, `swarm stagnation`, `velocity explosion`.
- **Evolution Strategies (ES / CMA-ES):** `(\mu + \lambda)-ES`, `(\mu, \lambda)-ES`, `(\mu/\mu_w, \lambda)-ES`, `step size` ($\sigma$), `cumulative step-size adaptation (CSA)`, `covariance matrix adaptation (CMA-ES)`, `evolution path`, `rank-one update`, `rank-mu update`, `invariance` (`rotation invariance`, `translation invariance`, `order-preserving transformation invariance`), `restart strategy` (`IPOP-CMA-ES`, `BIPOP-CMA-ES`).
- **Estimation of Distribution Algorithms (EDA):** `probabilistic model`, `marginal distribution`, `Gaussian distribution`, `covariance estimation`, `model sampling`, `model update`, `premature variance shrinkage`, `model-building cost`.
- **Memetic Algorithms (MA) & Parameter Control:** `global search`, `local search` (`Nelder-Mead`, `SQP`, `BFGS`, `Powell`, `coordinate search`), `local-search frequency`, `local-search intensity / budget`, `Lamarckian learning` vs. `Baldwinian learning`, `parameter tuning` (offline) vs. `parameter control` (`deterministic`, `adaptive`, `self-adaptive`).

## 3. Standard Benchmarks, Baselines, and Indicators

Preserve exact names when provided by the author (never invent missing ones):
- **Benchmarks:** `CEC 2005 / 2013 / 2014 / 2017 / 2020 / 2022` real-parameter single-objective suites (`unimodal`, `basic multimodal`, `hybrid`, `composition` functions; 10D, 30D, 50D, 100D), `BBOB / COCO` suite.
- **Representative baselines:** `JADE`, `SaDE`, `CoDE`, `SHADE`, `L-SHADE`, `LSHADE-cnEpSin`, `jSO`, `CLPSO`, `SL-PSO`, `CMA-ES`, `IPOP-CMA-ES`, `BIPOP-CMA-ES`.
- **Reporting metrics:** `function error` ($f(x) - f(x^*)$), `mean and standard deviation`, `median`, `expected running time (ERT)` / `ECDF` (in COCO), `Friedman average ranking`, `Wilcoxon rank-sum / signed-rank test`, `MaxFEs` (e.g., $10^4 \times D$).

## 4. Authentic Idioms and Collocations

- `generate a trial vector via DE/current-to-pbest/1 mutation and binomial crossover`
- `update the scale factor F and crossover rate Cr from a historical memory of successful values`
- `preserve rotation invariance by adapting the full covariance matrix of the sampling distribution`
- `reduce the population size linearly with the number of consumed function evaluations`
- `apply local search selectively to elite solutions while counting all local-search evaluations in MaxFEs`
- `evaluate accuracy on unimodal, multimodal, hybrid, and composition functions at 30D and 50D`

## 5. Subfield-Specific Pitfalls and Evidence Boundaries

- **Vague DE/PSO naming:** Never write "DE is used to evolve the population" without preserving the specified mutation strategy, crossover rule, and parameter adaptation mechanism.
- **Rotation and center bias:** Coordinate-wise operators (like standard binomial crossover in DE or independent-axis PSO updates) perform well on separable functions but degrade on rotated nonseparable landscapes; note rotation sensitivity where relevant.
- **Biological storytelling:** Describe PSO, ACO, or nature-inspired hybrids through their mathematical update equations and selection rules—never through animal-behavior metaphors.
- **Hidden local-search FEs:** In memetic algorithms, every objective evaluation performed inside local search must be counted within the shared `MaxFEs` budget.
