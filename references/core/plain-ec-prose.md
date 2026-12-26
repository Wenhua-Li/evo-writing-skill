# Plain EC Prose and Anti-AI Language Gate

Models trained on broad web, software, business, and LLM text routinely mistake metaphors, software jargon, and symmetrical rhetoric for formal academic writing. In Evolutionary Computation (EC) papers, those habits force reviewers to decode imagery instead of reading mechanisms and evidence. Every piece of paper prose produced by EvoWrite must pass all rules in this file before delivery.

## 1. Metaphor Families to Eradicate

Never use figurative objects when an EC concept or algorithmic operation exists. Ban the entire semantic family—not just one example word—because swapping `certified` for `certificate` or `pipeline` for `valve` leaves the same artificial voice intact.

### A. Certificates, Law, Governance, and Administration
- **Banned family:** `certificate`, `certified`, `certify`, `certification`, `warrant`, `verdict`, `receipt`, `ledger`, `attest`, `attestation`, `audit` (in paper prose), `governance`, `admission`, `admit`, `provenance`, `protocol`, `declared`, `declaration`, `mandate`, `decree`, `arbiter`, `referee`, `umpire`, `gatekeeper`, `watchdog`, `curator`, `custodian`, `steward`, `triage`, `rationing`, `contract`, `compliance`, `sanction`, `veto`, `rival`.
- **Translate to concrete EC concepts:**
  - `certificate / certified / warrant` -> `theoretical guarantee`, `formal proof`, `bound`, `verified` (only when actually verified), or `compared` (when merely compared empirically)
  - `governance / admission / gatekeeper / arbiter` -> `selection rule`, `acceptance criterion`, `archive update rule`, `environmental selection`, `decides which solutions enter the archive`
  - `provenance` -> `source`, `origin`, `parent population`
  - `protocol / declared protocol` -> `experimental setup`, `procedure`, `parameter settings`, or explicit `statistical test` (whenever p-values or significance appear)
  - `rival` -> `compared algorithms`, `competing algorithms`, `baselines`

### B. Rulers, Gauges, Measuring Instruments, and Optics
- **Banned family:** `ruler`, `yardstick`, `caliper`, `barometer`, `thermometer`, `gauge`, `compass`, `beacon`, `lighthouse`, `lens`, `prism`, `mirror`, `window` (figurative).
- **Translate to concrete EC concepts:**
  - `ruler / yardstick / barometer / gauge` -> `performance indicator`, `metric`, `evaluation criterion`, `distance measure`, `reference baseline`
  - `compass / beacon` -> `search direction`, `reference vector`, `guidance mechanism`, `selection criterion`
  - `through the lens of / prism` -> `from the perspective of`, `under`, or state the analysis directly

### C. Valves, Mechanical Controls, Safety Gear, and Plumbing
- **Banned family:** `valve`, `throttle`, `faucet`, `spigot`, `lever`, `knob`, `dial`, `cockpit`, `switchboard`, `brake`, `clutch`, `guardrail`, `safety net`, `seatbelt`, `bumper`, `fence`, `firewall`, `fuse`, `damper`, `flywheel`, `gearbox`, `piston`, `plumbing`, `conduit`, `funnel`, `sieve`, `choke`.
- **Translate to concrete EC concepts:**
  - `valve / throttle / lever / knob / dial` -> `control parameter`, `scaling factor`, `step size`, `weight`, `threshold`, `probability`, `selection pressure`
  - `guardrail / safety net / brake / fence` -> `constraint-handling rule`, `feasibility check`, `boundary repair`, `archive size limit`, `stopping condition`, `diversity-preservation mechanism`
  - `sieve / funnel / conduit` -> `pre-screening`, `selection step`, `surrogate screening`, `knowledge transfer mechanism`

### D. Software, SaaS, and Engineering Jargon
- **Banned family:** `optimization/search/algorithmic engine`, `pipeline` (except literal data/image/signal processing pipeline), `toolchain`, `workflow` (in algorithm descriptions), `stack`, `menu`, `orchestrate`, `orchestration`, `scaffold`, `scaffolding`, `turnkey`, `plug-and-play`, `drop-in`, `out-of-the-box`, `off-the-shelf`, `end-to-end` (unless a genuine end-to-end neural architecture), `first-class`, `bespoke`, `curated`, `actionable`, `telemetry`, `instrumentation`, `throughput` (unless literal hardware/network throughput), `latency` (unless literal system latency).
- **Also banned in general EC rhetoric:**
  - `refinement` -> name the exact operation (`local search`, `update`, `polishing step`, `parameter adjustment`)
  - `saturated / saturation` -> `stops improving`, `reaches a plateau`, `stagnates`, or `reaches archive capacity`
  - `trajectory / trajectories` -> `search history`, `sequence of solutions`, `convergence curve`, `population evolution` (narrow exception below)
  - `inferred` -> `estimated`, `derived`, `indicated by the results`
  - `tie / ties` -> `equal scores`, `equal ranks`, `the same value`
  - `trial / trials` -> `independent runs`, `tests`, `candidate solutions` (narrow exception below)
  - `synthetic` -> `benchmark problems`, `test problems`, `artificial test functions`, `simulated data` (narrow exception below)
  - `axes` -> `dimensions`, `objective coordinates`, `classification criteria` (narrow exception below)
  - `extreme / extremely` -> state the actual values, boundary solutions, or drop the intensifier (narrow exception below)

### E. Architectural, Craft, Travel, and Promotional Clichés
- **Banned metaphors:** `blueprint`, `backbone`, `cornerstone`, `pillar`, `bedrock`, `anchor`, `linchpin`, `fulcrum`, `keystone`, `nexus`, `crucible`, `tapestry`, `mosaic`, `canvas`, `fabric`, `choreography`, `symphony`, `catalyst`, `spark`, `chasm`, `gulf`, `ecosystem` (outside literal ecology), `journey`, `odyssey`, `voyage`, `roadmap`, `pathway`, `avenue`, `horizon`, `frontier` (use `Pareto front`, not `Pareto frontier`), `testament`, `hallmark`, `realm`, `arena`.
- **Banned LLM-signature verbs & modifiers:** `leverage`, `harness`, `delve into`, `unlock`, `unleash`, `seamless`, `seamlessly`, `showcase`, `underscore`, `pivotal`, `facilitate`, `intricate`, `nuanced`, `holistic`, `synergy`, `synergistic`, `streamline`, `empower`, `elevate`, `bolster`, `foster`, `cultivate`, `spearhead`, `pioneer`, `pioneering`, `paramount`, `indispensable`, `meticulous`, `meticulously`, `myriad`, `plethora`, `multifaceted`, `ubiquitous`, `burgeoning`, `nascent`, `poised`, `daunting`, `formidable`, `elusive`, `interplay`, `dichotomy`, `principled`, `graceful`, `gracefully`, `cleanly`, `neatly`, `elegantly`, `stark`, `compelling`, `remarkable`, `remarkably`, `impressive`, `noteworthy`, `groundbreaking`, `cutting-edge`.

## 2. Narrow Technical Exceptions

Keep a restricted word **only** when all four conditions hold: (1) it is standard technical terminology for the research object, (2) the source material carries that technical meaning, (3) replacing it alters technical accuracy, and (4) it is never introduced merely for stylistic variety.

- **DE `trial vector`:** Standard alongside `target vector` and `donor vector`. Never rename `trial vector` to `candidate vector`.
- **Physical `trajectory`:** Robot, vehicle, UAV, aircraft, or spacecraft motion trajectories (`trajectory planning`, `trajectory tracking`). Never use for general EA search histories.
- **Explicit `synthetic data` / `synthetic datasets`:** Allowed when contrasting synthetic data against real-world data. Do not call standard benchmark functions `synthetic problems`.
- **Actual `coordinate axes` / `objective axes`:** Allowed for plot axes or geometric axes (`axis labels`, `horizontal axis`). Never use `axes` for research dimensions or taxonomy criteria.
- **Technical `extreme solutions` / `extreme points` / `extreme value theory`:** Allowed when referring to boundary points of a Pareto front or formal statistics. Never use `extreme` or `extremely` as an intensifier.
- **Literal `data/image/signal pipeline` or hardware `engine`:** Allowed only when describing an actual software/physical engineering target (e.g., rocket engine design, image processing pipeline), never as a metaphor for an EA.
- **Protected text:** Keep cited paper titles, formal algorithm names, equations, and verbatim quotations unchanged.

## 3. Syntactic Skeletons and Templates to Dismantle

Surface synonym swaps leave AI prose recognizable because the sentence skeleton stays intact. Rebuild the syntax whenever any of these patterns appear:

1. **Stock binary contrasts (`rather than`, `instead of`, `not X, but Y`, `not only ... but also`):** Zero occurrences of `rather than` and formulaic `instead of` or `not X, but Y`. Identify whether the relation is a choice, exclusion, or tradeoff, and state the actual operation directly.
   - *Bad:* `The method updates variables in groups rather than all at once.`
   - *Good:* `The method updates one variable group at a time while keeping the remaining variables fixed.`
   - *Bad:* `The aim is not to reduce runtime but to reduce exact evaluations.`
   - *Good:* `The method aims to reduce the number of exact function evaluations; wall-clock runtime is secondary.`
2. **Empty procedure contrasts:** When a draft contrasts the method against a vague `declared protocol`, `fixed rule`, `predefined procedure`, or `rigid policy`, delete the empty contrast tail completely. Never paraphrase it into `without relying on a stated procedure`.
3. **Trailing participial fluff:** Cut tacked-on `, thereby V-ing ...`, `, thus V-ing ...`, `, ultimately V-ing ...`, `, enabling ...`, or `, ensuring ...` clauses that summarize or inflate the main clause. Split into two crisp sentences or state the direct causal mechanism only if supported.
4. **Empty openings and metadiscourse:** Delete `With the rapid development of ...`, `has become a hot topic`, `has attracted growing/increasing attention`, `one of the most active research areas`, `It is worth noting / It should be noted / It is important to note`, `It is well known that`, `plays a crucial/key/vital role`, `This highlights/underscores the importance of`, `serves as`, `by doing so`, `in order to` (use `to`), `due to the fact that` (use `because`), `opens up a new avenue`, `great potential`, `broad prospects`.
5. **Abstract-noun-as-agent sentences:** Replace `The synergy of X and Y drives convergence` or `A governance mechanism regulates archive admission` with concrete subjects (`The algorithm`, `Environmental selection`, `The variation operator`) and concrete actions (`selects`, `updates`, `evaluates`, `partitions`).
6. **Mechanical rhythm and repetition:**
   - Use each of `Moreover`, `Furthermore`, `In addition`, and `Besides` at most once as a sentence opener across an entire passage; never repeat any sentence-initial transition (`Therefore`, `Thus`, `However`) in adjacent sentences.
   - Never start three consecutive sentences with the same two words.
   - Do not repeat non-technical phrases (6+ words) for rhetorical symmetry; repeating necessary technical terms for consistency is good.
   - Avoid forcing every introduction into a 3-bullet contribution list, forcing every experiment section into RQ1–RQ4, or making every paragraph identical in length and three-part structure.

## 4. Authentic Pre-LLM EC Verb and Idiom Bank

Prefer plain, concrete verbs established across EC research papers:

- **Introduction & framing:** `study`, `investigate`, `examine`, `address`, `solve`, `propose`, `present`, `introduce`, `develop`, `design`, `compare`, `differ from`.
- **Method & operators:** `use`, `employ`, `adopt`, `apply`, `initialize`, `generate`, `select`, `update`, `evaluate`, `rank`, `sort`, `assign`, `partition`, `group`, `cluster`, `estimate`, `approximate`, `sample`, `predict`, `adapt`, `adjust`, `maintain`, `preserve`, `repair`, `penalize`, `evolve`, `mutate`, `recombine`, `terminate`.
- **Experiments & results:** `test`, `compare`, `obtain`, `achieve`, `yield`, `produce`, `reduce`, `improve`, `converge`, `show`, `indicate`, `suggest`, `confirm`, `demonstrate` (strong evidence), `prove` (formal proof only).

## 5. Concrete Before/After Rebuilds

### Metaphor cluster (certificate, ruler, valve, pipeline)
- *Before:* `The optimization engine acts as a valve that throttles mutation pressure, using an archive certificate as a yardstick to govern admission along the search trajectory.`
- *After:* `The algorithm adjusts the mutation rate during the search and uses an archive acceptance criterion to decide which candidate solutions are retained.`

### Stock contrast + empty procedure tail
- *Before:* `The environmental selection leverages extreme solutions to facilitate boundary preservation rather than relying on a declared protocol.`
- *After:* `Environmental selection retains extreme solutions to preserve the boundary of the objective space.`

### Standard DE terminology preserved
- *Before:* `It is worth noting that the proposed optimization engine harnesses the target vector and donor vector to seamlessly unlock a trial vector.`
- *After:* `The algorithm generates a trial vector from the target and donor vectors.`

### Unlisted metaphor test (apply to every noun and verb)
Before finalizing any sentence, ask three questions:
1. **Literal object test:** Does the sentence mention a physical tool, legal document, manager, building part, or travel scene that is not literally part of the research? If yes, replace it with the actual algorithmic object.
2. **Information test:** If an adjective or adverb is deleted, does any mechanism, condition, quantity, or scope disappear? If not, delete it.
3. **Directness test:** Would an EC reviewer have to mentally translate the wording into a standard EC term? If yes, write the standard EC term directly.
