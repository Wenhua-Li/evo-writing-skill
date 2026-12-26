# Release Notes — v1.0.0

## Summary

EvoWrite v1.0.0 is a full ground-up upgrade grounded strictly in **1,517 pre-LLM IEEE TEVC papers (1997–2023)** (1,358 quality-controlled full texts, ~10.7M tokens). It introduces two-level subfield-first routing across 16 EC subfields plus a General EC fallback, replaces isolated word lists with semantic metaphor-family eradication, and ships a clean, zero-dependency English runtime Skill free of internal development traces.

## Two-level subfield-first routing

- Before rewriting, EvoWrite identifies the manuscript's exact EC subfield and loads only the matching 1–2 packs from `references/subfields/` (16 packs covering MMOP, CMOP, MaOP, MOP/EMO, SAEA, LSGO/LSMOP, DOP/DMOP, COP, MMO, EMTO/ETO, BOP/ROOT, Combinatorial/Scheduling/Routing, GP/GPHH, Evolutionary ML/NAS/FS/LCS/QD, Theory/Runtime Analysis, and Continuous DE/PSO/ES/EDA).
- For broad, early, or interdisciplinary EC papers that do not fit one narrow subfield, EvoWrite falls back cleanly to `references/core/general-ec.md`.

## Semantic metaphor-family eradication

- `references/core/plain-ec-prose.md` blocks five recurring AI figurative families—certificates/law/governance (`certificate`, `warrant`, `governance`, `protocol`, `admission`), rulers/gauges/optics (`ruler`, `yardstick`, `gauge`, `lens`), valves/plumbing/safety gear (`valve`, `throttle`, `lever`, `guardrail`, `seatbelt`), software/SaaS jargon (`engine`, `pipeline`, `orchestrate`, `menu`, `telemetry`), and architectural/promotional clichés—and forces full semantic rebuilding rather than surface synonym swaps.
- Includes an empirical pre-LLM EC verb bank, before/after rebuilds, narrow technical exceptions (e.g., DE `trial vector`, physical robot `trajectory`), and a 3-question test to catch unlisted metaphors.

## Clean, zero-dependency runtime & productized repository

- `SKILL.md` and `references/` are written in concise English directly aligned with target paper prose, with no external Python script dependencies and no internal version-history or exploration traces.
- `install-manifest.txt`, `install.sh`, and `install.ps1` default to `v1.0.0` and install the 26-file runtime Skill cleanly.

## Evidence and safety boundary

- Source TEVC papers are never included.
- 2024+ papers and early-access manuscripts remain excluded to avoid post-2023 LLM stylistic contamination.
- EvoWrite is independent of IEEE and TEVC editorial policy and never invents citations, baselines, experiments, or numerical results.

---

# Release Notes — v0.6.0

## Summary

EvoWrite v0.6.0 changes no rules. This release rewrites the project's own user-facing prose — the skill description, both READMEs, and the documentation site — using the same gate the skill applies to papers. The public text no longer reads like the AI marketing copy the skill exists to remove.

## What changed

- `SKILL.md` description, `README.md`, `README.zh-CN.md`, `docs/quickstart.md`, `docs/comparison.md`, and the `docs` site pages rewritten in plain language; facts, numbers, commands, and quoted rule lists are unchanged.
- The rewritten English passes `tools/scripts/check_prose.py`; the intentionally bad Before examples stay, because demonstrating them is the point of the product.
- Skill behavior, gate rules, references, examples, and data are identical to v0.5.0.

## Compatibility

- Skill name remains `evo-write`.
- No behavior change: upgrading updates documentation and installer defaults only.
- Installers default to `v0.6.0`.
- The checker still uses only the Python standard library.

---

# Release Notes — v0.5.0

## Summary

EvoWrite v0.5.0 replaces advisory humanizing rules with a mandatory rewrite and output-gate system. It targets incomplete polishing, engineering-flavored vocabulary, administrative metaphors, repeated stock contrasts, and persistent LLM phrasing while preserving research meaning and standard EC terminology.

## Full paragraph rebuilding

AI-heavy text is now rebuilt from a silent record of the research meaning. The Skill no longer accepts isolated synonym replacement as a sufficient rewrite. Clean technical prose is left alone when further editing would add no value.

## Hard language gate

- New `plain-ec-english.md` defines plain, concrete EC academic English.
- New `revision-gate.md` defines delivery-blocking vocabulary, phrase, repetition, and structure failures.
- New `skill/data/prose-gate.json` is the single source of machine-checkable rules and narrow technical exceptions.
- New `tools/scripts/check_prose.py` checks exact candidate text and returns a nonzero status on any unapproved hit.
- `rather than`, stock `not X but Y`, repeated transitions, repeated sentence openings, and repeated non-technical n-grams are covered.

The gate applies to drafting, rewriting, and voice matching. Original wording does not receive an exemption. Standard technical usage such as DE `trial vector` and actual physical trajectories is protected by narrow exceptions.

Paired fresh-agent evaluation also exposed and fixed subtler bypasses: `instead of` cannot replace `rather than` as a stock contrast, robustness and scalability claims cannot survive through paraphrase, method names cannot be expanded into invented implementation steps, and Audit revisions cannot assert experiments or comparisons that were never supplied.

Release archives are now built strictly from `install-manifest.txt`, so unrelated development assets are not packaged into the Skill.

## References and examples

Overlapping style documents have been consolidated. Method and experiment guides no longer encourage one fixed paragraph shape or mandatory RQ lists. Every recommended After example is checked by the release build.

## Evaluation

- Added 12 realistic language-rewrite cases to the existing evidence and terminology cases.
- Added deterministic clean/blocked fixtures and unit tests for inflections, case, exceptions, repeated patterns, and command-line exit status.
- Release validation checks the lexicon, fixtures, and all recommended After examples.

## Compatibility

- Skill name remains `evo-write`.
- Normal rewriting still returns English paper text only.
- Audit reports remain available only when requested.
- Installers default to `v0.5.0`.
- The checker uses only the Python standard library; no new package dependency is introduced.

## Evidence and safety boundary

- Source TEVC papers are not included.
- 2024+ and unassigned early-access material remain excluded.
- Public data are aggregate statistics and original guidance, not reconstructable raw corpus text.
- EvoWrite is independent of IEEE and TEVC editorial policy.
- It does not guarantee publication or AI-detector outcomes.

---

# Release Notes — v0.4.0

## Summary

`EvoWrite` v0.4.0 is the product-structure and presentation release. It simplifies the GitHub repository landing view, upgrades the brand artwork, and turns the GitHub Pages site into a full product landing page.

## Repository structure

The root directory now focuses on the files visitors need first:

- `README.md` / `README.zh-CN.md`
- `SKILL.md`
- `LICENSE` / `LICENSE-CC-BY-4.0`
- `CITATION.cff`
- `install.sh` / `install.ps1` / `install-manifest.txt`
- `docs/`, `skill/`, `tools/`, `.github/`

Skill runtime material now lives in `skill/`. Documentation, cases, release notes, and public artwork live in `docs/`. Corpus analysis and behavior evaluation tools live in `tools/`.

## Visual upgrade

- New banner, logo, and social preview artwork.
- Dark academic visual system with Pareto-front and evolutionary motifs.
- GitHub Pages now includes a hero, verification statistics, interactive before/after cases, use cases, EC domain tags, install cards, evidence boundary, comparison, and FAQ.
- Added `docs/cases.html` and `docs/install.html`.

## Compatibility

- Skill name remains `evo-write`.
- Release ZIP still installs with `evo-write/SKILL.md` at the top level.
- Runtime references are now under `evo-write/skill/`.
- `install.sh` and `install.ps1` default to `v0.4.0`.

## Evidence and safety boundary

- Source TEVC papers are not included.
- 2024+ and unassigned early-access material remain excluded.
- Public data are aggregate statistics and original guidance, not reconstructable raw corpus text.
- EvoWrite is independent of IEEE and TEVC editorial policy.
- It does not guarantee publication or AI-detector outcomes.
