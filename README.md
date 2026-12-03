# Bees

Bees is a set of skills for coordinating software engineering work across subagents.

Install all four skills together. The Orchestrator relies on the supporting skills for investigation, implementation, and review, and each supporting skill requires an assignment from the Orchestrator.

All four skills activate only when explicitly invoked. Start by manually invoking `$orchestrator` in your main session. The [Orchestrator](orchestrator/SKILL.md) scopes the task, explicitly invokes the supporting skills as needed, and verifies the result before delivery. It stays active across requests and goals in that session. Say "stop using Orchestrator" to leave the workflow. A new session or fork requires its own explicit invocation.

## Supporting skills

- [Investigator](investigator/SKILL.md) gathers evidence and reproduces reported issues.
- [Worker](worker/SKILL.md) implements a scoped assignment and runs the relevant checks.
- [Reviewer](reviewer/SKILL.md) independently reviews a Worker's result.
