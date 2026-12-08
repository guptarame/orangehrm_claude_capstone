# Design Review

## Review Summary

**Second independent re-confirmation pass (2026-12-08).** Step 3 of a fresh,
full 8-step orchestrator re-confirmation run (`/orchestrator.prompt`), distinct
from the 2026-12-02 pipeline-restart run that produced the findings below. This
pass did **not** trust the prior pass's conclusions blindly: it independently
re-read `artifacts/architecture.md` (now at commit `1806c5d`) against the
current `artifacts/requirements.md` (commit `172ef30`, re-confirmed unchanged by
Step 1 of this rerun, commit `b99ebac`) and against the as-built code (re-
confirmed unchanged by Step 2 of this rerun, commit `45084b8`), then
independently re-verified each of the twelve existing findings rather than
assuming their recorded status still held.

**Result: eleven of twelve findings are unchanged; two statuses are corrected.**
`DR-010` and `DR-012` — both still carrying an "open"/"non-blocking" status in
this document before this pass — are now marked **Resolved**, because the work
this document itself called for already happened, on this same branch, after
the prior pass wrote it:

- **`DR-010`** (`impl-plan.md`'s `TASK-013`–`TASK-015` statuses stale) —
  independently re-read `artifacts/impl-plan.md`: `TASK-013`/`TASK-014`/
  `TASK-015` now read `Status: Done`, corrected by the Planner Agent's Step 4
  run (commit `bc3e8b7`, `docs: correct impl-plan.md task statuses for
  pipeline restart (Step 4)`), citing `f836a69`, `83fbab3`, and PR #2/`040ae48`
  as evidence, exactly as this document's original recommendation specified.
  Confirmed by direct inspection of the current `artifacts/impl-plan.md`
  (`TASK-015` entry, `Blocked Tasks` table, and its own `DR-010` risk note),
  not merely trusted from the orchestrator's framing.
- **`DR-012`** (PR #2 open, no decision on reuse vs. duplicate) —
  independently re-ran `gh pr view 2`: PR #2 (`test/pipeline-rerun` → `main`)
  is `OPEN`/`MERGEABLE`. The PR Agent's Step 8 run (commit `a5af5b0`, `docs:
  resolve DR-005 and update PR #2 for pipeline-rerun re-confirmation
  (TASK-015)`) already made the decision this finding flagged: it reused PR #2
  (updated its description) rather than opening a duplicate, and recorded that
  resolution in `impl-plan.md`'s `TASK-015` ("This step corrects `DR-010`: no
  second/duplicate PR is planned") and in `artifacts/ORCHESTRATION_LOG.md`'s
  Step 8 row. `gh pr list` confirms no second PR exists from this branch.

The remaining ten findings were each independently re-checked against the
unchanged repository state and found to still hold exactly as recorded: no new
evidence contradicts `DR-001` (`NFR-002` still undefined in `requirements.md`,
confirmed again by reading the current file's § Out of Scope / § Open
Questions), `DR-002` (historical, resolved, not reopened), `DR-003`/`DR-005`
(resolved, unchanged), `DR-004` (`.github/` still untracked/ignored, no
`workflows/` directory, re-confirmed via `git ls-files .github` and `git
status --ignored`), `DR-006` (`ls src/test/java/com/orangehrm/pages/` still
shows only `BasePage.java`/`LoginPage.java`), `DR-007`/`DR-008`/`DR-009` (no
code change since the last pass, `git diff 83fbab3 HEAD -- src/ pom.xml` is
still empty, so the underlying facts are unchanged), and `DR-011` (already
resolved in the prior pass, not reopened).

**Overall assessment: still ready for planning. No `Critical` and no
unresolved `High` finding.** With `DR-010` and `DR-012` now also resolved,
the only items still carrying a non-`Low`, non-`Resolved` disposition are
`DR-001` (`Medium`, explicitly accepted and escalated to the user, unchanged)
— there is nothing new to escalate.

The remainder of this document retains the prior pass's full investigative
record (dated 2026-12-02) rather than being discarded and rewritten, per the
`sdlc-traceability` never-renumber rule and the same "architecture substance
unchanged → update in place" ruling this document already made for itself as
`DR-011`. Sections below are updated only where this pass found something to
correct.

## Review Inputs

- `artifacts/architecture.md` — commit `1806c5d` ("docs: review as-built
  architecture for pipeline restart (Step 3)"), human-approved, re-confirmed
  unchanged by this rerun's Step 2 (commit `45084b8`) against the as-built
  code with zero drift. Content substance is identical to the `bac294f`
  version this document originally reviewed, plus the Open-Questions/Risks
  updates this document itself applied in the prior pass.
- `artifacts/requirements.md` — commit `172ef30`, human-approved, re-confirmed
  unchanged by this rerun's Step 1 twice (commits `57e8871`, `b99ebac`)
  against the live Confluence PRD with zero drift; `FR-001`, `AC-001`, § Out
  of Scope, and § Open Questions used as the alignment baseline, unchanged
  from the prior pass.
- `.claude/skills/design-review/SKILL.md` (eleven review areas, severity
  definitions, document structure) and `.claude/skills/sdlc-traceability/SKILL.md`
  (ID conventions, never-renumber rule).
- `.claude/rules/sdlc-artifacts.md`, `.claude/rules/code-quality.md`,
  `.claude/rules/tests.md`, `.claude/CLAUDE.md`.
- This document's own prior pass (commit `1806c5d`'s companion `design-
  review.md`, findings `DR-001`–`DR-012`) — read in full and independently
  re-verified rather than trusted, per this rerun's explicit instruction not
  to trust prior findings blindly.
- `artifacts/impl-plan.md` (current, post-`bc3e8b7`) — read in full to confirm
  `TASK-013`–`TASK-015` now read `Status: Done` (resolving `DR-010`).
- `artifacts/CHANGELOG.md`, `artifacts/verification-report.md` (commit
  `83fbab3`, verdict **Pass**), `artifacts/ORCHESTRATION_LOG.md` (all rows,
  both pipeline runs) — cross-checked against `impl-plan.md`'s task statuses
  and the live PR state.
- Independent verification performed during this pass:
  - `git log --oneline -- artifacts/architecture.md` and
    `-- artifacts/requirements.md` — confirms both files' latest touching
    commits (`1806c5d`, `172ef30`) match what Steps 1/2 of this rerun
    reported, and `git status` shows neither file modified since.
  - `git diff --stat 83fbab3 HEAD -- src/ pom.xml` — empty; the implementation
    remains unmodified.
  - `ls src/test/java/com/orangehrm/pages/` — only `BasePage.java`,
    `LoginPage.java` (confirms `DR-006` still holds).
  - `git ls-files .github` (empty) and `git status --ignored --short | grep
    github` (`.github/` still ignored) — confirms `DR-004` still holds.
  - `grep -n "TASK-013\|TASK-014\|TASK-015"` against the current
    `artifacts/impl-plan.md` — confirms `Status: Done` for all three, with
    `f836a69`/`83fbab3`/PR #2 citations (resolves `DR-010`).
  - `git show bc3e8b7 --stat` and its commit message — confirms the Planner
    Agent's Step 4 run (prior pipeline continuation) performed exactly the
    correction this document recommended for `DR-010`.
  - `gh pr view 2 --json number,state,title,url,mergeable,headRefOid` — PR #2
    (`test/pipeline-rerun` → `main`) is `OPEN`, `MERGEABLE`. `gh pr list`
    shows no second open PR from this branch.
  - `git show a5af5b0 --stat` and its commit message — confirms the PR
    Agent's Step 8 run (prior pipeline continuation) reused PR #2 rather than
    opening a duplicate, resolving `DR-012` exactly as this document's
    recommendation specified.

## Findings

| ID | Severity | Area | Finding | Impact | Recommendation | Decision | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `DR-001` | Medium | Requirements alignment | `NFR-002` (HTTPS transport) is implemented and unit-tested in code (`ConfigReader.getBaseUrl()` fails closed, confirmed by inspection) and adopted as an `AD-004` design constraint, but `artifacts/requirements.md` (commit `172ef30`) names `NFR-002` only in § Out of Scope and § Open Questions, as an explicitly unresolved, non-blocking item. No `NFR-001` exists either, and no measurable target or acceptance criterion for `NFR-002` exists in any approved artifact. **Re-confirmed unchanged by this pass** against the current `requirements.md` (still commit `172ef30`). | An undefined `NFR-002` cannot be verified by Step 7 against an approved requirement; a future test or code comment citing `NFR-002` traces to an ID with no definition. `FR-001` itself is unaffected — it needs no credentials and `AC-001` does not depend on HTTPS. | Same two options as the prior review, reconfirmed again: (i) a future Step 1 revision adds a measurable `### NFR-002` statement to `requirements.md`, or (ii) formally record `NFR-002` as an inherited, out-of-scope project convention. This review does not invent a definition — only Step 1 may amend an approved requirements document. | **Accepted as a finding; escalated to the user (unchanged across both passes).** Option (ii) remains the *working* position so Step 4/5 proceed unblocked. Final choice between (i) and (ii) is the user's. | Accepted — escalated to user (non-blocking) |
| `DR-002` | High | SDLC pipeline coverage / Traceability | *(Historical, resolved in the first pass, carried forward unrenumbered.)* The `design-review.md`/`impl-plan.md` on disk before the first pass (commit `a0ce9f4`) were written against a stale baseline (`b448cb4`) that assumed a fully implemented project when none existed. | Would have produced an internally contradictory plan referencing nonexistent code. | Already executed in the first pass: `design-review.md` rewritten; `impl-plan.md` regenerated from `TASK-001`. | **Resolved** (first pass). Not re-opened by this pass. | Resolved (historical) |
| `DR-003` | Medium → **Resolved** | Testability and maintainability | Live-DOM selectors for the six `FR-001` controls had not been inspected as of the first pass's starting point (`a0ce9f4`), when `architecture.md` was still a pre-code proposal. | Previously: a wrong selector guess would surface only at Step 5/6/7, not before. | Previously deferred to Step 5 with an explicit non-blocking ruling. | **Resolved**, re-confirmed unchanged by this pass. `TASK-002` (commit `f5ad120`) performed the live-DOM inspection; `TASK-007` (commit `f5329e8`) consumed it in `LoginPage`; `artifacts/verification-report.md` (commit `83fbab3`) confirms all six controls resolve and are visible against the live site. No outstanding selector risk remains — residual markup-drift risk is a normal operational risk, tracked separately in `architecture.md` § Risks, not a design gap. | Resolved |
| `DR-004` | Low | Deployment and CI/CD | No committed/tracked CI workflow exists: re-confirmed this pass via `git ls-files .github` (empty) and `git status --ignored` (`.github/` remains entirely git-ignored, no `workflows/` directory). `FR-001`/`AC-001` continues to be verified only locally, on demand. | No push/PR regression signal; a PR carries no automated check. | Accept local-only, on-demand verification as the operating model — unchanged across both passes. | **Confirmed accepted, unchanged.** Reopen only if the user requests a CI workflow as follow-on work. | Accepted — confirmed, no action this run |
| `DR-005` | Medium → **Resolved** | Requirements alignment / SDLC pipeline coverage | The prior, superseded `requirements.md` (commit `3acb3f5`) cited specific, nonexistent `LoginSteps.java` line numbers (155/164/170) as evidence of `FR-001` consistency. | A Planner/Implementation agent could wrongly infer a reference implementation existed at those exact lines. | Previously flagged for a future Step 1 revision; this review must not edit an approved artifact. | **Resolved**, re-confirmed unchanged by this pass. The current, approved `requirements.md` (commit `172ef30`, re-confirmed twice by this rerun's Step 1) still contains no such citation. No further action needed. | Resolved |
| `DR-006` | Low | Components and responsibilities | `architecture.md` previously carried `DashboardPage`/`ResetPasswordPage` as out-of-scope placeholders; the as-built diagram and table correctly **remove** them because neither was ever created. | Low risk of an agent inferring these are deliverables. | None needed — confirmed correct again this pass via `ls src/test/java/com/orangehrm/pages/` (still only `BasePage.java`, `LoginPage.java`). | **Closed — confirmed correct, re-confirmed unchanged by this pass.** No further action. | Closed — confirmed |
| `DR-007` | Low | Security and access control | `FR-001`/`@TS_LOG_001` needs no credentials; any future credential handling must route through `ConfigReader`, never hardcoded or logged. | None today; forward guidance only. | No architecture change needed. | **Accepted as forward guidance — re-confirmed still applicable, no action this step.** No code change since the last pass (`git diff 83fbab3 HEAD -- src/` empty), so the underlying facts are unchanged. | Closed — informational only |
| `DR-008` | Low | Reliability and fault tolerance | `@TS_LOG_001`'s only mitigation for the external demo site being unreachable/slow is a timeout; no stub or retry exists. | Confirmed, unchanged: an outage or markup change fails the suite with no product defect. | No change — already proportionate and already exercised successfully by the passing verification run. | **Closed — accepted as documented, unchanged across both passes.** | Closed — accepted as documented |
| `DR-009` | Low | Scalability and performance | `.claude/CLAUDE.md`'s broader "the suite can run in parallel" claim is narrower in `architecture.md`, which correctly states the JUnit 4 + `cucumber-junit` runner does not execute scenarios in parallel without a runner migration. Re-confirmed this pass: no code change since the last pass, so no `forkCount`/parallel config has been added. | A downstream agent trusting the looser `CLAUDE.md` claim could plan around throughput the design does not deliver. | No action in Step 3; `architecture.md`'s narrower, accurate statement remains authoritative for planning purposes. | **Noted, no change, unchanged across both passes.** | Noted — no action this step |
| `DR-010` | Medium → **Resolved** | SDLC pipeline coverage / Traceability | `artifacts/impl-plan.md` previously (commit `64196e2`) listed `TASK-013`–`TASK-015` as `Status: Not started` despite `ORCHESTRATION_LOG.md` already recording Steps 6/7/8 `✅ Approved` and PR #2 already open. | Risked a later agent re-running completed work or opening a duplicate pull request. | This document's original recommendation: correct the status fields to `Done` with commit/evidence citations the next time `impl-plan.md` is touched, and flag the risk until then. | **Resolved.** Independently re-verified this pass by reading the current `artifacts/impl-plan.md` directly: `TASK-013`/`TASK-014`/`TASK-015` now read `Status: Done`, citing `f836a69`, `83fbab3`, and PR #2/`040ae48` respectively — corrected by the Planner Agent's Step 4 run (commit `bc3e8b7`) exactly as recommended. `impl-plan.md`'s own `Blocked Tasks` table and `DR-010` risk note confirm "no task in this plan is currently blocked" and "resolved by this step's status correction, not merely accepted." No re-opening needed. | Resolved |
| `DR-011` | Medium | SDLC pipeline coverage / Traceability | *(Historical, resolved in the first pass, carried forward unrenumbered.)* The pre-first-pass `design-review.md` (`a0ce9f4`) cited stale commits and two outdated finding statuses. | Would mislead a Planner/Implementation agent reading outdated references. | Already executed in the first pass: Review Inputs re-pointed, `DR-003`/`DR-005` marked Resolved. | **Resolved** (first pass). Re-confirmed not reopened by this pass — `git diff 3749dea bac294f -- artifacts/architecture.md` (re-checked) still shows no substantive design change, and this pass's own Review Inputs section is again re-pointed to the current commits (`1806c5d`, `172ef30`). | Resolved |
| `DR-012` | Low → **Resolved** | SDLC pipeline coverage | Pull request #2 (`test/pipeline-rerun` → `main`) remained `OPEN` and unmerged while the first pass's rerun continued committing to the same branch, with no recorded decision on reuse vs. a new PR. | Risk of confusion at Step 8 if the PR Agent assumed a fresh PR was needed rather than checking for the existing open one. | This document's original recommendation: Step 8, when reached, should explicitly check `gh pr list`/`gh pr view` before deciding whether to update or open a new PR. | **Resolved.** Independently re-verified this pass via `gh pr view 2`: PR #2 is `OPEN`/`MERGEABLE`; `gh pr list` shows no second PR from `test/pipeline-rerun`. The PR Agent's Step 8 run (commit `a5af5b0`, prior pipeline continuation) reused PR #2 (updated its description) exactly as recommended, and recorded the decision in `impl-plan.md`'s `TASK-015` and `ORCHESTRATION_LOG.md`'s Step 8 row. No duplicate PR exists. | Resolved |

**Counts (this pass):** `Critical` 0 · `High` 1 (`DR-002`, resolved, historical)
· `Medium` 5 (`DR-001` open/escalated — the only remaining non-`Resolved` item
besides `Low`s; `DR-003`, `DR-005`, `DR-010`, `DR-011` all resolved) · `Low` 6
(`DR-004`, `DR-006`, `DR-007`, `DR-008`, `DR-009` closed/accepted/noted;
`DR-012` now resolved).

No unresolved `Critical` or `High` finding. `DR-001` is the only item still
carrying an open, non-`Resolved`, non-`Low` disposition, and it is explicitly
accepted and escalated to the user with a concrete working position — it does
not block Step 4.

## Agreed Design Decisions

| Decision | Rationale | Owner |
| --- | --- | --- |
| `NFR-002`'s HTTPS guard continues in code as a documented `AD-004` convention, not as proof of an approved non-functional requirement. Final decision on amending `requirements.md` with a formal `NFR-002` remains escalated to the user. | `FR-001` does not depend on `NFR-002`; only Step 1 may amend an approved `requirements.md`. (`DR-001`) | User (final call) |
| `artifacts/design-review.md`'s findings are **updated in place** across both passes, not regenerated from scratch, because the architecture's substance (`AD-001`–`AD-007`) has stayed unchanged since the version the first pass assessed (`3749dea`/`bac294f`) through the current as-built version (`1806c5d`). This pass additionally marks `DR-010` and `DR-012` `Resolved`. | Confirmed by `git diff 3749dea bac294f` (first pass) and by direct re-inspection this pass (`git status`, `git log`) showing `architecture.md`/`requirements.md` unchanged since the first pass's conclusions. Rebuilding from scratch would discard still-valid analysis for no reason. (`DR-011`) | Design Review Agent (applied to this file, both passes) |
| `artifacts/impl-plan.md`'s `TASK-013`–`TASK-015` status fields, previously flagged as stale, have been corrected to `Done` by the Planner Agent's Step 4 run (commit `bc3e8b7`), independently re-confirmed by this pass. No further correction is needed; `DR-010` is closed. | `impl-plan.md` is the Planner Agent's artifact; the correction already happened exactly as this document recommended. (`DR-010`) | Closed — no further owner action needed |
| Local, on-demand execution (no CI workflow) remains the accepted operating model. | Unchanged across both passes; neither `FR-001`/`AC-001` nor any approved `NFR` requires continuous execution. (`DR-004`) | User (confirmed, unchanged) |
| `DashboardPage`/`ResetPasswordPage` remain correctly absent from both the architecture and the codebase; no `TASK-###` should be planned for either. | Confirmed again this pass by direct inspection of `src/test/java/com/orangehrm/pages/`. (`DR-006`) | Planner Agent |
| PR #2 has already been reused (not superseded by a duplicate) by the PR Agent's Step 8 run (commit `a5af5b0`), independently re-confirmed by this pass via `gh pr view 2`/`gh pr list`. `DR-012` is closed; no further PR-reuse decision is outstanding. | PR #2 is confirmed `OPEN`/`MERGEABLE` with no second PR from this branch; the decision this finding flagged has already been made and recorded. (`DR-012`) | Closed — no further owner action needed |

## Rejected or Deferred Findings

| ID | Finding | Rationale |
| --- | --- | --- |
| `DR-011` (alt.) | Fully discard and regenerate `design-review.md` from a blank slate, mirroring how the first pass's `DR-002` handled the previous staleness. | **Rejected**, re-confirmed by this pass. That precedent applied because the architecture itself had been substantively rewritten against a different premise (no code existed). Here, the architecture's substance remains unchanged across both passes, so the prior findings remain valid analysis; discarding them would lose that work for no corresponding risk reduction. |
| `DR-010` (alt.) | Have this Design Review step directly edit `artifacts/impl-plan.md` to correct `TASK-013`–`TASK-015` statuses. | **Correctly deferred to the Planner Agent** in the first pass, and that agent did in fact perform the correction (commit `bc3e8b7`), confirming the deferral was the right call rather than an unresolved gap. Not re-opened. |
| `DR-012` | Resolve the open-PR-#2 question within Step 3, by deciding whether Step 8 should reuse or supersede it. | **Correctly deferred to Step 8** in the first pass, and that agent did in fact make and record the decision (commit `a5af5b0`, reused PR #2). Not re-opened. |
| `DR-001` | Define `NFR-002` with a measurable target directly inside `architecture.md` or `design-review.md`, bypassing `requirements.md`. | **Rejected, unchanged across both passes.** Would invert the `PRD → FR/NFR → architecture` traceability chain. Only Step 1 may define an `NFR`. |

## Required Architecture Updates

Applied to `artifacts/architecture.md` in this pass (documentation only — no
`src/`, `pom.xml`, or code change):

- **§ Risks and Mitigations** — the row describing `impl-plan.md`'s
  `TASK-013`–`TASK-015` statuses as still reading "Not started" is corrected:
  that risk has materialized into a fix, not merely been accepted. Updated to
  record that the Planner Agent's Step 4 run (commit `bc3e8b7`) already
  corrected the statuses to `Done`, resolving `DR-010`, independently
  re-confirmed by this pass.
- **§ Open Questions** — the second bullet is updated to record that both
  items it flagged for the Planner Agent/orchestrator (`DR-010`) and for
  Step 8 (`DR-012`) are now resolved: `impl-plan.md`'s `TASK-013`–`TASK-015`
  read `Done` (commit `bc3e8b7`), and PR #2 was reused rather than duplicated
  (commit `a5af5b0`). The first bullet (`NFR-002` status, `DR-001`) is
  reconfirmed unchanged, still escalated to the user.

No change was required to the Overview, drivers table, component diagram,
component responsibilities table, data flow diagram, technology choices,
security considerations, reliability, or scalability sections: all were
independently re-verified against the current repository state (see Review
Inputs) and found accurate and internally consistent as written, identical to
the first pass's conclusion.

## Open Questions

One item remains genuinely open for the **user**; it does not block Step 4 for
`FR-001`:

- **`DR-001` — should `NFR-002` be formally defined in `requirements.md`, or
  stay an inherited convention?** Unchanged across both passes. Choose:
  (i) a future Step 1 revision adds a measurable `NFR-002` statement, or
  (ii) record it formally as inherited/out-of-scope.
- **`DR-004` — is local, on-demand verification permanently acceptable, or
  should a CI workflow be scheduled as follow-on work?** Accepted across both
  passes; flag if the user wants it revisited.

Settled and **not** open (confirmed again by this pass):

- `DR-002` (historical, resolved in the first pass).
- `DR-003`, `DR-005`, `DR-011` (resolved in the first pass, re-confirmed
  unchanged by this pass).
- `DR-006` (closed, confirmed correct, re-confirmed by this pass).
- `DR-010` — **newly settled by this pass**: `impl-plan.md`'s
  `TASK-013`–`TASK-015` statuses were corrected to `Done` by the Planner
  Agent's Step 4 run (commit `bc3e8b7`), independently re-verified here.
- `DR-012` — **newly settled by this pass**: PR #2 was reused by the PR
  Agent's Step 8 run (commit `a5af5b0`) rather than a duplicate being opened,
  independently re-verified here via live `gh` queries.

## Readiness Recommendation

**Ready for planning.**

No `Critical` and no unresolved `High` finding. `DR-002` (the only `High`) was
resolved in the first pass and is not reopened. `DR-001` is the only item
still carrying an open, non-`Resolved` disposition, and it is explicitly
accepted and escalated to the user with a concrete working position, not
hidden as a silent assumption. `DR-010` and `DR-012` — the two items this
document previously flagged as open/non-blocking — are both now independently
confirmed **Resolved**, since the Planner Agent (Step 4) and PR Agent (Step 8)
of the prior pipeline continuation already performed exactly the corrections
this document recommended.

Hand-off instructions for the **Planner Agent (Step 4)** of this rerun:

1. Treat `artifacts/impl-plan.md`'s `TASK-001`–`TASK-015` content and `Done`
   status as accurate and already satisfied — do not regenerate or re-plan
   them, and do not re-apply the `DR-010` correction; it is already done
   (commit `bc3e8b7`), independently re-confirmed by this pass.
2. Do not reopen the `DR-012` PR-reuse question; it is already resolved
   (commit `a5af5b0`, PR #2 reused), independently re-confirmed by this pass.
3. Carry `DR-001` (`NFR-002` undefined) forward as a known limitation; do not
   invent an `NFR-002` definition.
4. Do not plan any `TASK-###` for `DashboardPage`, `ResetPasswordPage`, or a CI
   workflow unless the user explicitly reopens either (`DR-006`, `DR-004`).
5. If Step 4 of this rerun independently confirms there is genuinely no new
   implementation work for `FR-001` (since `AC-001` is already verified Pass
   and all fifteen tasks are `Done`), it should say so explicitly rather than
   inventing new tasks to fill the step — consistent with the first pass's
   Planner conclusion, but re-verified, not assumed, by Step 4 of this rerun.
