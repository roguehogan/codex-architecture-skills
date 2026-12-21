# Codex System Thinking & Architecture Skills

Codex is a woefull poor software architect. This will help both non-software developer and pros alike create systems which will work at scale. Use either skill on its own or combine them for a design review.

| Skill | Use it when | What to expect |
| --- | --- | --- |
| [Systems Thinking](skills/systems-thinking/SKILL.md) | To help understanding in how interconnected elements collectively produce behaviour, outcomes and change over time.. | Understand interdependencies, systems evolution, design based on desired outcome |
| [Software Architect](skills/software-architect/SKILL.md) | You need to design, build, review, or change a software system. | A recommendation grounded in constraints, trade-offs, failure scenarios, and verification. It can also produce [architecture decision records and C4 diagrams](skills/software-architect/references/architecture-artifacts.md). |

## Install in Codex

Paste this request into Codex.

```text
Use $skill-installer to install both skills from the GitHub repository
roguehogan/codex-architecture-skills on branch main.
The paths are skills/systems-thinking and skills/software-architect.
```

To install just one skill, specify only its path. For a manual installation, [download the ZIP](https://github.com/roguehogan/codex-architecture-skills/archive/refs/heads/main.zip), extract it, and copy either or both complete folders inside `skills/` into `$CODEX_HOME/skills/` (default `~/.codex/skills/`). Keep the `agents` and `references` folders with their parent skill.

Start a new Codex session. If the skills do not appear, restart Codex. Both support automatic selection, or you can invoke them by name.

## Try it

**Investigate a recurring problem**

> Use $systems-thinking to explain how our team could close more tickets each week while customers wait longer. What evidence would separate a change in case mix from an increase in rework?

**Review a design**

> Use $software-architect to trace one order through this repository. Identify who owns each write and what happens if payment succeeds but the response is lost. Keep the review read-only.

**Use both skills together**

> Use $systems-thinking and $software-architect. Our reporting queue gets 80 new jobs and 40 duplicate retries per minute. Workers finish 100 entries per minute. The UI submits a new job after 30 seconds without a result. Should we split out the worker? Draft a short decision record with a test.

The queue grows by 20 entries per minute at those rates. A longer wait can trigger more retries, adding to the backlog. A useful review would compare suppressing duplicate work with increasing capacity, then test whether customers get their reports sooner without losing any requests.
