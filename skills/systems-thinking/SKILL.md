---
name: systems-thinking
description: Explain recurring problems and evaluate interventions in complex systems. Use for systems thinking, causal loops, stock and flow models, bottlenecks, unintended consequences, or strategy and design decisions where feedback, incentives, or delayed effects matter. Works across software, teams and operations. Skip isolated fixes with a clear local cause.
---

# Systems Thinking

Start with the outcome someone wants to change. Use as much of this method as needed to make a better decision. Keep the requested deliverable central.

## Explain the pattern

- Describe the behavior over time, who experiences it, the time horizon and what counts as improvement for the whole system. Separate observed evidence from reported experience and hypotheses. Identify whose costs could fall outside the chosen boundary.
- Compare an event with the pattern it may belong to. Look for rules, incentives, shared resources or assumptions that could repeatedly produce that pattern. Check what changed before the pattern appeared. State a plausible rival explanation and the observation that would distinguish it when causality is uncertain.
- For an accumulation, identify the stock, inflows, outflows and units. Over a period, ending stock equals starting stock plus total arrivals minus total departures, including losses or rework where applicable. Keep unique items separate from repeated attempts. Label estimated inputs and check that the units agree.
- For a constraint, trace work end to end. Compare effective capacity with demand, queue age and throughput. Check blocked and starved stages before concluding that the busiest resource limits output. Ask where the constraint would move if relieved.
- Trace a proposed cause back to itself before calling it a feedback loop. Mark a link + when increasing the cause tends to increase the effect, and - when it tends to decrease it, other things held fixed. An even number of negative links reinforces change, an odd number balances it. Mark delays and uncertain links. Do not force an open chain into a loop.

## Choose an intervention

Compare the current trajectory with a feasible change. Consider information delays, decision rules, incentives and system goals as well as capacity. Look for a local gain that could increase total work or shift risk to another group. Follow the response through the next cycle, including adaptation, rebound and the time until effects should appear.

Prefer an intervention with an explicit mechanism and a test that could disprove it. State what to measure, where to look for harm, when to reassess and what would justify reversing course. Use actual baselines or explain how to obtain them. Avoid invented thresholds and precise forecasts from qualitative evidence.

For example, when ticket closures rise but customers wait longer, compare unique resolved issues with repeated closures. A closure quota might encourage early closure, generating repeat contacts and reducing time available for resolution. Check reopen rates and case mix before changing the quota. Track time to durable resolution and guard against neglecting difficult cases.

## Working with Software Architect

When a software decision is involved, pass the outcome, suspected mechanism, constraint, failure conditions and test to the design or review. If Software Architect is already in use, fold these into its recommendation once. Keep this skill usable on its own.

Lead with the answer, then the mechanism, its strongest uncertainty and the smallest useful test. Include a diagram when it clarifies the decision or the user requests it. Distinguish causal arrows from data flows and identify assumptions that could change the conclusion.
