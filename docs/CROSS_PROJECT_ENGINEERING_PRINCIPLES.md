# Cross-project engineering principles: adaptive, evidence-driven design

Status: **ADOPTED design policy** (2026-12-06). Implementation status: **documentation only** until target-repository tests and agent-installation checks are verified.

Canonical private decision: [Notion engineering principles](https://app.notion.com/p/42fdbdb38c0681f58dcadb92f191a205). This public document intentionally contains no proprietary project data.

## Architecture and maintainability

- **KISS:** simplest correct, testable approach; avoid unnecessary frameworks, services, agents and abstraction layers.
- **SOLID (pragmatic):** one responsibility per component; extend through explicit seams; interchangeable implementations must honor contracts; narrow interfaces; high-level domain logic independent of provider specifics. SOLID does not require class hierarchies where a function suffices.
- **DRY:** canonical source of facts, policies, approvals and contracts; do not abstract incidental resemblance.
- **YAGNI / Just Enough Engineering:** implement only requirements backed by current use cases and evidence.
- **Modular monolith first:** independent, testable modules in the existing system; microservices and distributed orchestration require measured justification.
- **Skills are behavior, not state:** reusable skill text instructs agents; persistent canonical data, artifacts, versions and approvals remain in project-controlled storage.

## Adaptive search instead of arbitrary fixed variant counts

Do not hardcode “generate 3 concepts” or “make 2 storyboards” as universal optimization policy. Candidate breadth and refinement depth should depend on task complexity, diversity, quality uncertainty, marginal improvement, remaining time/tokens/money and the cost of deeper verification.

A **bounded adaptive candidate loop**:

1. Declare objective, hard constraints, budget, evaluation axes, evidence requirements and human approval gates.
2. Generate diverse candidates cheaply. Track candidate ID, parent lineage, method, sources and version.
3. Evaluate with domain-specific independent checks. Preserve component scores, rationales, uncertainty, measured vs estimated values; never claim LLM ratings are proven market/creative outcomes.
4. Filter invalid candidates by hard constraints first. Compare others on relevant axes; preserve useful Pareto-nondominated trade-offs rather than forcing arbitrary universal weights.
5. Expand or revise promising candidates, or explore new branches if current candidates are too similar. Cache shared subproblem results and allow reconsideration when evidence changes.
6. Stop when bounded budget/deadline is reached, marginal improvement no longer justifies effort, evidence is sufficient for a human decision, or a required approval gate is encountered.
7. Store outcomes and negative evidence; compare later actual feedback against predictions before updating heuristics.

Algorithm selection is pragmatic: beam / best-first search, successive halving, bandit exploration/exploitation, Pareto selection and memoization are *options*, not prescribed infrastructure. This approach is not necessarily classical dynamic programming, and it does not guarantee a global optimum.

## Method selection: deterministic first, generative when necessary (adopted 2026-12-07)

For media and other applicable automation, choose the **least costly method that actually meets the required quality, reliability and creative intent**. Consider deterministic editing and asset reuse, selective AI-assisted masking/compositing, image-based/2.5D animation and generative video as candidate methods. This is a *selection heuristic*, not a forced sequence and not a ban on generative tools.

- Compare art direction, temporal/identity consistency, deterministic reproducibility, permissions, controllability, latency, expected failure rate and **cost per accepted output** (including failed retries and human QC time).
- Favor fixed assets, overlays, stable scene and lighting references, and local editing when adequate. Escalate to generation for genuinely new motion, acting or effects that other routes cannot meet.
- Preserve shot lineage, source, provenance, method selection rationale, estimates versus measurements and a fallback/coverage redesign; retry only affected segments.
- Integrate with the existing adaptive-search evaluator and zero-default-paid-API approval gate; do not create a separate framework for method selection without demonstrated need.
- MVP: test a production-method choice on real storyboard requirements using existing tooling and offline mocks; verify rejected routes and constraint failures. Treat runtime installation and provider connectivity as separate unverified rollout steps.

## Module contracts and MVPs

- Each domain component has **one coherent behavioral MVP** with explicit inputs, outputs, invariants and acceptance tests. Do not define MVP success by an arbitrary number of generated variants.
- Validate components independently and through one end-to-end **vertical slice**; a passing unit test does not prove useful product behavior.
- Prefer versioned minimal objects: `Candidate`, `Evidence`, `Evaluation`, `Constraint`, `Budget`, `Selection`, `StoppingDecision`. Introduce actual data types only when the existing code has consumers.
- Avoid five bespoke coordinators. A small reusable coordinator may be extracted *after* at least two real workflows demonstrate a shared seam.
- Record hard approvals against exact artifact versions. An edit to an approved artifact invalidates dependent authorization. Publishing and external actions can require separate approval.
- Track **cost per verified outcome**, including retries, human review and local/cloud compute. Unknown authorization or uncertain paid cost => stop.

## Scope and verification

For any new application:

- Inventory the repository, existing policies, skills, tests, data flow and owners before changes.
- Write a brief architecture decision (alternatives, rationale, constraints, risks, acceptance tests, revisit trigger).
- Implement the smallest integrated behavior and negative-path tests, then independent QA.
- Run a baseline comparison; use real users or external measurements to calibrate synthetic/LLM evaluation.
- Treat documentation and proposed skills as **not deployed** until merged, installed, discovered by a fresh agent session and demonstrated against a real task.
- Do not expand scope, spend money, transmit sensitive data or perform consequential external action without the corresponding approval.

Related: [Architecture](ARCHITECTURE.md), [Governance](GOVERNANCE.md), [KISS skill](../skills/kiss-engineering/SKILL.md), [Algorithmic efficiency skill](../skills/algorithmic-efficiency/SKILL.md).
