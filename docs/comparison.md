# Why not just use a generic humanizer?

Generic humanizers smooth surface phrasing, yet EC manuscripts require subfield-level technical precision, strict cost accounting, and complete removal of engineering and administrative metaphors.

## The short answer

Use a generic humanizer when the only problem is stiff general prose.

Use EvoWrite when the manuscript must also respect Evolutionary Computation terminology, subfield conventions, cost measures, and evidence boundaries.

## What generic humanizers miss in EC papers

### 1. Subfield terminology and spatial boundaries

A generic editor rarely catches `Pareto front diversity in the decision space`, confuses `MMO` (`Peak Ratio`) with `MMOP` (`IGDX`/`PSP`), or blurs `CPF` and `UPF` in constrained multiobjective optimization. EvoWrite matches the manuscript to 16 TEVC subfield packs before rewriting—and falls back to General EC when a paper is broad or interdisciplinary.

### 2. Figurative metaphors and software jargon

Generic rewriters frequently replace one AI cliché with another—swapping `certified` for `certificate`, `pipeline` for `valve`, or `metric` for `yardstick`. EvoWrite bans entire figurative families (certificates/law, rulers/gauges, valves/plumbing, SaaS jargon, travel/craft clichés) and maps them back to concrete EC nouns and verbs.

### 3. Six distinct cost measures

A generic editor may keep `The algorithm is highly efficient because it converges in only 20 generations.` EvoWrite separates exact function evaluations (`FEs`), generations, wall-clock runtime, surrogate/model overhead, memory footprint, and asymptotic complexity.

### 4. Claim-evidence alignment

EvoWrite checks whether `statistically significant` has a named test, `optimal` has a guarantee, `robust` has a perturbation model, `scalable` has a tested dimension/budget range, and `efficient` has an explicit cost unit—and blocks paraphrases that smuggle unsupported claims back in.

### 5. Positive scope over defensive disclaimers

EvoWrite replaces repeated apologies (`We do not claim universal superiority...`) with one direct statement of experimental or theoretical scope in the section where reviewers expect it.

## Compared with general references

- **[blader/humanizer](https://github.com/blader/humanizer):** Strong general-purpose taxonomy of AI-sounding prose. EvoWrite specializes the idea for EC with 16 TEVC subfield packs, metaphor-family eradication, and EC evidence checks.
- **[Kiterlin/anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing):** Strong framework for separating necessary scope from defensive hedging. EvoWrite applies that discipline to EC indicators, budgets, constraints, noise models, and theorems.

## When not to use EvoWrite

- You want automated literature retrieval or citation generation.
- You want LaTeX or Word typesetting automation.
- You want a tool to fabricate missing baselines, mechanisms, or experimental numbers.
