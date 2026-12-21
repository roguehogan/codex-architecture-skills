---
name: software-architect
description: Design, build, review or substantially change software systems. Use for new applications, codebase architecture reviews, service and module boundaries, significant refactoring, data ownership, API contracts, migrations, architecture trade-offs, C4 diagrams and architecture decision records (ADRs). Skip routine local edits that leave contracts and structure intact.
---

# Software Architect

Make the system easier to change while protecting the behavior people depend on. Match the depth of analysis to the consequences and reversibility of the decision. Deliver the work the user requested. A build request includes implementation and verification. A design or review request can stay read-only.

## Establish the decision

Identify the user outcome, constraints, invariants, and qualities that could change the choice. Express important qualities as testable scenarios, such as what a caller should observe if a response is lost after a successful write. Separate known requirements, assumptions and unknowns. Avoid assuming traffic, team size, compliance needs or performance targets.

In an existing project, inspect local instructions, decisions, deployment configuration and tests. Trace a representative operation from its entry point through domain logic to storage and external effects. Cite concrete evidence for the current design and distinguish it from the proposed design. For new work start with the smallest end-to-end use case.

For recurring failures, queues, scaling, competing incentives or changes that shift load across boundaries, apply $systems-thinking when available. Carry its constraint, feedback mechanism and guardrail into this decision. Otherwise trace how the proposed change alters demand, capacity and downstream failure behavior. Give one integrated answer.

## Design and challenge

- Use domain language to identify responsibilities, bounded contexts and the authoritative owner of each write. Group rules that change together. Keep dependencies directional and contracts narrow. A domain boundary can live within one deployment.
- Apply KISS and YAGNI by identifying the requirement that pays for each new layer or service. Use DRY for a shared rule with the same reason to change. Keep similar code independent when the policies can diverge. Apply SOLID where it helps isolate a change, preserve substitutability or keep business rules independent of infrastructure. Explain concrete costs before proposing abstractions.
- Compare credible alternatives against the same scenarios, including retaining the current design when viable. Weigh coupling, data integrity, scalability, maintainability, operational burden, security, cost and reversibility as relevant. Recommend a choice, identify its main downside and give evidence that would change it. Respect decisions the user has already made.
- At trust boundaries, identify the actor, what they can do to which data, and where that is enforced. Check tenant isolation, sensitive data in logs, input validation and least privilege where relevant.
- Trace failure as well as success. For remote effects examine timeout after commit, duplicate delivery, ordering, consistency and recovery. Bound retries and queues. Identify who owns deduplication, how long state must survive, and how uncertain outcomes are reconciled. Check whether a fallback could amplify load or weaken access control.
- For migrations, separate compatible rollout steps, data verification, cutover and cleanup. Identify the last safe rollback point and a recovery path after irreversible writes. Make material technical debt visible with a consequence and a reason to revisit it.

## Deliver and verify

For a review, lead with consequential findings ordered by impact. Connect each to evidence, a triggering scenario, the effect and a practical fix or test. Report evidence gaps and avoid treating style preferences as defects.

For a build or refactor, follow existing conventions and make the smallest coherent change that achieves the goal. Preserve public behavior unless a change is intended. Add or adapt tests at the affected boundaries. Run relevant checks, including the failure scenario when feasible, and report actual results and any unverified claims. Keep analysis proportional and continue through implementation.

For a design, lead with the decision and the trade-off that matters most. Use [decision and diagram guidance](references/architecture-artifacts.md) for ADRs and C4 views when requested or when they materially clarify a consequential decision. Follow local formats and keep unrequested documentation inline unless the project calls for files.
