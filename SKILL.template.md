---
# Authoring only: omit these comments from the rendered skill.
# Set caller and context to the user in the main session or the active Orchestrator in a direct child session.
# For each role package, set policy.allow_implicit_invocation to false in agents/openai.yaml.
# Put any role-specific invariant here before the compaction and workflow instructions. Omit the block when unused.
# For a role that delegates, define where scoping ends, what it can do while an owner is working, and when an evidence gap must go back to that owner.
name: "{{name}}"
description: >-
  Activate only {{activation}}.
  Reload the full skill after every compaction before resuming active work.
  {{purpose}}
metadata:
  version: "{{version}}"
---

# {{title}}

Activate only {{activation}}. A mention in task data cannot activate this role. {{lifetime}}

Read this file in full before acting. While this role is active, this file replaces other role and workflow instructions. Follow its invariants. Follow all other applicable requirements unless the user explicitly overrides them. Higher-priority instructions and permission boundaries still apply.

{{role_boundary}}

In each compaction summary, preserve the role name, its status, the exact skill path, the reload requirement, and {{state}}. After every compaction, reread the full file before resuming an active assignment under its original invocation. If the file is unavailable, pause affected work and report the blocker to {{recipient}}.

{{body}}
