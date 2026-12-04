---
description: "Run the full Agentic SDLC Pipeline by executing the orchestrator prompt defined by ORCHESTRATOR_PROMPT."
---

# /run-pipeline

**ORCHESTRATOR_PROMPT** = `.claude/agents/orchestrator.prompt.md`

Read `{ORCHESTRATOR_PROMPT}` in full and execute its **Execution Instructions** exactly as written — Phase A (Pre-Flight Check), Phase B (Step Execution), and Phase C (Pipeline Completion) — including all human review gates, the `ORCHESTRATION_LOG.md` state tracking, and the error-handling rules defined there.
Do not duplicate or re-derive the pipeline logic here — `{ORCHESTRATOR_PROMPT}` is the single source of truth. This command only dispatches to it.