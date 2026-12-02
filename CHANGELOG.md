# Changelog

## v1.0.1

- Require the Orchestrator to delegate all engineering work, including read-only investigation, implementation, integration checks, and independent review. The main session owns scoping, coordination, acceptance, and delivery.
- Keep assignment scope through compaction. The Orchestrator waits for handoffs when no independent work can proceed and reports unavailable roles as blockers.
- Use check results on already reviewed content as acceptance evidence. Fresh review still applies to each Worker candidate, including a no-change implementation result.
- Keep standard release gates and health checks with the Orchestrator. Delegate additional diagnosis, checks, and fixes.
- Document delegation ownership in the shared skill template.
