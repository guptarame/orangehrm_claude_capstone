---
name: post-implementation
description: "Post-flight gate the Implementation Agent (Step 5) runs after all approved tasks are implemented and committed, before handing off to the Review Agent (Step 6)."
used-by: ".claude/agents/implementation.agent.md"
---

# Post-Implementation Hook
Run this checklist **after** the `implement-task` skill has finished applying, testing, and committing every approved `TASK-###` for this run, and **before** handing off to the Review Agent. If any item fails, stop and escalate to the user instead of working around it — do not silently skip, assume, or "fix" a failed check.

## 1. Task completion
- [ ] Every `TASK-###` selected for this run is either committed, explicitly deferred with a reason, or reported as blocked to the user — none were silently dropped.
- [ ] No task was committed without the human-in-the-loop approval required by `implement-task`.

## 2. Build and test integrity
- [ ] The working tree builds cleanly after all changes:
  ```powershell
  mvn clean install -DskipTests
  ```
- [ ] The test suite passes (or any failure is already known, reported, and accepted by the user — not silently ignored):
  ```bash
  mvn test
  ```

## 3. Traceability and logging
- [ ] Each commit message references the `TASK-###` (and upstream `FR-###`/`NFR-###`/`AD-###` where applicable) it implements.
- [ ] `generateDocs/implementation.md`'s Run Log has one row per approved task completed this run, with no prior row rewritten or deleted.

## 4. Workspace and credential hygiene
- [ ] `git status` is clean — no stray uncommitted files, debug output, or scratch artifacts left behind.
- [ ] No secret, token, or credential was introduced in code, config, or commit history during this run.

Only once every box above is true, hand off to the **Review Agent** (Step 6) as described in the Gate section of `implementation.agent.md`.
