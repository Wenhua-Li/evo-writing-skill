# Subfield Pack: EC Theory, Runtime Analysis, Convergence, and Landscape Analysis

Use this reference for manuscripts establishing mathematical foundations of evolutionary computation: runtime (running time) analysis, convergence proofs, drift and Markov chain analysis, black-box complexity, No Free Lunch theorems, and fitness landscape analysis (FLA).

## 1. Core Problem Framing

Theoretical EC papers derive **provable bounds, convergence conditions, or complexity limits** for rigorously defined algorithms and problem classes. Precision of **assumptions, mathematical models, asymptotic notation, and scope of validity** is paramount. Numerical simulations illustrate or complement theorems—they never "prove" them.

## 2. Canonical Terminology

- **Runtime & complexity:** `runtime analysis` / `running time analysis`, `expected optimization time`, `expected first hitting time (FHT)`, `expected number of function evaluations`, `fixed-budget analysis`, `parameterized complexity`, `black-box complexity`, `upper bound`, `lower bound`, `tight bound`, `polynomial time`, `exponential time`, `superpolynomial`, `with high probability (w.h.p.)`, `with overwhelming probability`, `asymptotic notation` ($O(\cdot)$, $\Omega(\cdot)$, $\Theta(\cdot)$, $o(\cdot)$, $\omega(\cdot)$).
- **Analytical tools:** `drift analysis` (`additive drift theorem`, `multiplicative drift`, `variable drift`, `negative drift`), `Markov chain` (`absorbing Markov chain`, `transition matrix`, `ergodic`, `stationary distribution`), `fitness-level method` (`artificial fitness levels`), `potential function`, `coupling`, `tail bound` (`Chernoff bound`, `Hoeffding inequality`, `Markov inequality`), `mean-field analysis`, `stochastic process`, `schema theory`, `No Free Lunch (NFL) theorems`.
- **Convergence modes (always qualify explicitly):** `global convergence`, `local convergence rate`, `asymptotic convergence`, `convergence almost surely (a.s.)`, `convergence in probability`, `convergence in expectation`, `linear convergence rate`.
- **Canonical theory algorithms & functions:** `(1+1)-EA`, `(\mu+1)-EA`, `(\mu+\lambda)-EA`, `(\mu,\lambda)-EA`, `randomized local search (RLS)`, `steady-state GA`, `SEMO`, `GSEMO`, `NSGA-II` (runtime analysis), `OneMax`, `LeadingOnes`, `Jump_k`, `Trap`, `Royal Road`, `LOTZ`, `COCZ`, `OneJumpZeroJump`, `Cliff`.
- **Fitness landscape analysis (FLA):** `fitness landscape`, `static FLA` vs. `dynamic FLA`, `ruggedness`, `neutrality`, `deception`, `epistasis`, `modality`, `autocorrelation`, `fitness distance correlation (FDC)`, `local optima network (LON)`, `evolvability`, `exploratory landscape analysis (ELA)`.

## 3. Authentic Idioms and Collocations

- `derive an O(n log n) upper bound on the expected first hitting time of the (1+1)-EA`
- `establish global convergence almost surely under Assumption 1`
- `apply multiplicative drift analysis to the distance to the Pareto front`
- `model the population transition as a homogeneous absorbing Markov chain`
- `show that crossover reduces the expected runtime from exponential to polynomial on Jump_k`
- `verify that the empirical mean runtime follows the asymptotic scaling predicted by Theorem 2`

## 4. Subfield-Specific Pitfalls and Evidence Boundaries

- **Empirical "proofs":** Never write that experiments or simulations `prove` a theoretical result; use `illustrate`, `confirm empirically`, or `agree with the theoretical bound`.
- **Unqualified `convergence` or `runtime`:** Always distinguish formal convergence modes (`almost surely`, `in expectation`) from empirical objective decrease, and distinguish expected FEs (`runtime` in theory papers) from `wall-clock time`.
- **Model-to-practice overgeneralization:** Bounds proved for `(1+1)-EA`, `GSEMO`, or `OneMax`/`Jump` depend on the simplified model and assumptions; do not extrapolate them into universal claims about complex practical EAs.
- **Assumption visibility:** Never drop hypothesis conditions (e.g., mutation rate $p = 1/n$, finite search space, elitism, population size threshold $\mu \ge c \log n$) when restating a theorem in the abstract, introduction, or conclusion.
