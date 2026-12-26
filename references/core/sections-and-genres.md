# Section Tasks and Paper Genre Voices

Load this guide when drafting full sections, restructuring manuscript flow, or matching the conventions of a specific EC paper genre.

## 1. Section-by-Section Writing Logic

### Title, Abstract, and Keywords
- **Title:** Name the problem, core mechanism, or analysis directly (`[METHOD] for [PROBLEM]`, `[PROBLEM] via [MECHANISM]`, `[PROBLEM]: [ANALYSIS]`). Avoid empty modifiers (`Novel`, `Efficient`, `Enhanced`, `Effective`) unless backed by a concrete mechanism.
- **Abstract:** Target ~150–230 words. Cover the specific difficulty, the proposed mechanism or analysis, the key difference from existing approaches, the evidence-bound result, and the evaluation scope—without grand openings, apologies, or bullet lists.
- **Keywords:** Pick 4–6 retrieval-oriented terms covering problem class, method family, core mechanism, and key task rather than repeating the title verbatim.

### Introduction
Move quickly to the concrete difficulty:
1. **Specific technical difficulty** (skip generic EC history and "rapid development" openings).
2. **Existing routes grouped by design principle**, stating what each route assumes and why that assumption breaks on the target problem.
3. **Research gap** that maps directly to the proposed mechanism ("performance is insufficient" is not a gap).
4. **Design idea and scope** in direct prose. Use a contribution list only when each contribution corresponds to a distinct mechanism, analysis, or validation artifact—never split one algorithm into "1) novel framework, 2) efficient operator, 3) extensive experiments."
5. **Paper roadmap** (`The remainder of this paper is organized as follows...`) is optional; keep it to one compact sentence in long articles and omit it in short manuscripts.

### Related Work, Background, and Preliminaries
Keep their roles distinct:
- **Related Work:** Group prior work by mechanism or design principle (e.g., dominance vs. decomposition vs. indicator; penalty vs. feasibility rules; variable grouping vs. problem transformation), not author-by-author chronological summaries. Conclude by stating how the proposed design differs.
- **Background:** Include only concepts required to read the rest of the paper; cite standard textbooks/surveys instead of re-deriving basic GA/DE/PSO mechanics.
- **Preliminaries:** Define decision/objective spaces, constraints, dominance, notation, and baseline framework formally. Explain every symbol immediately after its equation and keep notation consistent across the entire manuscript.

### Method
Write as a reproducible technical specification, not a sales pitch:
- Give an overview of the main loop and inputs/outputs before detailing individual components.
- Present components in logical execution order. For each component, state what difficulty it handles, its inputs/outputs, its exact update rule, how it differs from direct predecessors, and its parameters/cost—without repeating an identical paragraph template (`To address... Given... This design differs...`) for every module.
- Pseudocode must show inputs, outputs, initialization, stopping criterion, and per-generation updates; prose should explain non-obvious choices rather than translating pseudocode line by line.
- Report complexity with explicit units (per-generation time complexity, FE budget, model training cost, memory). Explain what each parameter controls, where defaults come from, and whether tuning was performed.

### Experiments, Results, and Discussion
Organize around clear empirical questions (via subsection headings or explicit RQs only when complexity genuinely requires them—never force RQ1–RQ4):
- **Setup:** State benchmarks/instances and selection rationale, compared baselines (including direct predecessors), parameter sources, population size, stopping criterion and budget (fair FEs or domain cost, not raw generations), number of independent runs, indicator definitions/directions/reference points/normalization, statistical tests and significance threshold, and hardware/implementation details when runtime is compared.
- **Results:** Report directly observable numbers and figure/table patterns first, then offer evidence-backed explanations, then note exceptions or failure cases where relevant (do not force every paragraph to end with `However`). Distinguish mean improvement from statistical significance, and never extrapolate a single-run plot into a general claim.
- **Ablation and sensitivity:** Match ablated components to claimed mechanisms; for parameter sensitivity, state where performance degrades rather than merely calling the parameter "insensitive."
- **Discussion:** Explain why gains appear on certain problem classes, when they disappear, alternative explanations, and whether extra computational or implementation cost is justified.

### Conclusion and Captions
- **Conclusion:** Summarize what was studied, what the evidence established under what conditions, key assumptions or limits (stated once, positively), and specific future directions tied directly to observed gaps (never generic `apply to more complex real-world problems` or `broad prospects`).
- **Captions:** Make figure and table captions self-contained (algorithms, problem/setting, metric, run count, statistical markers). Every figure and table must be referenced and interpreted in the main text.

## 2. Paper Genre Voices

### Empirical Algorithm Paper
- Direct problem-to-mechanism transition; mechanism explanation receives more space than motivation.
- Observations precede interpretation; exceptions and overhead are reported candidly.
- Typical idioms: `The proposed algorithm ...`, `Unlike [baseline], ...`, `On the tested instances, ...`, `The gains concentrate on ...`.

### Theory, Benchmark, and Indicator Paper
- **Theory:** State the simplified algorithm/model, formal assumptions, theorem/bound type (exact, asymptotic, upper/lower bound), proof sketch or tool (drift, Markov chain), numerical illustration (never presented as proof), and boundary conditions (`Under Assumption 1, ...`, `The expected first hitting time is bounded by ...`).
- **Benchmark:** Specify missing controllable problem properties in existing suites, construction principles, controllable difficulty parameters, verification of constructed properties, and reporting guidelines. Never call artificial test functions "realistic" without domain evidence.
- **Indicator:** Define the measured property (convergence, spread, uniformity, feasibility), sensitivity to reference points/normalization, theoretical properties (e.g., Pareto compliance), failure geometries, and computation cost.

### Survey and Taxonomy Paper
- Open with the review boundary (scope, inclusion criteria, time span) and organizing classification criteria—not generic history.
- Synthesize literature across orthogonal dimensions (assumptions, mechanisms, costs, evidence types) rather than listing `Author A proposed X. Author B proposed Y.`.
- Derive open problems directly from concrete evidence gaps in the taxonomy.

### Real-World Application Paper
- Open with the real task, operational constraints, and why exact or classical domain heuristics fall short.
- Clearly map domain quantities to decision variables, objectives (with units), hard/soft constraints, data representativeness, and simulator fidelity.
- Compare against current domain practice or strong domain heuristics—not only generic EAs. Report domain-interpretable metrics (cost, makespan, error, feasibility rate, deployability) alongside optimization indicators, and distinguish case-study demonstration from full deployment.
