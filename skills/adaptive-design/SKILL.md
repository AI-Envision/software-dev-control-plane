---
name: adaptive-design
description: Load when designing multiple candidate solutions, agent search/refinement loops, experiments, cross-project module boundaries, or MVP selection. Use budget-bounded adaptive search and pragmatic SOLID/KISS/DRY/YAGNI rather than arbitrary fixed variant counts.
---

# Adaptive Design and Engineering

Source: [cross-project principles](../../docs/CROSS_PROJECT_ENGINEERING_PRINCIPLES.md).

## Mandatory design questions

1. What is the smallest **behavioral** result and what evidence would validate it?
2. Which existing modules, skills, tools, interfaces and source-of-truth records already solve part of the problem?
3. Can this remain a modular-monolith addition rather than another service, framework or agent?
4. What are the hard constraints (rights, privacy, money, scope, permissions, exact-version approvals)?
5. Which independent evaluation dimensions matter? Which measurements are only estimates or synthetic judgments?
6. Is search breadth/iteration count justified by diversity, uncertainty, expected value and budget rather than a magic constant?
7. When does search stop, and what would justify resuming?
8. What unit, contract, negative-path and vertical-slice tests establish the claim?

## Adaptive candidate protocol

- Define `candidate / parent / version / evidence / evaluations / cost / constraints` with the simplest existing representation.
- Generate inexpensive diverse alternatives; evaluate before expensive construction.
- Filter hard-invalid solutions; keep meaningful quality/cost/risk trade-offs.
- Branch, prune, reconsider and memoize as warranted. Bound token/time/spend and retries.
- Compare estimated marginal gain against real cost; do not promise an optimum.
- Require human decisions at configured approval gates; never infer consent from a successful simulation.
- Save outcomes with measured-versus-inferred labels to inform future evaluations.

## Deterministic first when selecting production methods

For media-related tasks, compare *existing footage edit/asset reuse*, *selective AI-assisted compositing/masking*, *image-based animation*, and *full generative video*. Choose the lowest-risk, lowest **expected cost per accepted output** approach that preserves the desired artistic/functional quality. Do not regenerate unchanged material simply because a generator is available. Account for repeatability, visual/character continuity, rights, retries, and human review.

Do not enforce a blind deterministic-first sequence: if new motion, acting or complex effects require generative video, choose it and record why. No new paid calls without explicit authorization. Keep method selection integrated with the domain's existing planner and router.

## Guardrails

- KISS, pragmatic SOLID, DRY, YAGNI; avoid premature abstractions and excessive agents.
- A single coordinator is optional; extract shared machinery only after repeated real use.
- Skills instruct behavior; code and tests live in Git; persistent business state lives in its authorized data store.
- Human review, security, privacy and zero-default paid API policy override search scores.
- Do not claim this skill has been installed in target projects until a fresh-session discovery test confirms it.
