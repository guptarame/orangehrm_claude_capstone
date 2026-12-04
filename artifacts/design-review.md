# Design Review

## Review Summary

**Overall assessment: ready for planning. No `Critical` and no unresolved `High`
finding remains.** `artifacts/architecture.md` (commit `bac294f`) was reviewed as
what it declares itself to be — an **as-built architecture record**, not a fresh
proposal: `pom.xml` and the full `src/test/java` / `src/test/resources` tree exist,
compile (`mvn -o test-compile` re-confirmed clean during this review), and were
previously verified passing end to end (`artifacts/verification-report.md`, commit
`83fbab3`, **Pass**). This review independently re-confirmed, rather than assumed,
the architecture's own factual claims: no `implicitlyWait` call anywhere in
`src/` (only an explanatory `AD-003` comment in `DriverManager.java`); zero
`org.openqa.selenium` import in `LoginSteps.java`; `pages/` contains only
`BasePage.java` and `LoginPage.java` (no `DashboardPage`/`ResetPasswordPage`);
`NFR-002` is cited only inside `ConfigReader.java`/`ConfigReaderTest.java`
Javadoc as an explicitly-disclaimed convention, never as an approved requirement.

`git diff 3749dea bac294f -- artifacts/architecture.md` confirms the architecture's
**substance is unchanged** from the version (`3749dea`) that the existing
`artifacts/design-review.md` (commit `a0ce9f4`) already reviewed: `AD-001`–`AD-007`
are identical; the only changes are (a) reframing from "to be built" to "as-built"
language, and (b) removing the `DashboardPage`/`ResetPasswordPage` placeholders from
the component diagram and table, because the as-built code genuinely never created
them (`DR-006`, already closed). This means the prior review's findings on
components, data flow, security, reliability, scalability, technology choices, and
testability remain valid without re-derivation — they are **updated and carried
forward**, not reassigned (`sdlc-traceability` never-renumber rule), rather than
rewritten from a blank slate.

This review's own substantive work therefore concentrated on the two items the
Architect Agent explicitly flagged for this step, plus one new discovery:

1. **`NFR-002` still has no formal statement in `requirements.md` (`DR-001`,
   Medium, unchanged).** Confirmed again against the current `requirements.md`
   (commit `172ef30`): it names `NFR-002` only in § Out of Scope and § Open
   Questions, as an unresolved, non-blocking escalation. Does not block `FR-001`,
   which needs no HTTPS-specific verification of its own.
2. **Whether `design-review.md` and `impl-plan.md` need re-validation, decided
   explicitly rather than assumed (`DR-011`, Medium, resolved in this review; and
   `DR-010`, Medium, newly found, open).** Ruling: `design-review.md`'s prior
   findings remain substantively accurate (architecture didn't change), so this
   document **updates** it in place — correcting stale input citations and two
   findings' status (`DR-003`, `DR-005`, both now **Resolved**) — rather than
   discarding and rebuilding it, which is a different disposition than the prior
   rerun's `DR-002` (where the old documents assumed code that did not exist at
   all). Separately, and **not** raised by the Architect, this review found that
   `impl-plan.md`'s `TASK-013`–`TASK-015` entries still read "Not started" even
   though `artifacts/ORCHESTRATION_LOG.md` already records Steps 6 (Review), 7
   (Verify), and 8 (PR) as `✅ Approved`, with a verification report, a CHANGELOG,
   and an **already-open, unmerged pull request (#2)** existing on GitHub. That is
   a genuine, newly-found staleness in `impl-plan.md` (`DR-010`) — the artifact the
   Architect did not itself flag as suspect.

**Readiness: Ready for planning.** All findings are either already resolved, newly
resolved within this review, or explicitly accepted/escalated as non-blocking; none
is `Critical` or unresolved `High`.

## Review Inputs

- `artifacts/architecture.md` — commit `bac294f` ("docs: re-derive architecture as
  as-built for pipeline restart (Step 2)"), human-approved, reviewed in full.
- `artifacts/requirements.md` — commit `172ef30` ("docs: re-derive requirements.md
  from Confluence PRD for pipeline restart"), human-approved; `FR-001`, `AC-001`,
  § Out of Scope, and § Open Questions used as the alignment baseline.
- `.claude/skills/design-review/SKILL.md` (eleven review areas, severity
  definitions, document structure) and `.claude/skills/sdlc-traceability/SKILL.md`
  (ID conventions, never-renumber rule).
- `.claude/rules/sdlc-artifacts.md`, `.claude/rules/code-quality.md`,
  `.claude/rules/tests.md`, `.claude/CLAUDE.md`.
- Prior `artifacts/design-review.md` (commit `a0ce9f4`, findings `DR-001`–`DR-009`)
  and `artifacts/impl-plan.md` (commit `64196e2`, `TASK-001`–`TASK-015`) — read in
  full to decide whether they are stale, per the Architect's flagged open item.
- `artifacts/verification-report.md` (commit `83fbab3`, verdict **Pass**),
  `artifacts/CHANGELOG.md` (commit `040ae48`), `artifacts/ORCHESTRATION_LOG.md` —
  cross-checked against `impl-plan.md`'s task statuses.
- Independent verification performed during this review (not assumed from the
  architecture's own claims):
  - `git diff 3749dea bac294f -- artifacts/architecture.md` — confirms `AD-001`–
    `AD-007` and all component/data-flow content are substantively unchanged;
    only framing language and the `DashboardPage`/`ResetPasswordPage` placeholder
    removal differ.
  - `git diff 83fbab3 HEAD -- src/ pom.xml` — empty; the implementation is
    unmodified since it was last verified passing.
  - `mvn -o test-compile` — clean, no errors, confirming the as-built code still
    compiles.
  - `grep -rn "implicitlyWait" src/` — only the `AD-003` explanatory comment in
    `DriverManager.java`, no actual call.
  - `grep -n "import" src/test/java/com/orangehrm/stepdefinitions/LoginSteps.java`
    — no `org.openqa.selenium` import.
  - `ls src/test/java/com/orangehrm/pages/` — only `BasePage.java`, `LoginPage.java`.
  - `grep -rln "NFR-002" src/` — only `ConfigReader.java` and `ConfigReaderTest.java`
    Javadoc, both explicitly disclaiming it as an approved requirement.
  - `grep -n "LoginSteps\|155\|164\|170" artifacts/requirements.md` (current,
    `172ef30`) — **no match**, versus `git show 3acb3f5:artifacts/requirements.md`
    (the prior approved version), which **did** contain the stale
    `LoginSteps.java` lines 155/164/170 citation. Confirms the citation was
    already removed by the Step 1 rerun.
  - `gh pr view 2` — PR #2 (`test/pipeline-rerun` → `main`) is still `OPEN`,
    unmerged, from the prior completed pipeline run.
  - `artifacts/ORCHESTRATION_LOG.md` rows 1–8 (prior run) show Steps 6/7/8
    `✅ Approved`, versus `artifacts/impl-plan.md`'s `TASK-013`/`TASK-014`/`TASK-015`
    still reading `Status: Not started`.

## Findings

| ID | Severity | Area | Finding | Impact | Recommendation | Decision | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `DR-001` | Medium | Requirements alignment | `NFR-002` (HTTPS transport) is implemented and unit-tested in code (`ConfigReader.getBaseUrl()` fails closed, confirmed by inspection) and adopted as an `AD-004` design constraint, but `artifacts/requirements.md` (commit `172ef30`) names `NFR-002` only in § Out of Scope and § Open Questions, as an explicitly unresolved, non-blocking item. No `NFR-001` exists either, and no measurable target or acceptance criterion for `NFR-002` exists in any approved artifact. | An undefined `NFR-002` cannot be verified by Step 7 against an approved requirement; a future test or code comment citing `NFR-002` traces to an ID with no definition. `FR-001` itself is unaffected — it needs no credentials and `AC-001` does not depend on HTTPS. | Same two options as the prior review, reconfirmed: (i) a future Step 1 revision adds a measurable `### NFR-002` statement to `requirements.md`, or (ii) formally record `NFR-002` as an inherited, out-of-scope project convention. This review does not invent a definition — only Step 1 may amend an approved requirements document. | **Accepted as a finding; escalated to the user (unchanged).** Option (ii) remains the *working* position so Step 4/5 proceed unblocked. Final choice between (i) and (ii) is the user's. | Accepted — escalated to user (non-blocking) |
| `DR-002` | High | SDLC pipeline coverage / Traceability | *(Historical, resolved in the prior review, carried forward unrenumbered.)* The `design-review.md`/`impl-plan.md` on disk before the prior review (commit `a0ce9f4`) were written against a stale baseline (`b448cb4`) that assumed a fully implemented project when none existed. | Would have produced an internally contradictory plan referencing nonexistent code. | Already executed in the prior review: `design-review.md` rewritten; `impl-plan.md` regenerated from `TASK-001`. | **Resolved** (prior review). Not re-opened by this review — this rerun's analogous staleness question is a different situation, addressed fresh as `DR-010`/`DR-011` below, since code now genuinely exists and the architecture's substance did not change. | Resolved (historical) |
| `DR-003` | Medium → **Resolved** | Testability and maintainability | Live-DOM selectors for the six `FR-001` controls had not been inspected as of the prior review (`a0ce9f4`), when `architecture.md` was still a pre-code proposal. | Previously: a wrong selector guess would surface only at Step 5/6/7, not before. | Previously deferred to Step 5 with an explicit non-blocking ruling. | **Now Resolved.** `TASK-002` (commit `f5ad120`) performed the live-DOM inspection; `TASK-007` (commit `f5329e8`) consumed it in `LoginPage`; `artifacts/verification-report.md` (commit `83fbab3`) confirms all six controls resolve and are visible against the live site. No outstanding selector risk remains from this finding — residual markup-drift risk is a normal operational risk, tracked separately in `architecture.md` § Risks, not a design gap. | Resolved |
| `DR-004` | Low | Deployment and CI/CD | No committed/tracked CI workflow exists: re-confirmed this review via `git status --ignored`, `.github/` remains entirely git-ignored with no `workflows/` directory. `FR-001`/`AC-001` continues to be verified only locally, on demand. | No push/PR regression signal; a PR carries no automated check. | Accept local-only, on-demand verification as the operating model — unchanged from the prior review's ruling. | **Confirmed accepted, unchanged.** Reopen only if the user requests a CI workflow as follow-on work. | Accepted — confirmed, no action this run |
| `DR-005` | Medium → **Resolved** | Requirements alignment / SDLC pipeline coverage | The prior, superseded `requirements.md` (commit `3acb3f5`) cited specific, nonexistent `LoginSteps.java` line numbers (155/164/170) as evidence of `FR-001` consistency. | A Planner/Implementation agent could wrongly infer a reference implementation existed at those exact lines. | Previously flagged for a future Step 1 revision; this review must not edit an approved artifact. | **Now Resolved.** Confirmed via `grep` that the current, approved `requirements.md` (commit `172ef30`) **no longer contains** this citation at all — the Step 1 rerun already dropped it (the actual `// FR-001` tags are at lines 33/40/46, confirmed by inspection, and `requirements.md` makes no line-specific claim now). No further action needed. | Resolved |
| `DR-006` | Low | Components and responsibilities | `architecture.md` previously carried `DashboardPage`/`ResetPasswordPage` as out-of-scope placeholders; this rerun's as-built diagram and table correctly **remove** them because neither was ever created. | Low risk of an agent inferring these are deliverables. | None needed — already corrected in `architecture.md` (`bac294f`), confirmed by this review's own `ls src/test/java/com/orangehrm/pages/` (only `BasePage.java`, `LoginPage.java`). | **Closed — confirmed correct in the as-built document.** No further action. | Closed — confirmed |
| `DR-007` | Low | Security and access control | `FR-001`/`@TS_LOG_001` needs no credentials; any future credential handling must route through `ConfigReader`, never hardcoded or logged. | None today; forward guidance only. | No architecture change needed. | **Accepted as forward guidance — confirmed still applicable, no action this step.** Re-verified by inspection: no credential key in `config.properties`, no credential literal anywhere in `src/`. | Closed — informational only |
| `DR-008` | Low | Reliability and fault tolerance | `@TS_LOG_001`'s only mitigation for the external demo site being unreachable/slow is a timeout; no stub or retry exists. | Confirmed, unchanged: an outage or markup change fails the suite with no product defect. | No change — already proportionate and already exercised successfully by the passing verification run. | **Closed — accepted as documented, unchanged.** | Closed — accepted as documented |
| `DR-009` | Low | Scalability and performance | `.claude/CLAUDE.md`'s broader "the suite can run in parallel" claim is narrower in `architecture.md`, which correctly states the JUnit 4 + `cucumber-junit` runner does not execute scenarios in parallel without a runner migration. Re-confirmed this review: no `forkCount`/parallel config exists in `pom.xml`. | A downstream agent trusting the looser `CLAUDE.md` claim could plan around throughput the design does not deliver. | No action in Step 3; `architecture.md`'s narrower, accurate statement remains authoritative for planning purposes. | **Noted, no change, unchanged from prior review.** | Noted — no action this step |
| `DR-010` | Medium | SDLC pipeline coverage / Traceability | **Newly found.** `artifacts/impl-plan.md` (commit `64196e2`) still lists `TASK-013` (code review), `TASK-014` (verification run), and `TASK-015` (PR + changelog) as `Status: Not started`. But `artifacts/ORCHESTRATION_LOG.md` (prior pipeline run) already records Step 6 (Review), Step 7 (Verify), and Step 8 (PR) as `✅ Approved`, with `artifacts/verification-report.md` (commit `83fbab3`, **Pass**), `artifacts/CHANGELOG.md` (commit `040ae48`), and an **already-open, unmerged pull request #2** (`test/pipeline-rerun` → `main`, confirmed via `gh pr view 2`) all existing as evidence those tasks already ran. This was not raised by the Architect Agent; found independently by this review while cross-checking `impl-plan.md` against `ORCHESTRATION_LOG.md` and live GitHub state. | If the Planner or a later agent trusts `impl-plan.md`'s literal task statuses in isolation, it could re-run code review, re-run verification, or — most consequentially — **open a second, duplicate pull request** when PR #2 already exists open on GitHub, wasting review cycles and confusing the PR history. Does not affect `FR-001`/`AC-001`'s substance, which is already verified Pass. | `impl-plan.md`'s `TASK-013`–`TASK-015` status fields should be corrected to `Done` (citing `f836a69`, `83fbab3`, and PR #2 respectively) the next time that artifact is touched, so it matches `ORCHESTRATION_LOG.md`'s record. Until corrected, any agent consuming `impl-plan.md` must cross-check `ORCHESTRATION_LOG.md` and live PR state before assuming TASK-013–015 need to run. | **Accepted as a finding; open, non-blocking for Step 4.** Editing `impl-plan.md` is the Planner Agent's artifact, not this step's — this review does not edit it directly, consistent with the `design-review` skill's edit authority (architecture.md only). Flagged explicitly here so the Planner Agent does not silently re-run completed work or open a duplicate PR. | Accepted — flagged for Planner Agent correction |
| `DR-011` | Medium | SDLC pipeline coverage / Traceability | **Newly found, resolved in this review.** The pre-review `artifacts/design-review.md` (commit `a0ce9f4`) cited the then-current but now-superseded `architecture.md` (`3749dea`) and `requirements.md` (`3acb3f5`) commits in its Review Inputs, and two of its findings (`DR-003`, `DR-005`) carried statuses ("Accepted — deferred to Step 5", "Accepted — escalated to user") that had since been overtaken by events (Step 5 completed and verified; the Step 1 rerun already dropped the stale citation) without the document being updated to say so. This is the concrete form of the Architect's second flagged open item. | Without this correction, a Planner/Implementation agent reading the pre-review document would see outdated commit references and two findings still marked "open"/"deferred" that are, in fact, already settled — a milder version of the staleness class that `DR-002` resolved in the prior pipeline run, though importantly **not** the same failure mode: here the architecture's substance never changed, so no finding needed re-deriving, only re-dating and re-statusing. | This document (the current `design-review.md`) is the fix: Review Inputs now cite `bac294f`/`172ef30`; `DR-003` and `DR-005` are updated to `Resolved`; `DR-010` captures the one genuinely new staleness this review found (in `impl-plan.md`, not `design-review.md` itself). | **Resolved within this review.** `design-review.md` is updated in place (not discarded and rebuilt, since `AD-001`–`AD-007` did not change) — confirmed by `git diff 3749dea bac294f -- artifacts/architecture.md` showing no substantive design change. | Resolved |
| `DR-012` | Low | SDLC pipeline coverage | Pull request #2 (`test/pipeline-rerun` → `main`) from the prior completed pipeline run remains `OPEN` and unmerged (confirmed via `gh pr view 2`) while this rerun continues committing new documentation-only commits to the same branch. No decision has been recorded on whether Step 8 (PR Agent) should update/force-push to the existing PR #2, open a new PR, or the user intends to merge PR #2 as-is once this rerun concludes. | Low risk of confusion at Step 8 if the PR Agent assumes a fresh PR is needed rather than checking for the existing open one; could also surprise reviewers if PR #2's diff silently grows with unrelated documentation-only commits from this rerun. | Step 8 (PR Agent), when reached, should explicitly check `gh pr list`/`gh pr view` for an existing open PR on the current branch before deciding whether to update it or open a new one — do not assume either silently. | **Noted — informational, no action this step.** Outside Step 3's scope (not an architecture or design-review change); flagged so Step 8 does not have to rediscover it. | Noted — informational for Step 8 |

**Counts:** `Critical` 0 · `High` 1 (`DR-002`, resolved, historical) · `Medium` 5
(`DR-001` open/escalated, `DR-003` resolved, `DR-005` resolved, `DR-010` open/
non-blocking, `DR-011` resolved) · `Low` 6 (`DR-004`, `DR-006`, `DR-007`, `DR-008`,
`DR-009`, `DR-012`).

No unresolved `Critical` or `High` finding. `DR-010` (the only remaining open,
non-`Low` item besides the already-accepted `DR-001`) is a documentation-accuracy
gap in `impl-plan.md`, not a blocker: it cannot stop Step 4 from planning against
`FR-001`/`AC-001`, and this review's explicit flag prevents it from being acted on
silently.

## Agreed Design Decisions

| Decision | Rationale | Owner |
| --- | --- | --- |
| `NFR-002`'s HTTPS guard continues in code as a documented `AD-004` convention, not as proof of an approved non-functional requirement. Final decision on amending `requirements.md` with a formal `NFR-002` remains escalated to the user. | `FR-001` does not depend on `NFR-002`; only Step 1 may amend an approved `requirements.md`. (`DR-001`) | User (final call) |
| `artifacts/design-review.md`'s findings are **updated in place**, not regenerated from scratch, because the architecture's substance (`AD-001`–`AD-007`) is unchanged between the version the prior review assessed (`3749dea`) and the current as-built version (`bac294f`). `DR-003` and `DR-005` are marked `Resolved`; Review Inputs now cite the current commits. | Confirmed by `git diff 3749dea bac294f`: only framing language and a (previously agreed) placeholder-removal changed. Rebuilding from scratch would discard still-valid analysis for no reason. (`DR-011`) | Design Review Agent (applied to this file) |
| `artifacts/impl-plan.md`'s `TASK-013`–`TASK-015` status fields are flagged as stale (should read `Done`, not `Not started`) but are **not edited by this step** — correcting them is the Planner Agent's (or the orchestrator's) action, not this review's. The Planner Agent must not re-run or re-plan those tasks without first checking `artifacts/ORCHESTRATION_LOG.md` and live PR state. | `impl-plan.md` is the Planner Agent's artifact; this skill's edit authority is limited to `architecture.md`. Silently trusting the stale status could cause duplicate work, including opening a redundant PR. (`DR-010`) | Planner Agent (corrects status); orchestrator (may also correct directly) |
| Local, on-demand execution (no CI workflow) remains the accepted operating model. | Unchanged from the prior review; neither `FR-001`/`AC-001` nor any approved `NFR` requires continuous execution. (`DR-004`) | User (confirmed, unchanged) |
| `DashboardPage`/`ResetPasswordPage` remain correctly absent from both the architecture and the codebase; the Planner Agent plans no `TASK-###` for either. | Already corrected in the as-built `architecture.md`; confirmed by direct inspection of `src/test/java/com/orangehrm/pages/`. (`DR-006`) | Planner Agent |
| Step 8 (PR Agent), when next reached, must check for the existing open PR #2 before deciding whether to update it or open a new one. | PR #2 is confirmed still open on GitHub; assuming otherwise risks a duplicate or conflicting PR. (`DR-012`) | PR Agent (future step) |

## Rejected or Deferred Findings

| ID | Finding | Rationale |
| --- | --- | --- |
| `DR-011` (alt.) | Fully discard and regenerate `design-review.md` from a blank slate, mirroring how the prior rerun's `DR-002` handled the previous staleness. | **Rejected.** That precedent applied because the architecture itself had been substantively rewritten against a different premise (no code existed). Here, `git diff 3749dea bac294f` shows the architecture's substance is unchanged, so the prior findings remain valid analysis; discarding them would lose that work for no corresponding risk reduction. |
| `DR-010` (alt.) | Have this Design Review step directly edit `artifacts/impl-plan.md` to correct `TASK-013`–`TASK-015` statuses now. | **Deferred to the Planner Agent / orchestrator.** This step's documented edit authority (per the `design-review` skill) is `artifacts/design-review.md` and accepted-finding updates to `artifacts/architecture.md` only; `impl-plan.md` is a different agent's artifact. |
| `DR-012` | Resolve the open-PR-#2 question now, by deciding whether Step 8 should reuse or supersede it. | **Deferred to Step 8.** This is a future pipeline-step decision, not an architecture or design-review matter; flagging it now (rather than silently assuming an answer) is this review's job, deciding it is not. |
| `DR-001` | Define `NFR-002` with a measurable target directly inside `architecture.md` or `design-review.md`, bypassing `requirements.md`. | **Rejected, unchanged from prior review.** Would invert the `PRD → FR/NFR → architecture` traceability chain. Only Step 1 may define an `NFR`. |

## Required Architecture Updates

Applied to `artifacts/architecture.md` in this step (documentation only — no `src/`,
`pom.xml`, or code change):

- **§ Open Questions** — the second bullet ("Should the existing
  `artifacts/design-review.md` and `artifacts/impl-plan.md` be treated as current,
  or regenerated against this rerun?") is updated with this review's ruling and its
  `DR-###` citations: `design-review.md` is updated in place (`DR-011`, resolved);
  `impl-plan.md`'s task content remains accurate but its `TASK-013`–`TASK-015`
  status fields are stale and flagged for correction (`DR-010`, open,
  non-blocking). The first bullet (`NFR-002` status) is reconfirmed unchanged,
  still escalated per `DR-001`.

No change was required to the Overview, drivers table, component diagram,
component responsibilities table, data flow diagram, technology choices, security
considerations, reliability, or scalability sections: all were independently
re-verified against the current repository state (see Review Inputs) and found
accurate and internally consistent as written.

## Open Questions

Two items remain genuinely open for the **user**; neither blocks Step 4 for
`FR-001`:

- **`DR-001` — should `NFR-002` be formally defined in `requirements.md`, or stay
  an inherited convention?** Unchanged from the prior review. Choose: (i) a future
  Step 1 revision adds a measurable `NFR-002` statement, or (ii) record it formally
  as inherited/out-of-scope.
- **`DR-004` — is local, on-demand verification permanently acceptable, or should a
  CI workflow be scheduled as follow-on work?** Accepted for this rerun; flag if
  the user wants it revisited.

Flagged for the **Planner Agent / orchestrator**, not the user, but explicitly not
decided silently:

- **`DR-010` — `impl-plan.md`'s `TASK-013`–`TASK-015` statuses read "Not started"
  despite `ORCHESTRATION_LOG.md` recording those steps `✅ Approved` and PR #2
  already open.** Must be corrected (to `Done`) before — or instead of —
  re-running any of those tasks.

Flagged for the **PR Agent (Step 8)**, when reached:

- **`DR-012` — PR #2 is already open and unmerged.** Decide whether to update it
  or open a new one; do not assume either silently.

Settled in this review and **not** open: `DR-002` (historical, resolved in the
prior review), `DR-003` and `DR-005` (now resolved in this review), `DR-006`
(closed, confirmed), `DR-011` (resolved in this review).

## Readiness Recommendation

**Ready for planning.**

No `Critical` and no unresolved `High` finding. `DR-002` (the only `High`) was
resolved in the prior review and is not reopened. `DR-001` and `DR-010` are the
only items still carrying an "open"/non-`Low` disposition, and both are explicitly
accepted and escalated with a concrete owner (user for `DR-001`; Planner Agent /
orchestrator for `DR-010`) rather than hidden as silent assumptions.

Hand-off instructions for the **Planner Agent (Step 4)**:

1. Treat `artifacts/impl-plan.md`'s `TASK-001`–`TASK-012` content and `Done`
   status as accurate and already satisfied — do not regenerate or re-plan them
   (consistent with `architecture.md`'s own as-built conclusion).
2. **Before doing anything with `TASK-013`–`TASK-015`:** cross-check
   `artifacts/ORCHESTRATION_LOG.md` and live PR state (`gh pr view 2`). These three
   tasks already ran in the prior pipeline continuation — correct their status to
   `Done` rather than re-executing them or asking the Review/Verify/PR Agents to
   redo completed work (`DR-010`).
3. Carry `DR-001` (`NFR-002` undefined) forward as a known limitation; do not
   invent an `NFR-002` definition.
4. Do not plan any `TASK-###` for `DashboardPage`, `ResetPasswordPage`, or a CI
   workflow unless the user explicitly reopens either (`DR-006`, `DR-004`).
5. If, after cross-checking, Step 4 determines there is genuinely no new
   implementation work for `FR-001` (since `AC-001` is already verified Pass),
   it should say so explicitly rather than inventing new tasks to fill the step.
