# Implementation Plan

## Overview

This is a **correction pass, not a regeneration.** Per design-review finding
`DR-010` (Medium, open, non-blocking, `artifacts/design-review.md` commit
`1806c5d`), the on-disk `artifacts/impl-plan.md` going into this step still
carried `TASK-013`–`TASK-015` as `Status: Not started`, even though
`artifacts/ORCHESTRATION_LOG.md` already records Steps 5, 6, 7, and 8 from the
**prior completed pipeline run** as `✅ Approved`, and pull request #2
(`test/pipeline-rerun` → `main`) is confirmed still open on GitHub. This step
re-verified that evidence independently rather than trusting any single
artifact, then corrected the status fields to match ground truth. No task in
this plan was re-run, re-planned, or re-numbered as a result.

**Independent re-verification performed this step (not inherited from any
artifact):**

- `git log --oneline` — confirmed commits `63ff6ea`..`75079fc` implement
  `TASK-001`–`TASK-012`; `f836a69` records the `TASK-013` code review;
  `83fbab3` records the `TASK-014` verification report (Pass, 8/8); `040ae48`
  adds the `TASK-015` changelog.
- `mvn -o test` (re-run live, this step, 2026-12-02) — `BUILD SUCCESS`,
  `Tests run: 8, Failures: 0, Errors: 0, Skipped: 0` (7 `ConfigReaderTest` +
  1 `@TS_LOG_001` scenario, 4 steps, all passed). Matches the TASK-014
  verification report's result exactly — `FR-001`/`AC-001` is still green on
  this machine, today, with zero code changes.
- `gh pr view 2 --json state,baseRefName,headRefName,mergeable` — `state:
  OPEN`, `test/pipeline-rerun` → `main`, `mergeable: MERGEABLE`. Confirms
  `DR-012`: PR #2 is real, still open, and not stale/conflicting.
- `git status` / `git diff` on `src/` and `pom.xml` — zero uncommitted changes
  to production or test code. The only local changes are to `.claude/`
  agent/skill prompts, `artifacts/ORCHESTRATION_LOG.md`, and pipeline-tooling
  files (`.mcp.json`, `docs/`, `load-env.ps1`) unrelated to `FR-001`.

**Conclusion: no new engineering work exists for this plan to schedule.**
`FR-001`/`AC-001` is implemented, reviewed, verified, and sitting in an open,
mergeable pull request. `AD-001`–`AD-007` are unchanged (confirmed by Step 2/3
of this rerun). `requirements.md` added no new `FR-###`/`NFR-###` in this
rerun. Inventing a new task to fill out this document would violate `.claude/
rules/code-quality.md` § Scope discipline ("implement only what an approved
task requires") — there is no approved, unimplemented scope left to name.

This plan therefore:

1. Re-states `TASK-001`–`TASK-015` with **corrected** `Status` fields (`Done`,
   with the real commit/evidence each one traces to) — the content, IDs,
   priorities, dependencies, and architecture citations are unchanged from the
   version already reviewed and verified, because no architecture or
   requirement changed.
2. Adds no `TASK-016` or later. The **Risks and Open Questions** section
   records this explicitly, per the instruction to say so rather than invent
   busywork.
3. Carries `DR-010` and `DR-012` forward as resolved-by-this-step and
   flagged-for-Step-8 respectively (see below), so neither is silently
   dropped.

**Second independent re-verification pass (2026-12-08, this run):** this is
the second time Step 4 has run against this same, already-fully-implemented
`FR-001` plan, as part of the user's explicit full Steps 1–8 sequential
re-confirmation run. This pass did not trust the prior pass's "Done"
statuses at face value — it re-checked `git log`, on-disk file existence, a
live `mvn -o test` run, and a live `gh pr view 2` call independently, and
cross-read the freshly re-confirmed `artifacts/architecture.md` and
`artifacts/design-review.md` (both commit `c1905c3`). Conclusion: all
fifteen `TASK-###` statuses are still accurate — none required correction.
The only staleness found was in this document's own narrative: citations of
superseded commits (`bac294f`/`1806c5d` instead of `c1905c3`) and `DR-012`
language that still read as an open decision even though the prior Step 8
run (`a5af5b0`) had already resolved it. Both are corrected in place below;
no `TASK-###` ID was added, removed, or renumbered.

**Third independent re-verification pass (2026-12-09, full pipeline restart
run):** this is a fresh `/orchestrator.prompt` restart from Step 1, not a
continuation of the prior rerun. The only substantive change feeding this
step is a **citation/reference correction**, not a scope change: Step 1 of
this restart migrated requirements from the single-file
`artifacts/requirements.md` (commit `172ef30`, now deleted) to the multi-file
`artifacts/requirements1.md` (commit `877552a`), relocating `FR-001`/`AC-001`
verbatim and **unrenumbered**. Step 2 re-pointed `architecture.md`'s
citations to the new path with no `AD-###` content change (commit `15a6c6c`,
human-approved). Step 3 independently re-verified all twelve prior findings,
found the citation migration introduced no drift, opened and resolved one new
finding (`DR-013`, the citation-migration check itself), and reconfirmed
`DR-010`/`DR-012` as **Resolved** (`artifacts/design-review.md` commit
`7418640`).

This pass did **not** trust any of that at face value. It independently
re-ran ground truth itself:

- `git cat-file -t` on all fifteen commits cited by `TASK-001`–`TASK-015`
  (`63ff6ea`, `f5ad120`, `332e782`, `0d8cb1c`, `36d8122`, `8b1522a`,
  `f5329e8`, `943ca1b`, `56e5010`, `ef76554`, `295f28b`, `75079fc`, `f836a69`,
  `83fbab3`, `040ae48`) and the Step-8 reuse commit `a5af5b0` — every one
  resolves to an existing commit object.
- `find src -type f` — all nine production/test files `TASK-001`–`TASK-012`
  claim to have produced are present on disk, at the same paths.
- `mvn -o test`, re-run live this step (2026-12-09) — `BUILD SUCCESS`,
  `Tests run: 8, Failures: 0, Errors: 0, Skipped: 0` (7 `ConfigReaderTest` + 1
  `@TS_LOG_001` scenario, 4 steps, all passed). Identical result to every
  prior pass — `FR-001`/`AC-001` is still green today, with zero code change.
- `gh pr list --json number,headRefName,title,state,mergeable,baseRefName` —
  three pull requests are currently open, all targeting `main` and all
  `MERGEABLE`: #1 `feature/FR-001-login-page-controls`, #2
  `test/pipeline-rerun`, #3 `feature/fr-001-login-controls-v2`. This is new
  since the 2026-12-08 pass (which saw only PR #2) and is noted below for
  **Step 8's** reconciliation — it does not change any `TASK-###` here, since
  `TASK-015`'s scope (open a PR, write the changelog) was already satisfied by
  PR #2, and `design-review.md`'s `DR-012` finding already rules that the
  reuse-vs-duplicate decision for PR #2 specifically is resolved, separate
  from the newer multi-PR reconciliation question.
- `git status` — clean working tree; `git log -1` on each of
  `artifacts/architecture.md`, `artifacts/design-review.md`,
  `artifacts/requirements1.md` — confirms the commits cited above (`15a6c6c`,
  `7418640`, `877552a`) are in fact the latest touching those files.

**Conclusion of this pass: no task status required correction, and no new
engineering work exists for `FR-001`.** All fifteen `TASK-###` were already
accurate `Done`. The only staleness found was in this document's own **Source
References** and a handful of **Assumptions and Constraints** / **Risks and
Open Questions** bullets, which still cited the now-superseded
`artifacts/requirements.md` (commit `172ef30`) and the now-superseded
`architecture.md`/`design-review.md` commit `c1905c3` instead of the current
`15a6c6c`/`7418640`/`877552a`. Those citations are corrected in place below.
No `TASK-###` ID was added, removed, or renumbered.

## Source References

- Architecture: `artifacts/architecture.md` (commit `15a6c6c`, human-approved
  as of this restart run's Step 2; `AD-001`–`AD-007` unchanged in substance
  since `3749dea`/`c1905c3` — this restart's Step 2 re-verified directly
  against the as-built code with zero drift, the only change being
  requirements-path citations)
- Requirements: `artifacts/requirements1.md` (commit `877552a`,
  human-approved; `FR-001`, `AC-001` relocated verbatim and unrenumbered from
  the now-deleted single-file `artifacts/requirements.md`, commit `172ef30`;
  re-confirmed unchanged in substance by this restart's Step 1/Step 2/Step 3)
- Design review: `artifacts/design-review.md` (commit `7418640`,
  human-approved; `DR-001`–`DR-013`, 0 Critical, 0 unresolved High; `DR-010`
  and `DR-012` both re-confirmed **Resolved** again by this restart's Step 3;
  `DR-013` — the requirements-citation-migration check — opened and resolved
  within that same Step 3 pass)
- Orchestration record: `artifacts/ORCHESTRATION_LOG.md` (Steps 1–3 of this
  full pipeline restart run, plus the complete Steps 1–8 of the two prior
  reruns, including the two earlier Step 4 runs, commits `bc3e8b7` and
  `8f76e14`, that corrected and then re-confirmed `TASK-013`–`TASK-015`)
- Prior verification: `artifacts/verification-report.md` (commit `333189d`,
  **Pass**, 8/8 tests — independently re-run live again this step, same
  result)
- Prior changelog: `artifacts/CHANGELOG.md` (commit `a5af5b0`)
- Open pull requests: GitHub PR #2, `test/pipeline-rerun` → `main`, confirmed
  `OPEN`/`MERGEABLE` via `gh pr list` re-run live this step (2026-12-09);
  PR #1 (`feature/FR-001-login-page-controls`) and PR #3
  (`feature/fr-001-login-controls-v2`) are also open/`MERGEABLE` against
  `main` as of this step — noted for **Step 8** to reconcile, not acted on
  here (no `TASK-###` in this plan is affected, since `TASK-015`'s scope was
  already satisfied by PR #2)

## Assumptions and Constraints

- **Confirmed (`DR-010` resolution):** `TASK-001`–`TASK-012` were implemented,
  committed, and are present on `test/pipeline-rerun` (`git log` confirms
  commits `63ff6ea`..`75079fc`); `TASK-013` (code review) and `TASK-014`
  (verification) already ran and passed in the prior pipeline run (commits
  `f836a69`, `83fbab3`); `TASK-015` (PR + changelog) already produced PR #2
  and `CHANGELOG.md` (commit `040ae48`). None of these three is re-planned or
  re-run by this step.
- **Confirmed (`DR-012` — the PR #2 reuse-vs-duplicate decision — remains
  Resolved, re-verified this step):** PR #2 is still open and `MERGEABLE`
  (re-checked live via `gh pr list` on 2026-12-09). The reuse-vs-duplicate
  decision `DR-012` originally flagged was already made and recorded by the
  prior Step 8 run (commit `a5af5b0`, which reused PR #2 rather than opening
  a second one); `design-review.md` (commit `7418640`, this restart's Step 3)
  independently re-confirms `DR-012` as **Resolved**, not merely carried
  forward as open. This plan still does **not** schedule a second
  PR-creation task. Separately — and new as of this step, not a reopening of
  `DR-012` — `gh pr list` now shows two *additional* open PRs (#1, #3) from
  other branches/runs targeting `main`. That is a reconciliation question for
  this restart's own Step 8 (which PR, if any, to merge/close), not a planning
  gap: no `TASK-###` here needs to change, since `FR-001`'s PR-creation scope
  (`TASK-015`) was already satisfied.
- **Confirmed:** `mvn -o test`, re-run live during this step (2026-12-09),
  reproduces the verification report's result exactly (8/8 passing, zero
  failures) — the passing state is not stale, it is current.
- **Confirmed:** no `pom.xml` or `src/` change is staged or pending; `git
  status` shows a clean working tree.
- **Confirmed:** `AD-001`–`AD-007` are unchanged in substance between the
  version the original `impl-plan.md` (commit `2fa2b02`) was written against
  and the current `architecture.md` (`15a6c6c`) — this restart's Step 2
  independently re-derived the architecture directly against the as-built
  `src/`/`pom.xml` tree and found zero drift, the only change versus the
  immediately prior version (`c1905c3`) being the requirements-path citation
  rewrite from `requirements.md` to `requirements1.md`. No task's
  architecture citation needed to change as a result.
- **Independently re-verified this step (third pass, 2026-12-09, full
  pipeline restart):** this Planner run re-checked ground truth rather than
  trusting the prior `impl-plan.md` text or any single upstream artifact:
  `git cat-file -t` confirms all fifteen cited `TASK-###` commits
  (`63ff6ea`..`040ae48`) plus the Step-8 reuse commit `a5af5b0` still exist;
  all nine production/test files `TASK-001`–`TASK-012` claim to have produced
  are present on disk; `mvn -o test` re-run live reproduces `BUILD SUCCESS`,
  `Tests run: 8, Failures: 0, Errors: 0, Skipped: 0`; `gh pr list` shows PR #2
  still `OPEN`/`MERGEABLE` (plus the two newer PRs #1/#3, noted above for
  Step 8). No task status required correction — all fifteen were already
  accurate. The only staleness found was in this document's own prose: stale
  commit citations for `architecture.md`/`design-review.md`/
  `requirements.md` (pointing at `c1905c3`/`172ef30` instead of the
  now-current `15a6c6c`/`7418640`/`877552a`). Corrected in place this step;
  no `TASK-###` ID was renumbered, added, or removed.
- **Assumption carried forward, unchanged:** the external demo site remains
  reachable over HTTPS with no stub/mocked fallback; this is why `TASK-002`
  and `TASK-014` were originally scoped as live-dependent, and why this step's
  own `mvn -o test` re-run is itself evidence the assumption still holds.
- **No new `FR-###`/`NFR-###` exists to plan against.** `requirements1.md`
  (`877552a`) still defines only `FR-001`/`AC-001`, relocated verbatim and
  unrenumbered from the superseded `requirements.md` (`172ef30`); `NFR-002`
  remains undefined (`DR-001`, escalated to the user, unchanged, outside this
  step's authority to resolve).

## Task List

### TASK-001: Bootstrap the Maven project and package skeleton

- **Status:** Done — implemented and committed as `63ff6ea`. Re-confirmed this
  step: `mvn -o test` runs clean from this `pom.xml` with no compilation
  error.
- **Priority:** High
- **FR/NFR:** FR-001 (enabling)
- **Architecture section:** § Technology Choices (`AD-001`), § Deployment, § Component Diagram (Build and execution)
- **Depends on:** None
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Create `pom.xml` at the repository root targeting JDK 11
  with the `AD-001` stack (Selenium 4.x, Cucumber-JVM 7.x, JUnit 4,
  WebDriverManager 5.x, SLF4J) and the package skeleton under
  `src/test/java/com/orangehrm/{config,driver,hooks,pages,stepdefinitions,runner}`
  and `src/test/resources/features`.
- **Expected output:** `pom.xml`; the `src/test/java` + `src/test/resources`
  directory skeleton.
- **Validation:** `mvn clean install -DskipTests` → BUILD SUCCESS (re-verified
  this step); Surefire includes `**/TestRunner.java` and `**/*Test.java`.

### TASK-002: Confirm live-DOM selectors for the six FR-001 controls (spike)

- **Status:** Done — recorded (not committed as production code) as `f5ad120`.
  Consumed by `TASK-007`'s `LoginPage` locator constants. Re-confirmed this
  step: the live `@TS_LOG_001` run against the same selectors still passes.
- **Priority:** High
- **FR/NFR:** FR-001 (`AC-001`)
- **Architecture section:** § Assumptions and Constraints, § Risks and Mitigations (markup-change risk)
- **Depends on:** None
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Inspected the live login page and determined a locator for
  each of the six `FR-001` controls plus both `placeholder` attributes.
- **Expected output:** Selector inventory, recorded in the `TASK-002` commit
  message and carried into `LoginPage`'s locator comments.
- **Validation:** Each of the six locators resolves to exactly one visible
  element; both placeholder attributes read `"Username"`/`"Password"` — this
  step's live `mvn -o test` run reconfirms both assertions pass today.

### TASK-003: Declare the environment in config.properties

- **Status:** Done — implemented and committed as `332e782`. Re-read this
  step: `src/test/resources/config.properties` present, `base.url` is `https`
  and matches `AC-001`'s URL exactly, `allow.insecure.base.url=false`.
- **Priority:** High
- **FR/NFR:** FR-001 (supplies target URL and timeouts)
- **Architecture section:** § Key Components (`config.properties`), § Technology Choices (`AD-004`)
- **Depends on:** TASK-001
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Added `src/test/resources/config.properties` declaring
  `base.url`, `browser`, `headless`, `explicit.wait`, `page.load.timeout`,
  `allow.insecure.base.url`.
- **Expected output:** `src/test/resources/config.properties`.
- **Validation:** All named keys present with documented defaults; `base.url`
  uses `https` and matches `AC-001`'s URL exactly; no real secret committed.

### TASK-004: Implement ConfigReader with resolution precedence and the HTTPS fail-closed guard

- **Status:** Done — implemented and committed as `0d8cb1c`. Re-read this
  step: `-D` → env → file precedence and the `getBaseUrl()` fail-closed guard
  are present exactly as specified; no `NFR-002` citation in the source.
- **Priority:** High
- **FR/NFR:** FR-001 (supplies target URL and timeouts)
- **Architecture section:** § Technology Choices (`AD-004`), § Key Components (`config.ConfigReader`), § Security Considerations
- **Depends on:** TASK-003
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Implemented `com.orangehrm.config.ConfigReader` as a
  thread-safe singleton with `-D` → env → file precedence and an `https`
  fail-closed guard with a documented, logged insecure opt-out.
- **Expected output:** `src/test/java/com/orangehrm/config/ConfigReader.java`.
- **Validation:** Verified by `TASK-012`'s `ConfigReaderTest` — re-run this
  step, 7/7 passing.

### TASK-005: Implement DriverManager (ThreadLocal WebDriver lifecycle)

- **Status:** Done — implemented and committed as `36d8122`. Re-confirmed
  this step: `mvn -o test` launched and tore down exactly one Chrome session
  with no implicit wait.
- **Priority:** High
- **FR/NFR:** FR-001 (supporting)
- **Architecture section:** § Technology Choices (`AD-005`), § Key Components (`driver.DriverManager`)
- **Depends on:** TASK-004
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Implemented `com.orangehrm.driver.DriverManager` holding
  the session in a `ThreadLocal<WebDriver>`, resolving `chrome | firefox |
  edge`, honouring `headless`, with no implicit wait.
- **Expected output:** `src/test/java/com/orangehrm/driver/DriverManager.java`.
- **Validation:** One session per scenario, clean teardown, no implicit wait
  — re-confirmed in this step's `mvn -o test` log.

### TASK-006: Implement BasePage explicit-wait helpers

- **Status:** Done — implemented and committed as `8b1522a`. Exercised
  end-to-end by this step's passing `@TS_LOG_001` run.
- **Priority:** High
- **FR/NFR:** FR-001 (supporting)
- **Architecture section:** § Technology Choices (`AD-003`), § Key Components (`pages.BasePage`)
- **Depends on:** TASK-004
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Implemented the abstract `BasePage` with shared
  explicit-wait helpers, a visibility predicate that catches
  `TimeoutException` and returns `false`, and no implicit wait.
- **Expected output:** `src/test/java/com/orangehrm/pages/BasePage.java`.
- **Validation:** No helper hard-codes a timeout; the visibility predicate
  does not propagate `TimeoutException`.

### TASK-007: Implement LoginPage — FR-001 locators, missing-controls check, placeholder readers

- **Status:** Done — implemented and committed as `f5329e8`, using the
  `TASK-002` selector inventory. Re-confirmed this step: against the live
  page, `findMissingLoginControls()` returns an empty list and both
  placeholder readers return the correct literal values.
- **Priority:** High
- **FR/NFR:** FR-001 (`AC-001`)
- **Architecture section:** § Key Components (`pages.LoginPage`), § Technology Choices (`AD-002`, `AD-006`)
- **Depends on:** TASK-002, TASK-006
- **Blocked by:** None (TASK-002 is complete)
- **Target agent:** Implementation Agent
- **Description:** Implemented `LoginPage` as the sole owner of all `FR-001`
  DOM knowledge: `open(baseUrl)`, an independent missing-controls check over
  all six controls, and placeholder readers. No assertions in the page class.
- **Expected output:** `src/test/java/com/orangehrm/pages/LoginPage.java`.
- **Validation:** Empty missing-controls list against the live page this
  step; placeholders read `"Username"`/`"Password"`; no assertion or
  `Thread.sleep` in the class.

### TASK-008: Implement Hooks — per-scenario driver lifecycle and failure screenshots

- **Status:** Done — implemented and committed as `943ca1b`. Re-confirmed
  this step: the passing `@TS_LOG_001` run attached no screenshot and left no
  browser process.
- **Priority:** High
- **FR/NFR:** FR-001 (diagnostics and isolation)
- **Architecture section:** § Key Components (`hooks.Hooks`), § Technology Choices (`AD-005`, `AD-007`)
- **Depends on:** TASK-005
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Implemented `Hooks` with `@Before`/`@After` lifecycle:
  launches the driver, attaches a screenshot only on failure, always quits
  the driver in a `finally`.
- **Expected output:** `src/test/java/com/orangehrm/hooks/Hooks.java`.
- **Validation:** Passing scenario attaches no screenshot; a deliberately
  failed scenario (validated during the original TASK-007 review) attaches
  one and still reports the original assertion as the cause.

### TASK-009: Author login.feature scenario @TS_LOG_001 for AC-001

- **Status:** Done — implemented and committed as `56e5010`. Re-confirmed
  this step: `mvn -o test` parsed and executed the file with zero
  undefined/ambiguous steps.
- **Priority:** High
- **FR/NFR:** FR-001 (`AC-001`)
- **Architecture section:** § Recommended Architecture (Specification layer), § Key Components (`login.feature`)
- **Depends on:** TASK-001
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Authored `login.feature` with a `Background` and exactly
  one scenario tagged `@TS_LOG_001 @positive`, with an inline `# FR-001` trace
  comment.
- **Expected output:** `src/test/resources/features/login.feature`.
- **Validation:** Exactly one scenario; `# FR-001` comment and `@TS_LOG_001`
  tag present; steps map one-to-one onto `AC-001`'s outcomes.

### TASK-010: Implement LoginSteps — assertions binding @TS_LOG_001 to LoginPage

- **Status:** Done — implemented and committed as `ef76554`. Re-confirmed
  this step: no `org.openqa.selenium` import or `By.` reference in the file;
  every step bound with no undefined/ambiguous step in the live run.
- **Priority:** High
- **FR/NFR:** FR-001 (`AC-001`)
- **Architecture section:** § Recommended Architecture (Glue layer), § Key Components (`stepdefinitions.LoginSteps`)
- **Depends on:** TASK-004, TASK-007, TASK-009
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Implemented `LoginSteps`, binding every step in
  `@TS_LOG_001`, with zero Selenium API calls and zero locators, embedding
  missing-control names in assertion failures.
- **Expected output:** `src/test/java/com/orangehrm/stepdefinitions/LoginSteps.java`.
- **Validation:** No Selenium import/reference in the file; every step binds
  in this step's live run.

### TASK-011: Implement TestRunner and wire up multi-format reporting

- **Status:** Done — implemented and committed as `295f28b`. Re-confirmed
  this step: `mvn -o test` → 1 scenario, 4 steps, all passed; Cucumber report
  plugins configured in `pom.xml`.
- **Priority:** High
- **FR/NFR:** FR-001 (execution and reporting)
- **Architecture section:** § Key Components (`runner.TestRunner`), § Technology Choices (`AD-001`, `AD-007`)
- **Depends on:** TASK-008, TASK-009, TASK-010
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Implemented `TestRunner` as the JUnit 4 + Cucumber entry
  point, emitting pretty/summary console output plus HTML, JSON, and
  JUnit-XML reports.
- **Expected output:** `src/test/java/com/orangehrm/runner/TestRunner.java`;
  report plugins configured.
- **Validation:** `mvn test` discovers and executes `@TS_LOG_001`; this
  step's run reproduces the same pass/fail counts as the original
  verification report.

### TASK-012: Add ConfigReader unit tests for precedence and the HTTPS guard

- **Status:** Done — implemented and committed as `75079fc`. Re-confirmed
  this step: `mvn -o test` → `Tests run: 7, Failures: 0, Errors: 0, Skipped:
  0` for `ConfigReaderTest`.
- **Priority:** Medium
- **FR/NFR:** FR-001 (supporting) — guard behaviour traces to `AD-004`, not to any approved NFR (`DR-001`)
- **Architecture section:** § Technology Choices (`AD-004`), § Security Considerations
- **Depends on:** TASK-004
- **Blocked by:** None
- **Target agent:** Implementation Agent
- **Description:** Added `ConfigReaderTest` covering `-D` → env → file
  precedence, the HTTPS guard's rejection and opt-out, and fail-closed
  behaviour on a missing key or malformed URL.
- **Expected output:** `src/test/java/com/orangehrm/config/ConfigReaderTest.java`.
- **Validation:** All 7 cases pass, re-confirmed this step; no test cites
  `NFR-002`.

### TASK-013: Code review against the project rules

- **Status:** Done — completed in the prior pipeline run, committed as
  `f836a69`. Finding: 0 Blocker / 0 Major, no source change required. Re-read
  this step: `LoginSteps.java` still has zero Selenium imports; no
  `implicitlyWait` call anywhere in `src/`; no `NFR-002` citation anywhere in
  code. **This step corrects `DR-010`: the task is not re-run, only its status
  field is corrected from the stale "Not started" to "Done."**
- **Priority:** High
- **FR/NFR:** FR-001 (quality gate)
- **Architecture section:** § SDLC Pipeline Components (Step 6, `code-review`)
- **Depends on:** TASK-011, TASK-012
- **Blocked by:** None
- **Target agent:** Review Agent
- **Description:** Reviewed the framework against `.claude/rules/code-quality.md`
  and `.claude/rules/tests.md` plus the architecture's own constraints (no
  Selenium call in `LoginSteps`; no implicit wait; independent control
  evaluation; no hard-coded/logged credential; `// FR-001` trace comments
  present; no `NFR-002` citation; no out-of-scope page object created).
- **Expected output:** Review findings recorded in `ORCHESTRATION_LOG.md` and
  commit `f836a69`; no fix required.
- **Validation:** No `Critical`/unresolved `High` finding; `mvn test`
  re-confirmed 8/8 passing after review (historical record, re-reproduced by
  this step's own `mvn -o test` run).

### TASK-014: Execute the suite and verify AC-001 end to end

- **Status:** Done — completed in the prior pipeline run, committed as
  `83fbab3`. Verdict: **Pass**, 8/8 tests (7 `ConfigReaderTest` + 1
  `@TS_LOG_001`, 4 steps). `artifacts/verification-report.md` exists on disk
  with the full evidence trail. **Independently re-verified by this step**:
  `mvn -o test`, executed live during this planning step (2026-12-09),
  reproduces the identical result — `BUILD SUCCESS`, 8/8 passing, zero
  failures/errors/skips. The verification is not stale; `FR-001`/`AC-001` is
  demonstrably still satisfied by the current code on this branch.
- **Priority:** High
- **FR/NFR:** FR-001 (`AC-001`)
- **Architecture section:** § SDLC Pipeline Components (Step 7, `verify-implementation`)
- **Depends on:** TASK-013
- **Blocked by:** None (external dependency — live HTTPS demo site + local
  browser — was available for both the original run and this step's
  re-verification)
- **Target agent:** Verify Agent
- **Description:** Ran `mvn clean test` and confirmed `@TS_LOG_001` passes,
  demonstrating `AC-001` end to end; wrote `artifacts/verification-report.md`.
- **Expected output:** `artifacts/verification-report.md` (commit `83fbab3`);
  Cucumber reports under `target/`.
- **Validation:** `@TS_LOG_001` passes with zero undefined/skipped steps;
  `ConfigReaderTest` passes; re-run by this step with the same outcome.

### TASK-015: Open the pull request and record the changelog

- **Status:** Done — completed in the prior pipeline run. Pull request #2
  (`test/pipeline-rerun` → `main`) opened and `artifacts/CHANGELOG.md`
  originally committed as `040ae48`. The prior pipeline's **own Step 8
  re-confirmation run (commit `a5af5b0`)** subsequently reused PR #2 rather
  than opening a duplicate — updating its description with Step 6/7's
  re-confirmation evidence and marking `DR-005` Resolved in
  `CHANGELOG.md` — resolving `DR-012` exactly as this document recommends
  below. **Independently re-verified again by this step**: `gh pr list`
  (2026-12-09) confirms PR #2 is still `OPEN`/`MERGEABLE`, the same PR;
  `design-review.md` (commit `7418640`) independently re-confirms `DR-012`
  Resolved. This step corrects no status here — `TASK-015` was already
  correctly `Done` — but notes a **new, separate** observation: two
  additional PRs (#1, #3) are now also open against `main` from other
  branches/runs. That is flagged below for Step 8 to reconcile; it does not
  change `TASK-015`'s own status, since this task's scope (open *a* PR,
  write the changelog) was already satisfied by PR #2.
- **Priority:** Medium
- **FR/NFR:** FR-001
- **Architecture section:** § SDLC Pipeline Components (Step 8, `create-pr`)
- **Depends on:** TASK-014
- **Blocked by:** None
- **Target agent:** PR Agent
- **Description:** Opened PR #2 from `test/pipeline-rerun` to `main`
  describing the framework, with a traceability matrix and Reviewer
  Checklist; wrote `artifacts/CHANGELOG.md`.
- **Expected output:** Pull request #2 (open); `artifacts/CHANGELOG.md`
  (commit `a5af5b0`, most recently updated).
- **Validation:** `gh pr list` shows PR #2 `OPEN`/`MERGEABLE`, re-confirmed by
  this step. `DR-012`'s reuse-vs-duplicate decision is already made and
  recorded (commit `a5af5b0`) — **Resolved**, not an open question. When
  this restart's own Step 8 is next reached, it should independently check
  `gh pr list`/`gh pr view` live and reconcile the three currently-open PRs
  (#1, #2, #3) — a new observation this step, not a reopening of `DR-012`'s
  original reuse-vs-duplicate decision for PR #2.

## Parallelization Opportunities

None applicable this step. Every task above is already `Done`; there is no
remaining work to sequence or parallelize. (Historical note, unchanged from
the original plan: `TASK-001`/`TASK-002` ran concurrently with no shared
prerequisite; `TASK-005`/`TASK-006`/`TASK-012` ran concurrently once
`TASK-004` completed; `TASK-007`/`TASK-008` ran concurrently once their
respective prerequisites were met.)

## Blocked Tasks

| Task | Blocked by | Unblock criteria |
| --- | --- | --- |
| None | — | All fifteen tasks (`TASK-001`–`TASK-015`) are `Done`. No task in this plan is currently blocked. |

`DR-010`'s risk — that a future agent might read a stale "Not started" status
and redo completed work, including opening a duplicate PR — is resolved by
the prior Step 4 run's status correction (commit `bc3e8b7`), not merely
accepted, and independently re-confirmed still accurate by this step.
`DR-012`'s original informational note (check PR #2 before acting) led to
the prior Step 8 run (commit `a5af5b0`) actually reusing PR #2 rather than
opening a duplicate — `design-review.md` (`7418640`) now records `DR-012`
as **Resolved**, not merely carried forward as an open flag. The separate,
newer observation that PRs #1 and #3 are also now open against `main` is a
Step 8 reconciliation matter, not a blocker on any task in this plan.

## Risks and Open Questions

**Carried forward from the design review (not re-decided here):**

- **`DR-001` — `NFR-002` (HTTPS transport) has no definition in any approved
  artifact.** Unchanged. The HTTPS fail-closed guard remains an `AD-004`
  project convention only (`TASK-004`, `TASK-012`); no `NFR-002` task is
  planned. **Open for the user:** amend `requirements1.md` in a future Step 1
  revision, or formally record the guard as an inherited convention. The
  Planner Agent cannot decide this.
- **`DR-010` — resolved by the prior Step 4 run, re-confirmed Resolved again
  this step.** `impl-plan.md`'s `TASK-013`–`TASK-015` status fields read
  `Done`, citing `f836a69` (review), `83fbab3` (verification, Pass), and
  PR #2 + `040ae48` (PR/changelog) — plus the later re-confirmation commits
  `fb5797a`/`333189d`/`a5af5b0` — matching `ORCHESTRATION_LOG.md`'s record
  and `design-review.md` (`7418640`). No completed work was re-run to
  produce or re-confirm this.
- **`DR-012` — Resolved**, re-confirmed independently this step. PR #2 is
  still open/`MERGEABLE` (`gh pr list`, 2026-12-09), and the
  reuse-vs-duplicate decision it flagged was already made by the prior
  Step 8 run (`a5af5b0`, reused PR #2). This plan does not schedule a
  second pull request for that decision. Separately, PRs #1 and #3 are now
  also open against `main` — a new, distinct reconciliation question flagged
  for this restart's own Step 8 (see `DR-013` below and `design-review.md`'s
  Review Summary), not a reopening of `DR-012`.
- **`DR-013` — new design-review finding this restart, already resolved
  within Step 3.** The Step 1→Step 2 requirements-file migration
  (`artifacts/requirements.md` → `artifacts/requirements1.md`) was checked
  for stale/broken citations in `architecture.md`; none were found. This
  plan's own equivalent staleness — stale `impl-plan.md` citations of the
  superseded `requirements.md`/`c1905c3` commits — is what this Step 4 pass
  corrects (see Source References and Assumptions above).
- **`DR-004` — no CI workflow.** Unchanged; local, on-demand verification
  remains the accepted operating model. No CI task is planned.
- **`DR-006` — `DashboardPage`/`ResetPasswordPage`** remain correctly absent
  from the as-built code; no task plans either.
- **`DR-009` — parallel execution** is designed for (`ThreadLocal`) but not
  delivered by the JUnit 4 runner; no task enables it.

**New, Step-8-scoped observation (not a planning gap for this step):**

- **Three pull requests are currently open against `main`**: #1
  (`feature/FR-001-login-page-controls`), #2 (`test/pipeline-rerun`), #3
  (`feature/fr-001-login-controls-v2`), all `MERGEABLE` per `gh pr list`
  re-run live this step (2026-12-09). `TASK-015`'s scope (open a PR, write
  the changelog) is already fully satisfied by PR #2, so this plan schedules
  no new task; reconciling which PR(s) should actually be merged/closed is
  explicitly out of the Planner Agent's authority and is handed to Step 8,
  consistent with `design-review.md`'s Review Summary and Open Questions.

**This step's own finding — stated explicitly, not glossed over:**

- **No new or genuinely outstanding engineering work exists for `FR-001`.**
  Architecture (`AD-001`–`AD-007`) is unchanged; requirements (`FR-001`/
  `AC-001`) are unchanged in substance (only relocated to
  `requirements1.md`, commit `877552a`); the implementation is complete,
  reviewed, and passing (re-verified live by this step: `mvn -o test` → 8/8
  passing); a pull request realizing it is open and mergeable. There is
  nothing left on `FR-001`'s critical path for the Implementation Agent to
  do. **Re-confirmed independently by this third pass (2026-12-09)**, not
  inherited from any prior pass's conclusion: `requirements1.md` (`877552a`)
  and `architecture.md` (`15a6c6c`) are both unchanged in substance per this
  restart's Step 1/2/3, so no new scope exists for Step 4 to schedule. If the
  user wants additional scope (e.g., a new `FR-###` for login outcomes,
  password masking, or a formal `NFR-002` definition), that must originate in
  a Step 1 (Requirements) revision — the Planner Agent has no authority to
  invent requirement-less tasks to fill this document.

**Delivery risks (historical, unchanged from the original plan, retained for
continuity since the tasks they describe are now `Done` but the risk class
itself is still real for any future change to this code):**

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| A future demo-site markup change invalidates the confirmed selector inventory (`TASK-002`) | Medium | High — `@TS_LOG_001` would fail with no product defect | All locators confined to `LoginPage.java`, so any future fix is one-file; this step's live re-run shows no drift today. |
| Demo site unreachable or rate-limiting during a future run | Medium | High — the suite cannot complete offline | No stub fallback by design; report, do not retry. Unaffected this step — the site was reachable and the suite passed. |
| `ConfigReader`'s singleton + system-property mutation could make `ConfigReaderTest` order-dependent if extended later | Low (currently mitigated) | Medium | `TASK-012` already mandates save/restore of every mutated property; re-confirmed deterministic this step (7/7 passing on a clean run). |

## Recommended First Task for Implementation Agent

**None.** Every task in this plan (`TASK-001`–`TASK-015`) is `Done`. There is
no first task to hand to the Implementation Agent for `FR-001` under the
current, unchanged architecture and requirements — independently
re-confirmed again this step (file existence, `git cat-file -t` on every
cited commit, live `mvn -o test`, live `gh pr list`), not merely restated
from a prior pass.

**Recommended next action for the pipeline:** this is the third time Step 4
has reached this same conclusion (2026-12-02, 2026-12-08, and now
2026-12-09), each time by independently re-checking ground truth rather than
trusting the prior pass's text. When Step 5 (Implementation Agent) is next
reached in this restart run, it should likewise independently confirm —
not assume from this document alone — that `TASK-001`–`TASK-015` are all
already `Done` and there is no unimplemented `FR-001` work to pick up, and
report that explicitly rather than inventing a task. `DR-012`'s original
reuse-vs-duplicate decision for PR #2 is not reopened by this step; the
newer observation that PRs #1 and #3 are also open against `main` is a
reconciliation question for this restart's own Step 8, flagged above and in
`design-review.md`, not a Step 4/5 concern.
