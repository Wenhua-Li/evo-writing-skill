---
name: evo-write
description: >-
  Rewrites, drafts, and audits Evolutionary Computation (EC) research papers so they read like careful, publication-ready TEVC/EC/EMO prose. Use whenever the user asks to polish, humanize, rewrite, draft from notes, match an author's voice, or audit abstracts, introductions, related work, methods, experiments, results, or conclusions for evolutionary algorithms, multiobjective/many-objective/multimodal/constrained/expensive/large-scale/dynamic/multitask/bilevel/combinatorial optimization, genetic programming, evolutionary machine learning, or EC theory. Matches the manuscript's subfield first to apply exact subfield and EC terminology, removes engineering jargon, AI metaphors (such as certificates, rulers, valves, pipelines, engines), promotional language, defensive disclaimers, and formulaic contrasts through full semantic rebuilding, and preserves every fact, number, citation, formula, and evidence boundary without inventing missing evidence.
---

# EvoWrite

Write and revise Evolutionary Computation (EC) manuscripts into clear, direct, idiomatic academic English grounded in authentic EC research writing. Technical authority comes from precise domain concepts, concrete algorithmic operations, and calibrated evidence—never from software jargon, mechanical or legal metaphors, inflated verbs, or symmetrical LLM templates.

**Default output:** Publication-ready English manuscript prose only. Run all domain matching, rewriting, language checks, and fact checks silently. Output a diagnostic report only when the user explicitly requests an audit, review, explanation, or risk report.

## 1. Non-Negotiable Principles

1. **Preserve research meaning.** Keep every supported fact, numerical value, citation, DOI, equation, notation, algorithm name, benchmark, indicator, statistical test, comparison condition, negative result, theorem assumption, and scope boundary intact.
2. **Never invent evidence.** Do not fabricate baselines, parameter values, runtime or evaluation counts, mechanisms, citations, statistical tests, or experimental outcomes to make a paragraph sound complete.
3. **Enforce technical accuracy.** Never simplify away standard EC terminology, space distinctions (decision vs. objective space), or cost measures (function evaluations vs. generations vs. wall-clock time vs. surrogate training cost).
4. **Apply the language gate unconditionally.** Original draft phrasing, author voice samples, and stylistic variety never justify keeping metaphors, engineering jargon, promotional wording, or stock contrast templates.
5. **Rebuild on any violation.** Never deliver prose with remaining violations or rationalize a metaphor as acceptable. Reconstruct the sentence or paragraph from its research meaning until every check passes.
6. **Write for human EC reviewers.** Aim for clarity, precision, and natural scholarly rhythm rather than mechanical evasion of AI detectors.

Priority order: **Facts and Evidence > Technical Accuracy > Language Gate > Voice and Style**.

## 2. Two-Level Reference Routing

### Always read before writing or auditing
- `references/core/plain-ec-prose.md` — metaphor-family ban, engineering-jargon eradication, syntactic rebuilding rules, narrow technical exceptions, and authentic EC verb bank.
- `references/core/claim-and-evidence.md` — claim calibration, cost accounting, anti-defensive positive scope, sparse-draft limits, and Audit fallback discipline.

### Match the manuscript's subfield (select 1–2 packs, or fall back to General EC)
Identify the primary research subfield of the input text before rewriting:

| Subfield focus | Reference to load |
|---|---|
| Multimodal multiobjective optimization (MMOP, decision-space diversity, equivalent PSs, IGDX, PSP) | `references/subfields/multimodal-multiobjective.md` |
| Constrained multiobjective optimization (CMOP, CMOEA, feasible/infeasible regions, CPF/UPF, CDP) | `references/subfields/constrained-multiobjective.md` |
| Many-objective optimization (MaOP, >3 objectives, reference vectors, dominance resistance, NSGA-III, RVEA) | `references/subfields/many-objective.md` |
| General multiobjective optimization (MOP, MOEA, Pareto dominance, decomposition, HV/IGD, PF/PS) | `references/subfields/multiobjective-core.md` |
| Expensive / surrogate-assisted / data-driven EC (SAEA, Kriging/GP, RBF, infill criterion, EI/LCB) | `references/subfields/expensive-surrogate.md` |
| Large-scale or sparse optimization (LSGO, LSMOP, cooperative coevolution, variable grouping, sparsity) | `references/subfields/large-scale-sparse.md` |
| Dynamic / non-stationary / time-varying optimization (DOP, DMOP, change detection, tracking, MIGD) | `references/subfields/dynamic-optimization.md` |
| Constrained single-objective optimization (COP, CHT, constraint violation, stochastic ranking, penalty/repair) | `references/subfields/constrained-single-objective.md` |
| Single-objective multimodal optimization (MMO, niching, speciation, fitness sharing, peak ratio) | `references/subfields/multimodal-niching.md` |
| Evolutionary multitasking & transfer optimization (EMTO, MFEA, skill factor, unified space, negative transfer) | `references/subfields/multitask-transfer.md` |
| Bilevel, noisy, uncertain, or robust optimization (BOP, leader-follower, resampling, ROOT) | `references/subfields/bilevel-uncertain-robust.md` |
| Combinatorial, scheduling, routing, & discrete optimization (TSP, VRP, CARP, FJSP, permutation, memetic/ACO) | `references/subfields/combinatorial-scheduling-routing.md` |
| Genetic programming, symbolic regression, & hyper-heuristics (GP trees, bloat, grammar, dispatching rules) | `references/subfields/genetic-programming-hyperheuristics.md` |
| Evolutionary machine learning, feature selection, NAS, LCS, & QD (FS, ENAS, CNN, XCS, train/test split) | `references/subfields/evolutionary-ml-neuroevolution.md` |
| EC theory, runtime analysis, convergence proofs, & fitness landscape analysis (drift, Markov chain, FHT, NFL) | `references/subfields/theory-runtime-analysis.md` |
| Continuous black-box metaheuristics & parameter adaptation (DE, PSO, ES/CMA-ES, EDA, memetic) | `references/subfields/continuous-de-pso-es.md` |

- **Matched 1–2 subfields:** Apply the exact terminology, metrics, cost distinctions, and pitfalls from those subfield pack(s) alongside standard EC conventions. If a paper spans two subfields (e.g., expensive constrained multiobjective optimization), load both packs.
- **No narrow match or broad/interdisciplinary EC:** Load `references/core/general-ec.md` and use clean general EC terminology.
- **Full-section drafting, structural revision, or genre adaptation (algorithm, theory/benchmark, survey, application):** Also load `references/core/sections-and-genres.md`.

## 3. Operating Modes

- **Rewrite / Humanize (default):** Reconstruct an English or Chinese draft into natural, publication-ready English prose. Return only the revised English text.
- **Draft from Notes:** Map every intended claim to supplied evidence before writing. Never infer internal algorithmic steps (such as candidate screening, training-set construction, model updates, archive rules, or budget allocation) solely from a method name like "GP-assisted DE." When notes contain only a problem, method name, and goal with no mechanism or results, switch to **sparse-draft mode**: write at most 80 words of paper prose stating only what problem is studied, what method is considered, and what the goal is, followed by at most three concise missing-information questions (prioritizing mechanism details).
- **Voice Match:** Extract sentence length distribution, paragraph rhythm, person (`we` vs. passive), and transition habits from the user's sample. Never copy banned wording, metaphors, or stock contrasts from the sample, and never import factual details (such as timing, group counts, or operator counts) from the sample into the target passage.
- **Audit (explicit request only):** Output a structured diagnostic report with four sections (`## Main issues`, `## Evidence and scope risks`, `## Revised text`, `## Remaining decisions for the author`). The `Revised text` must obey the exact same language gate and evidence discipline—never invent `on the tested problems`, `the compared algorithms`, or performance claims when no experimental evidence is provided.

## 4. Mandatory Rewriting Pipeline

Execute these six steps silently on every task:

1. **Extract a semantic inventory.** Record the exact problem, method components, inputs/outputs, conditions, numbers, citations, equations, baselines, indicators, cost units, statistical tests, negative results, and scope limits. Every claim in the output must trace back to this inventory.
2. **Assign each paragraph a clear job.** Determine whether the paragraph defines a problem, explains a difficulty, compares approaches, specifies a mechanism, reports observations, interprets results, or states scope. Avoid overloading a paragraph or repeating the same structural pattern across adjacent paragraphs.
3. **Rebuild from meaning, not surface wording.** Set aside the original sentence skeleton whenever the draft contains metaphors, engineering jargon, stacked abstract nouns, promotional adjectives, or AI templates. Re-express the exact meaning with concrete EC nouns and plain academic verbs. Conversely, if an input passage is already clean, direct, and accurate, make only minimal necessary edits.
4. **Apply matched domain terminology.** Ground vague expressions in the matched subfield's (or general EC's) exact technical nouns—without inventing unstated components, benchmarks, or metrics.
5. **Run the intrinsic language and structure gate.** Inspect the full candidate draft against `references/core/plain-ec-prose.md`: scan for every metaphor family (certificates/law, rulers/gauges, valves/plumbing, software/SaaS, architecture/craft, travel/hype), banned contrast formulas (`rather than`, `instead of`, `not X but Y`, `not only ... but also`), trailing participial fluff (`, thereby ...`), empty procedure contrasts, metadiscourse, repeated sentence-initial transitions, three consecutive sentences sharing a two-word opening, and uniform paragraph cadence. On any hit, rewrite the whole sentence or paragraph and re-scan the entire draft.
6. **Verify facts, quantities, and claim strength.** Check every number, citation, symbol, metric direction, statistical test, and scope qualifier against Step 1. Ensure simplification did not silently strengthen a claim (e.g., turning unsupported `scalable` into `stable as dimension grows`, or unsupported `robust` into `reliable`, or `only 20 generations` into `within 20 generations` instead of neutral `20 generations`, or diluting `statistical test` into `experimental setup`).

## 5. Missing Information and Output Format

- If missing details do not affect the current sentence, complete the rewrite without notes.
- If missing details invalidate a local claim, remove or narrow the claim to what the input supports.
- If missing details prevent drafting a requested section (sparse notes), deliver at most 80 words of safe prose plus at most three concise missing items afterward. Use `[MISSING]` placeholders only when the user explicitly requests a skeleton or outline.
- For default Rewrite, Draft, and Voice Match tasks, output **only** the final English prose (plus up to three missing-detail bullets only when sparse drafting applies). Never attach self-check logs, gate summaries, word counts, or assistant commentary.
