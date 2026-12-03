# Changelog

## v1.0.3

- Dispatch as soon as the Orchestrator can name the question, its owner, and the expected result. The owner keeps unanswered questions through wait timeouts and partial handoffs.
- Check each handed-off claim against the evidence its owner cited. Route additional research, candidate checks, and independent review to the appropriate role.

## v1.0.2

- Keep Orchestrator active across tasks, goals, and follow-ups in the same chat until the user explicitly stops it.
- Carry the role into compaction and recovery summaries even after all assignments close. Reapply the delegation workflow before engineering work resumes.

## v1.0.1

- Require the Orchestrator to delegate all engineering work, including read-only investigation, implementation, integration checks, and independent review. The main session owns scoping, coordination, acceptance, and delivery.
- Keep assignment scope through compaction. The Orchestrator waits for handoffs when no independent work can proceed and reports unavailable roles as blockers.
- Use check results on already reviewed content as acceptance evidence. Fresh review still applies to each Worker candidate, including a no-change implementation result.
- Keep standard release gates and health checks with the Orchestrator. Delegate additional diagnosis, checks, and fixes.
- Document delegation ownership in the shared skill template.
