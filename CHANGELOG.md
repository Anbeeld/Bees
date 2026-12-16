# Changelog

## v1.2.0

- Add a review/repair circuit breaker per assignment: cap direct repair loops at 3 non-accept verdicts (or 2 when the same defect class recurs or the diff expands instead of converging), preserve the count through compaction, and require splitting, re-investigating, deferring off-critical-path work, or escalating to the user rather than auto-accepting or retrying indefinitely.
- Keep fresh Reviewers and require each Reviewer to finish a full pass over the assigned scope and report all confirmed material defects in one report, without failing a candidate on out-of-scope polish or non-blocking nits.
- Retire Workers once their scoped deliverable is accepted or closed and spawn a fresh Worker for each subsequent distinct deliverable, avoiding perpetual subsystem-scoped sessions.
- Require Planning to check the runtime and compute feasibility of self-authored gates, sequence critical-path deliverables and mandatory repo checks ahead of secondary harnesses or polish, and keep Worker deliverables bounded in size.

## v1.1.2

- Investigators, Workers, and Reviewers include concise raw evidence and source references in handoffs. The Orchestrator assesses that evidence in chat and delegates any additional inspection, extraction, or comparison.
- Reconcile assignments, candidate versions, and review status after compaction, interruption, or a workflow correction. Restore missed checks and reviews before proceeding.
- Review returned scratch candidates before integration and stage only accepted content. Keep progress updates focused on decisions, material findings, blockers, and milestones.

## v1.1.1

- Label published chat plans with `Plan:`. For a material revision, explain what changed and why, then place `Updated plan:` above the remaining steps or stages.

## v1.1.0

- Add a required Planning phase before any Worker starts. Begin once all initial Investigator results have been synthesized or the Orchestrator has established that no investigation is needed. A small, clear change goes directly to one Worker as a single assignment, without a written plan or step breakdown.
- Publish significant plans in the chat. Identify what each step or stage will deliver, which assignments can run together, and which inputs, decisions or checks must come first. Track the work in proportion to its coordination needs.
- When a plan changes materially, reconcile affected assignments and explain the change and revised plan in the chat. During planning or replanning, ask the user only when a consequential choice still depends on a preference the available evidence cannot resolve. Preserve the active plan through compaction and recovery.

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
