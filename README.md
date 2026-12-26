<div align="center">

<img src="docs/assets/banner.svg" alt="EvoWrite banner" width="100%">

# EvoWrite

**Subfield-aware, plain, evidence-faithful academic writing for Evolutionary Computation papers.**

Grounded in **1,517 pre-LLM IEEE TEVC papers (1997–2023)** (1,358 quality-controlled full texts, 10.7M tokens). EvoWrite matches your manuscript to its exact EC subfield first, removes engineering jargon, AI metaphors, promotional wording, and defensive disclaimers through full semantic rebuilding, and preserves every fact, number, citation, and evidence boundary.

[简体中文](README.zh-CN.md) · [Quick start](docs/quickstart.md) · [Cases](docs/cases.html) · [Prompts](docs/prompts.md) · [Comparison](docs/comparison.md)

[![Release](https://img.shields.io/badge/release-v1.0.0-38bdf8)](https://github.com/Wenhua-Li/evo-writing-skill/releases)
[![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-14b8a6)](https://agentskills.io)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20CC--BY--4.0-blue)](LICENSE)
[![Corpus](https://img.shields.io/badge/TEVC%20corpus-1997--2023-94a3b8)](#evidence-base)

</div>

---

## See the difference

<table>
<tr><th>Before — metaphors, engineering jargon, and overclaiming</th><th>After — subfield-grounded plain EC prose</th></tr>
<tr><td>

> In the realm of multimodal multiobjective optimization, our optimization engine acts as a valve that throttles mutation pressure, using an archive certificate as a yardstick to govern admission along the search trajectory rather than relying on a declared protocol. It is worth noting that the method achieves robust and scalable performance.

</td><td>

> In multimodal multiobjective optimization, the proposed algorithm adjusts the mutation rate during the search and uses an archive acceptance criterion to decide which candidate solutions enter the archive. *(Unsupported robustness and scalability claims removed; decision-space and objective-space terms kept exact.)*

</td></tr>
</table>

**No invented results. No metaphors or software jargon. Exact subfield terminology.**

## What is new in v1.0.0

- **Two-level subfield-first routing:** EvoWrite identifies the manuscript's subfield before rewriting and loads only the matching pack(s) from **16 fine-grained TEVC subfield references**—or falls back to the **General EC** reference when a paper spans broad or interdisciplinary EC.
- **Semantic metaphor-family eradication:** Blocks entire figurative families (certificates/law/governance, rulers/gauges/optics, valves/plumbing/safety gear, software/SaaS jargon, architectural/travel clichés) and forces syntactic rebuilding instead of surface synonym swaps.
- **Pure intrinsic workflow in English:** Compact English instructions (`SKILL.md` + `references/`) align directly with publication-ready English prose, with zero external script dependencies and zero internal development artifacts.
- **Clean pre-LLM evidence base:** All terminology, idioms, and metaphor base-rate checks are grounded strictly in 1997–2023 IEEE TEVC papers to avoid post-2023 LLM stylistic contamination.

## Quick start

```bash
npx skills add Wenhua-Li/evo-writing-skill
```

Or install directly:

```bash
curl -fsSL https://raw.githubusercontent.com/Wenhua-Li/evo-writing-skill/main/install.sh | bash
```

Windows PowerShell:

```powershell
iwr https://raw.githubusercontent.com/Wenhua-Li/evo-writing-skill/main/install.ps1 | iex
```

Then ask:

```text
Use evo-write. Rewrite this section to remove AI phrasing, metaphors, and engineering jargon.
Return only the revised English.
```

More options: [`docs/install.html`](docs/install.html) and [`docs/quickstart.md`](docs/quickstart.md).

## Subfield coverage (16 packs + General EC fallback)

| Subfield | Core terminology & checks |
|---|---|
| **Multimodal Multiobjective (MMOP)** | Equivalent PSs, decision-space vs. objective-space diversity, `IGDX`, `PSP`, `MMF`/`IDMP` |
| **Constrained Multiobjective (CMOP)** | `CPF`/`UPF`, `CDP`, infeasible barriers, feasible rate, `MW`/`LIR-CMOP`/`DAS-CMOP` |
| **Many-Objective (MaOP)** | Loss of selection pressure, dominance resistance, reference vectors, `SDE`, `DTLZ`/`WFG`/`MaF` |
| **Multiobjective Core (MOP/EMO)** | Pareto dominance, `PS`/`PF`, `NSGA-II`/`MOEA/D`, `HV`/`IGD+`, normalization & reference points |
| **Expensive / Surrogate-Assisted (SAEA)** | Exact FEs vs. surrogate training cost, Kriging/RBF, `EI`/`LCB`, online vs. offline leakage |
| **Large-Scale & Sparse (LSGO/LSMOP)** | Variable grouping (`DG`/`DVA`), cooperative coevolution, grouping FEs, binary-real sparse encoding |
| **Dynamic Optimization (DOP/DMOP)** | Change detection, severity/frequency ($n_t, \tau_t$), tracking, `MIGD`/`MHV`, `MPB`/`DF` |
| **Constrained Single-Objective (COP)** | Equality tolerance $\delta$, feasibility rules, stochastic ranking, feasible rate, `CEC` suites |
| **Single-Objective Multimodal (MMO)** | Niching, speciation, fitness sharing, accuracy level $\varepsilon$, `PR`/`SR` |
| **Multitasking & Transfer (EMTO/ETO)** | Unified space, skill factor, `rmp`, negative transfer, per-task FE fairness |
| **Bilevel, Noisy & Robust (BOP/ROOT)** | `UL-FEs` vs. `LL-FEs`, lower-level optimality, explicit perturbation/noise models |
| **Combinatorial, Scheduling & Routing** | Permutation legality, `2-opt`/critical-path local search, `BKS` gap, wall-clock fairness |
| **Genetic Programming & Hyper-Heuristics** | Function/terminal sets, code bloat, held-out generalization, `GPHH` dispatching rules |
| **Evolutionary ML, FS, NAS, LCS & QD** | Train/val/test isolation, `GPU days`, `Params`/`FLOPs`, `k`-fold CV, `QD-score` |
| **EC Theory & Runtime Analysis** | Expected first hitting time, drift/Markov chain, convergence modes, assumption visibility |
| **Continuous Black-Box (DE/PSO/ES/EDA)** | DE `trial vector`, `SHADE`/`L-SHADE`, `CMA-ES` invariance, local-search FE accounting |
| **General EC (Fallback)** | Core EC vocabulary, notation consistency, statistical reporting, robotics/hardware applications |

## How it works

```mermaid
flowchart LR
    A[Input draft or notes] --> B[Extract semantic inventory]
    B --> C[Match 1-2 subfield packs or General EC]
    C --> D[Rebuild prose from meaning]
    D --> E[Apply metaphor-family and structure gate]
    E --> F[Verify facts, numbers, and claim scope]
    F --> G[Publication-ready English]
    E -- violation found --> D
```

1. **Rewrite / Humanize (default):** Returns only the revised English paper text.
2. **Draft from Notes:** Writes strictly what the notes support. Sparse inputs (problem + method name + goal only) automatically use sparse-draft mode (<= 80 words plus at most three missing-information questions).
3. **Voice Match:** Adapts sentence rhythm and directness from your sample without reintroducing banned metaphors or copying facts.
4. **Audit (on request only):** Produces a four-part diagnostic report (`Main issues`, `Evidence and scope risks`, `Revised text`, `Remaining decisions for the author`).

## Evidence base

The public repository contains original guidance derived from aggregate corpus analysis—never copyrighted source papers:

- **Corpus:** 1,517 IEEE TEVC papers from 1997–2023 (strictly pre-LLM cutoff)
- **Quality-controlled prose set:** 1,358 papers (~10.7 million tokens) used for subfield terminology mining, section verb statistics, and metaphor base-rate auditing
- **Excluded:** 2024+ papers and early-access manuscripts

## Repository layout

```text
├── SKILL.md               # Entry point, routing table, and rewriting pipeline
├── references/
│   ├── core/              # Plain-EC gate, claim calibration, sections/genres, General EC fallback
│   └── subfields/         # 16 fine-grained EC subfield terminology and pitfall packs
├── docs/                  # Quick start, prompt recipes, comparison, showcase pages
├── install.sh / install.ps1
└── install-manifest.txt
```

## Limits

- EvoWrite improves technical clarity, terminology precision, and claim calibration; it does not guarantee publication.
- Its target is human EC reviewers, not AI-detector evasion.
- It is independent of IEEE and TEVC editorial policy.
- It never invents missing baselines, citations, experimental setups, or numerical results.

## Citation

```bibtex
@software{li_evowrite_2026,
  author  = {Li, Wenhua},
  title   = {EvoWrite: Subfield-Aware Academic Writing for Evolutionary Computation},
  year    = {2026},
  version = {1.0.0},
  url     = {https://github.com/Wenhua-Li/evo-writing-skill},
  license = {MIT and CC-BY-4.0}
}
```

## Acknowledgements

EvoWrite's structural treatment of AI tells was inspired by [blader/humanizer](https://github.com/blader/humanizer), and its positive-scope treatment of defensive writing was inspired by [Kiterlin/anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing). All rules, subfield packs, and examples are written specifically for Evolutionary Computation.

## License

- Install scripts: [MIT License](LICENSE)
- Skill instructions, subfield references, and documentation: [CC BY 4.0](LICENSE-CC-BY-4.0)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Wenhua-Li/evo-writing-skill&type=Date)](https://star-history.com/#Wenhua-Li/evo-writing-skill&Date)
