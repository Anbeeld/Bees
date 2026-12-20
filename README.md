# Bees

Bees is a set of skills for coordinating software engineering work across subagents.

Install all four skills together. The Orchestrator relies on the supporting skills for investigation, implementation, and review, and each supporting skill requires an assignment from the Orchestrator.

All four skills activate only when explicitly invoked. Start by manually invoking `$orchestrator` in your main session. The [Orchestrator](orchestrator/SKILL.md) scopes the task, explicitly invokes the supporting skills as needed, and verifies the result before delivery. It stays active across requests and goals in that session. Say "stop using Orchestrator" to leave the workflow. A new session or fork requires its own explicit invocation.

The Orchestrator plans every task after synthesizing all initial Investigator results, or once it determines that no investigation is needed. It uses your direction, repository conventions, and the evidence to settle scope. It asks you when a consequential choice still depends on a preference it cannot infer.

For a small, clear change, the Orchestrator passes the request directly to one Worker as a single assignment. For significant work, it publishes the steps or stages in the chat before dispatching any Worker. The plan shows what each step delivers, which assignments can run together, and which inputs, decisions or checks must come first. If evidence or user input materially changes the plan, it explains why and posts the revised plan.

Each distinct deliverable gets a new Worker. The same Worker handles fixes, and a fresh Reviewer checks each submitted version. The Orchestrator verifies each handoff against the raw evidence and source references the subagent provides.

If three reviews of an assignment end in `changes needed` or `inconclusive`, the Orchestrator stops retrying and reassesses the assignment. It stops after two such verdicts if the same kind of defect recurs or the diff grows substantially instead of converging. Required checks still apply.

## Supporting skills

- [Investigator](investigator/SKILL.md) gathers evidence and reproduces reported issues.
- [Worker](worker/SKILL.md) implements a scoped assignment and runs the relevant checks.
- [Reviewer](reviewer/SKILL.md) independently reviews a Worker's result.
