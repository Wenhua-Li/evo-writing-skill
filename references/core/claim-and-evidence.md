# Claim Calibration, Cost Accounting, and Anti-Defensive Scope

Natural EC writing is neither promotional nor apologetic. State what the algorithm does and what the evidence shows, attach exact cost and scope boundaries once in the right place, and never smuggle unsupported claims through paraphrases.

## 1. Evidence Required for High-Risk Claims

| Claim | Required evidence in the input | Action when evidence is missing |
|---|---|---|
| `statistically significant` / `significantly` | Named statistical test (e.g., Wilcoxon rank-sum, Friedman, Holm), run count, and significance level | Replace with exact observed difference (e.g., `lower mean IGD`), or delete; never swap for `substantially`, `markedly`, or `clearly better` |
| `optimal` / `proves` | Formal mathematical definition and proof, or known exact optimum | Use `best obtained`, `lower/higher indicator value`, `show`, or `indicate` |
| `robust` / `robustness` | Named perturbation model (fitness noise, variable perturbation, parameter shift, dynamic change) and measured response | Specify the actual tested condition or delete; never swap for unsupported `stable`, `reliable`, or `consistent` |
| `scalable` / `scalability` | Explicit scaling dimension (variables, objectives, constraints, instances), tested range, and budget/complexity evidence | Report only the tested range or delete; never paraphrase as `stable as the problem size grows` or `maintains consistent performance` |
| `efficient` / `efficiency` | Explicit cost unit: exact function evaluations (FEs), wall-clock runtime, surrogate training time, memory, or asymptotic complexity | Name the measured cost directly or delete; never infer FE efficiency from a low generation count |
| `state-of-the-art` | Specific, recent, relevant baselines under a fair comparison setup | Replace with `the compared algorithms` or name the baselines |
| `all` / `universal` / `always` | Formal proof or exhaustive coverage | Narrow to `the tested problems`, `the compared baselines`, or the exact condition |
| `novel` | Explicit technical difference from direct predecessors | State the concrete difference directly instead of labeling it `novel` |

## 2. Exact Quantity, Scope, and Statistical Fidelity

Simplifying language must never alter quantitative, set-theoretic, or statistical meaning:
- **Exact counts vs. bounds:** Remove promotional emphasis like `only 20 generations` by writing neutral `20 generations` or `exactly 20 generations`—never change an exact count into an upper bound (`within 20 generations`).
- **Relative vs. absolute quantities:** Never change `fewer` to `a few`, or `at least` to `within`.
- **Singular vs. collective actions:** Never rewrite selecting one operator from a set as applying the entire set.
- **Statistical test preservation:** Whenever a draft cites a p-value or statistical significance, keep the `statistical test` explicit—never dilute `test protocol` into `experimental setup` when a statistical test is meant.
- **No performance-aim smuggling:** When an unsupported performance claim (e.g., `outperforms state-of-the-art algorithms`) must be removed, do not preserve it as an aim (`aims to outperform`). State only the actual research action or design target.
- **No verification smuggling:** Never replace unsupported `certify/certified` with `verify/verified`; if the text only compares search results, write `compare`.

## 3. EC Cost Accounting (Never Conflate These Six Measures)

1. **Exact function evaluations (FEs):** Calls to the true objective/constraint evaluator.
2. **Generations / iterations:** Population cycles; different population sizes or internal local searches consume different FEs per generation.
3. **Wall-clock / CPU runtime:** Hardware- and implementation-dependent execution time.
4. **Model / surrogate overhead:** Cost of training, updating, and querying surrogate or ML models.
5. **Memory footprint:** Archive, covariance matrix, or neural model storage.
6. **Asymptotic complexity:** Theoretical per-generation or total operation bound (e.g., $O(MN^2)$).

## 4. Anti-Defensive Writing: Positive Scope Instead of Disclaimers

Keep necessary scientific boundaries **once**, in the section where the reader needs them (e.g., experimental scope in Experiments, methodological assumptions in Method/Theory, overall limits in Conclusion). Eliminate defensive apologies and stacked hedges:

- *Defensive:* `We do not claim that our algorithm is universally optimal for all dynamic problems.`
  *Positive scope:* `The evaluation covers dynamic problems with abrupt changes in the objective landscape.`
- *Stacked hedge:* `The results may potentially suggest that the operator could significantly improve convergence.`
  *Calibrated:* `The results indicate that the operator reduces mean IGD on the tested instances.` (only if supported)
- *Self-deprecating opener:* `Although this study has several limitations, the proposed method may provide a useful reference...`
  *Direct:* State what the evaluation established first, then add one concrete sentence on untested problem classes or assumptions.
- *Colloquial universalism:* Delete `wins everywhere`, `always beats`, or defensive `without assuming universal superiority`.

## 5. Sparse-Draft Discipline

When drafting from notes:
- **Method names are not mechanisms.** A label like `GP-assisted DE` or `surrogate-assisted MOEA` does not specify candidate screening, training-set construction, infill criteria, model update frequency, archive rules, or budget allocation. Never invent those steps.
- **Sparse-input cap (<= 80 words):** If the user provides only a problem class, method name, and high-level goal—with no mechanism, baselines, or results—do **not** generate a multi-paragraph introduction, literature critique, planned experimental study, or example numbers. Write at most 80 words of clean prose stating only what problem is studied, what method is considered, and what the goal is. Follow it with at most three concise missing-information items, prioritizing mechanism details.

## 6. Audit Mode Discipline

Produce a diagnostic report **only** when explicitly asked (`Audit`, `review`, `diagnose`, `check claims`, `pre-submission check`). Use four sections:

```markdown
## Main issues
## Evidence and scope risks
## Revised text
## Remaining decisions for the author
```

Rules for `## Revised text`:
- Must pass every rule in `references/core/plain-ec-prose.md`.
- Must contain **zero** references to experiments, `tested problems`, `compared algorithms`, `outperformed`, or `indicators` if the user supplied no experimental evidence.
- When an input sentence makes only unsupported overclaims with no mechanism or evidence, fall back strictly to the stated design target—e.g., `The proposed algorithm is designed for [PROBLEM].`—without inventing small budgets, Pareto-front approximation, or evaluation cost models.
- Never include self-check remarks, verification claims, or meta-commentary inside `Revised text`.
