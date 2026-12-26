# General Evolutionary Computation Reference (Fallback Pack)

Use this reference when a manuscript does not fall into a single narrow subfield, spans multiple EC paradigms, or addresses general evolutionary algorithms, operators, representations, or real-world engineering/robotics applications.

## 1. Core EC Vocabulary and Precision Rules

Keep standard EC nouns consistent throughout a manuscript rather than rotating synonyms for stylistic variety:

| Term | Precise EC usage | Common confusion to avoid |
|---|---|---|
| `solution` / `candidate solution` | Point in the decision/search space | Confusing with `algorithm` or `model` |
| `individual` / `chromosome` / `particle` | Population member specific to a paradigm (GA/EA, GA/GP, PSO) | Mixing `particle` and `chromosome` in one non-hybrid algorithm |
| `decision space` / `search space` | Space of decision variables $x$ | Confusing with `objective space` |
| `objective function` | Problem-defined function $f(x)$ to minimize or maximize | Conflating with algorithm-internal `fitness` |
| `fitness` / `fitness function` | Selection score derived from objectives, constraints, or rank | Calling raw multiobjective vectors "fitness" without defining conversion |
| `population` / `population size` | Working multiset of individuals ($N$ or $\mu$) | Reusing $N$ for sample size or dimension in the same paper |
| `offspring` | Newly generated candidate solutions before selection | Calling unvalidated offspring "elite solutions" |
| `variation operators` | Recombination/crossover and mutation operators | Describing operators with software metaphors (`refinement menu`) |
| `selection` | `mating selection` (choosing parents) vs. `environmental selection` / `survivor selection` (retaining next generation) | Omitting which selection stage is modified |
| `archive` / `external archive` | Secondary set storing elite, nondominated, or historical solutions | Using `archive admission` or `archive governance` |
| `convergence` | Approach toward optimal or Pareto-optimal regions | Conflating with `diversity` or `feasibility` |
| `diversity` | Spread or distribution of solutions—must specify decision vs. objective space | Claiming "diversity" without stating space and metric |
| `premature convergence` / `stagnation` | Loss of diversity at suboptimal regions / no fitness improvement over generations | Replacing with `saturation` |
| `function evaluations (FEs)` | Exact calls to the objective/constraint evaluator | Equating FEs with `generations` or `wall-clock time` |
| `independent runs` | Repeated stochastic executions with different random seeds | Calling runs `trials` |
| `baseline` / `compared algorithms` | Reference methods included in the empirical comparison | Calling them `rivals` |

## 2. Standard Abbreviations and Spelling

- Define abbreviations at first mention in the abstract and again at first mention in the main text: `evolutionary computation (EC)`, `evolutionary algorithm (EA)`, `genetic algorithm (GA)`, `differential evolution (DE)`, `particle swarm optimization (PSO)`, `evolution strategy (ES)`, `genetic programming (GP)`, `ant colony optimization (ACO)`, `estimation of distribution algorithm (EDA)`, `memetic algorithm (MA)`, `function evaluations (FEs)`.
- Pick one spelling convention per manuscript and hold it consistently: `multiobjective` or `multi-objective`; `nondominated` or `non-dominated`; `coevolution` or `co-evolution`. Keep the hyphen in `many-objective`, `real-world` (attributive), `black-box` (attributive), and `surrogate-assisted`.
- Pluralize abbreviations without apostrophes: `EAs`, `GAs`, `MOEAs`, `FEs` (never `EA's`).

## 3. Core Operators, Frameworks, and Statistical Language

- **Standard operators:** `tournament selection`, `roulette-wheel selection`, `simulated binary crossover (SBX)`, `polynomial mutation`, `uniform crossover`, `bit-flip mutation`, `Gaussian mutation`, `elitism`, `local search`, `restart strategy`, `island model`, `multipopulation`, `cooperative coevolution`.
- **Experimental reporting:** `benchmark suite`, `test functions`, `independent runs`, `mean and standard deviation`, `median and interquartile range (IQR)`, `stopping criterion`, `maximum number of function evaluations (MaxFEs)`, `parameter sensitivity`, `ablation study`, `computational complexity`, `wall-clock time`.
- **Statistical comparison:** `Wilcoxon rank-sum test`, `Wilcoxon signed-rank test`, `Friedman test`, `Kruskal-Wallis test`, `Holm` / `Bonferroni-Dunn` / `Nemenyi post-hoc test`, `significance level` ($\alpha = 0.05$), win/tie/loss table markers (`+`/`=`/`-` defined explicitly in table notes—in prose write `statistically better`, `no statistically significant difference`, or `equal rank` rather than `tie`).

## 4. Real-World Engineering, Robotics, and Hardware Applications

When a general EC paper targets physical engineering, robotics, control, or evolvable hardware (e.g., mobile robots, swarm robotics, UAV path planning, FPGA/VHDL/SPICE circuit synthesis, power systems, biomedical design):
- Distinguish **simulation** from **physical deployment** (reality gap, sensor noise, actuation limits, hardware resource constraints).
- Keep literal physical terms intact where accurate (`robot trajectory planning`, `collision avoidance`, `controller synthesis`, `hardware implementation`, `power loss`, `feasibility constraints`).
- Pair EC optimization metrics with concrete domain performance criteria and domain baselines (classical controllers, engineering heuristics, mathematical programming when tractable).

## 5. General EC Pitfalls to Fix During Rewriting

- **Notation collisions:** Ensure every symbol denotes one object (e.g., do not use $D$ for both decision dimension and dataset size, or $N$ for both population size and run count).
- **Unspecified minimization/maximization:** State optimization direction clearly and keep indicator directions (`higher is better` vs. `lower is better`) consistent across text and tables.
- **Bio-metaphor overreach:** Replace biological storytelling (`predator-prey hunting`, `survival of the fittest`, `intelligent foraging`) in method descriptions with the actual mathematical update equations and selection rules.
- **Unfair stopping criteria:** Never compare algorithms under fixed generations if they perform different numbers of function evaluations per generation.
