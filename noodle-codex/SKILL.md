---
name: noodle-codex
description: "Run Codex CLI (exec, resume) for parallel work, delegating tasks to another model, or background code generation. Handles code analysis, refactoring, and automated editing. Includes Spark vs standard guidance. Triggers: \"codex\", \"run codex\", \"use codex to\"."
disable-model-invocation: true
---

Before following this file, read [the runtime adapter](/Users/danilomartinelli/.pstack-orca/versions/0.1.5/docs/harness/runtime.md). Apply its mappings to host-specific tools, models and paths; retain the remaining workflow. If the Skills CLI copy lacks a package file, resolve it from this skill's original path in the source checkout or GitHub commit recorded in the project's `skills-lock.json`.

# noodle-codex

Read [the collection adapter](/Users/danilomartinelli/.pstack-orca/versions/0.1.5/docs/harness/collections.md), then the [complete original workflow](/Users/danilomartinelli/.pstack-orca/versions/0.1.5/vendor/lauren/noodle/.agents/skills/codex/SKILL.md). Follow that full workflow with the runtime mappings. Resolve resources relative to its real source file. Within this collection, original skill name `codex` means this entry point.
