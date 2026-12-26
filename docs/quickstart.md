# Quick start

## 1. Install

Recommended:

```bash
npx skills add Wenhua-Li/evo-writing-skill
```

Bash installer:

```bash
curl -fsSL https://raw.githubusercontent.com/Wenhua-Li/evo-writing-skill/main/install.sh | bash
```

Windows PowerShell:

```powershell
iwr https://raw.githubusercontent.com/Wenhua-Li/evo-writing-skill/main/install.ps1 | iex
```

Manual install:

```bash
git clone https://github.com/Wenhua-Li/evo-writing-skill.git
```

Copy `SKILL.md` and `references/` into your agent's skills directory as `evo-write/`.

## 2. First rewrite

```text
Use evo-write. Rewrite this abstract to remove AI phrasing, metaphors, and engineering jargon.
Return only the revised English.
```

What you get back:

- revised English paper text with no unrequested diagnostic commentary;
- exact subfield terminology matched to your manuscript's EC area (or clean General EC fallback);
- full paragraph rebuilding whenever surface polishing would leave AI syntax intact;
- zero engineering jargon, figurative metaphors (certificates, rulers, valves, pipelines, engines), or stock contrasts (`rather than`, `not X but Y`);
- every supported number, citation, formula, and necessary scope statement preserved.

## 3. Subfield-first routing

For every task, EvoWrite loads `references/core/plain-ec-prose.md` and `references/core/claim-and-evidence.md`, then matches your text to 1–2 of the 16 subfield packs under `references/subfields/` (such as `multimodal-multiobjective.md`, `constrained-multiobjective.md`, `expensive-surrogate.md`, or `large-scale-sparse.md`). If the text spans general or interdisciplinary EC, it falls back to `references/core/general-ec.md`.

## 4. Draft from notes

```text
Use evo-write. Draft an introduction from these notes:
- Problem: expensive multiobjective optimization
- Method: Gaussian-process-assisted differential evolution
- Goal: reduce exact function evaluations
Do not invent baselines or numerical results.
```

When notes are sparse (problem, method name, and goal only), EvoWrite writes at most 80 words of safe prose and lists at most three missing details afterward, prioritizing mechanism details.

## 5. Voice matching

```text
Use evo-write. Match the rhythm and directness of this author sample:
[paste 2–3 paragraphs]

Now rewrite this passage in the same voice:
[paste target text]
```

Voice matching adapts sentence cadence and person without copying banned metaphors or importing facts from the sample.

## 6. Audit mode

```text
Use evo-write in Audit mode. Review this section for unsupported significance, robustness, scalability, efficiency, and optimality claims.
```

Audit returns a four-part diagnostic report only when requested. The `Revised text` inside an Audit report obeys the same language gate and evidence boundaries.
