# Decision records and C4 views

## Architecture decision record

Use the repository's numbering and status conventions. Record one consequential choice per ADR. Treat a proposal as proposed until there is evidence of acceptance. Preserve history by linking to superseded records.

- **Title and status** Name the decision with a verb. Include the date, status and related decisions when known.
- **Context** State the problem, constraints and the concrete scenario that distinguishes viable options. Separate current observations from assumptions.
- **Decision** State the choice, its scope, the owner of each important invariant and what remains unchanged.
- **Alternatives** Compare the strongest alternative and the baseline against the same criteria. Explain when the alternative would win.
- **Consequences** Include the benefit, operational cost, new failure mode and any debt incurred.
- **Verification and review** Specify a check, a recovery or migration path if relevant, and observable conditions for revisiting the decision.

## C4 diagrams

Choose the view that answers the question. Keep current and proposed states clearly labelled and use stable names across views.

- A **system context** view shows the software system as a whole, people and external systems. Label relationships with their purpose.
- A **container** view expands that system into applications, processes and data stores. Label each with its responsibility and known technology. A C4 container need not be a Docker container.
- A **component** view expands one container into its major internal responsibilities and interfaces. Use a **code** view only if that level of detail answers the question.

Use the project's diagram notation when available. Otherwise a labelled Mermaid flowchart with a system boundary and a short legend works for a C4-style view. Make relationships directional, name the action, and include protocol or delivery semantics where known. Mark trust or ownership boundaries when they affect the decision. Use separate sequence diagrams for ordering and separate causal diagrams for feedback.

Check the rendered view when tooling permits. Trace one real scenario across the diagram, reconcile the arrows with the contracts, and flag inferred connections. Keep technical choices consistent with the ADR and distinguish unknowns from deployed facts.
