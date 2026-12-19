---
name: noodle-execute
description: "Implementation methodology for executing tasks. Handles scoping, decomposition, worktree workflow, verification, and commit conventions. Triggers: \"execute\", \"implement\", \"build this\", \"code this\"."
disable-model-invocation: true
---

Before following this file, read [the runtime adapter](/Users/danilomartinelli/.pstack-orca/versions/0.1.5/docs/harness/runtime.md). Apply its mappings to host-specific tools, models and paths; retain the remaining workflow. If the Skills CLI copy lacks a package file, resolve it from this skill's original path in the source checkout or GitHub commit recorded in the project's `skills-lock.json`.

# noodle-execute

Read [the collection adapter](/Users/danilomartinelli/.pstack-orca/versions/0.1.5/docs/harness/collections.md), then the [complete original workflow](/Users/danilomartinelli/.pstack-orca/versions/0.1.5/vendor/lauren/noodle/.agents/skills/execute/SKILL.md). Follow that full workflow with the runtime mappings. Resolve resources relative to its real source file. Within this collection, original skill name `execute` means this entry point.
