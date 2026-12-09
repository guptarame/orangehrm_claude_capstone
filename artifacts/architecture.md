# Architecture

## Overview

This repository is a **Selenium + Java + Cucumber BDD test automation framework**
(Maven, JUnit 4, Page Object Model) that drives the already-live, externally hosted
OrangeHRM demo application. There is no application-under-test source in this
repository — "architecture" here means the layering of the *test* framework
(feature specification, step glue, Page Objects, driver/config infrastructure) that
realizes verification of `FR-001` (`AC-001`). Unlike the prior Step 2 run on this
branch (commit `3749dea`, written when no `pom.xml`/`src/` existed), **this document
describes an as-built architecture**: `pom.xml` and the full `src/test/java` /
`src/test/resources` tree already exist, were implemented in a prior completed
pipeline run (`TASK-001`–`TASK-012`), and were verified passing end-to-end
(`artifacts/verification-report.md`, commit `83fbab3`, verdict **Pass**). This
re-derivation confirms, against the current `artifacts/requirements1.md`
(commit `877552a`, which relocated `FR-001`/`AC-001` verbatim and unrenumbered
from the now-superseded single-file `artifacts/requirements.md`), that the
existing implementation already satisfies `FR-001` (`AC-001`) with no code
change required, and records why. This Step 2 run (2026-12-09 full pipeline
restart) independently re-verified that conclusion directly against the
current source tree (`src/`, `pom.xml`) rather than assuming the prior
assessment still held: no drift was found — the only correction needed is
updating citations from the superseded `artifacts/requirements.md` path to
`artifacts/requirements1.md` throughout this document.

## Architectural Goals and Drivers

| Driver | Source | Architectural consequence |
| --- | --- | --- |
| `FR-001` — login page displays all required controls (logo/branding, Username field, Password field, Login button, "Forgot your password?" link, footer with copyright + social links) | `artifacts/requirements1.md` § FR-001 | A single Page Object (`LoginPage`) owns all six control locators; the step layer (`LoginSteps`) owns only assertions (`AD-002`). Already implemented and realized by scenario `@TS_LOG_001`. |
| `AC-001` — all controls **visible** after the page finishes loading | `artifacts/requirements1.md` § AC-001 | Presence is insufficient: every check uses Selenium `visibilityOfElementLocated`, not `presenceOfElementLocated`. Page-load completion is established by `LoginPage.open()` waiting for the Username field before any control check runs (`AD-003`). |
| Diagnosability of an `FR-001` failure (six named controls in one criterion) | Derived from `AC-001` | `LoginPage.findMissingLoginControls()` evaluates all six controls **independently** and collects missing ones into a list rather than short-circuiting, so a failure message names every missing control (`AD-006`). |
| Deterministic synchronization | `.claude/rules/tests.md` (determinism) | Explicit waits only; **no implicit wait** anywhere in the codebase (confirmed: no `implicitlyWait` call exists), so a legitimate "not displayed" outcome costs exactly its own timeout, not a hidden global one (`AD-003`). |
| Mandated project structure and conventions (Page Object Model, no Selenium calls in step defs, `ConfigReader`/`DriverManager`/`Hooks` names and responsibilities) | `.claude/CLAUDE.md` § Application architecture / Key conventions | Already followed by the existing code (`AD-001`, `AD-002`, `AD-004`, `AD-005`), confirmed by direct inspection rather than re-derived. |
| HTTPS transport guard referenced as `NFR-002` | `.claude/CLAUDE.md` § Configuration (`getBaseUrl()` fails closed unless scheme is `https`) | Already implemented in `ConfigReader` (`AD-004`) as a project convention. **Not** claimed as satisfying an approved non-functional requirement: `artifacts/requirements1.md` (commit `877552a`) names `NFR-002` only in § Out of Scope and § Open Questions, as an unresolved, non-blocking escalation carried forward from the prior pipeline run — no `NFR-001`/`NFR-002` statement, measurable target, or acceptance criterion exists in any approved artifact. See [Open Questions](#open-questions). |
| Reporting that lets Step 7 (Verify) and a human triage an `FR-001` failure without re-running | Derived from the pipeline's gated, artifact-driven workflow (`.claude/CLAUDE.md` § Agentic SDLC pipeline) | Already implemented: multi-format Cucumber reports (`target/cucumber-reports/{cucumber.html,cucumber.json,cucumber.xml}`) plus failure screenshots via `Hooks` (`AD-007`). |

## Recommended Architecture

A four-layer, one-way-dependency test architecture, matching `.claude/CLAUDE.md`'s
mandated structure, **already built and verified**. Each layer calls only the layer
below it, which keeps `FR-001`'s verification expressible in one Gherkin scenario and
one Page Object.

1. **Specification layer** — `src/test/resources/features/login.feature`. One Gherkin
   scenario, `@TS_LOG_001 @positive`, states `AC-001`'s outcome in business-readable
   language with an inline `# FR-001` trace comment.
2. **Glue layer** — `LoginSteps` (step bindings) and `Hooks` (per-scenario lifecycle).
   Contains assertions and orchestration only; confirmed **zero** Selenium API calls
   or locator references in `LoginSteps.java`.
3. **Page Object layer** — `BasePage` + `LoginPage`. Sole owner of locators, waits,
   and page interactions; all `FR-001` DOM knowledge is confined to `LoginPage`.
   `DashboardPage` / `ResetPasswordPage`, named as future-story placeholders in
   `.claude/CLAUDE.md`'s target structure, do **not** exist in this implementation —
   they were never required by any approved task and none was created
   (confirmed: `find src/test/java/com/orangehrm/pages` lists only `BasePage.java`
   and `LoginPage.java`).
4. **Infrastructure layer** — `ConfigReader` (configuration + HTTPS guard),
   `DriverManager` (`ThreadLocal<WebDriver>` browser lifecycle), `config.properties`.
   Shared by all pages.

The **system under test is external and read-only** to this repository: the
framework never deploys, seeds, or mutates OrangeHRM. For `FR-001` the interaction is
purely observational (navigate, read visibility and placeholder attributes), so
`@TS_LOG_001` needs no credentials and no state cleanup — confirmed by the existing
`login.feature`/`LoginSteps` pair, which resolves only `base.url` through
`ConfigReader`.

## Component Diagram

```mermaid
graph TD
    subgraph BUILD["Build and execution"]
        MVN["Maven + Surefire 3.5.2<br/>pom.xml (JDK 11 target)"]
        RUN["TestRunner<br/>JUnit 4 + Cucumber entry point"]
    end

    subgraph SPEC["1. Specification layer"]
        FEAT["features/login.feature<br/>@TS_LOG_001 realizes FR-001"]
    end

    subgraph GLUE["2. Glue layer"]
        STEPS["LoginSteps<br/>assertions only, no Selenium"]
        HOOKS["Hooks<br/>@Before setup / @After screenshot + quit"]
    end

    subgraph PAGES["3. Page Object layer"]
        BASE["BasePage<br/>explicit-wait helpers"]
        LOGIN["LoginPage<br/>FR-001 locators + readers"]
    end

    subgraph INFRA["4. Infrastructure layer"]
        CFG["ConfigReader<br/>singleton, -D / env / file, HTTPS guard"]
        PROPS["config.properties<br/>base.url, browser, timeouts"]
        DRV["DriverManager<br/>ThreadLocal WebDriver"]
    end

    subgraph EXT["External - not in this repository"]
        WDM["WebDriverManager<br/>driver binary resolution"]
        BROWSER["Local browser<br/>chrome / firefox / edge"]
        SUT["OrangeHRM demo site<br/>opensource-demo.orangehrmlive.com"]
    end

    MVN --> RUN
    RUN --> FEAT
    FEAT --> STEPS
    RUN --> HOOKS
    HOOKS --> DRV
    STEPS --> LOGIN
    STEPS --> CFG
    STEPS --> DRV
    LOGIN --> BASE
    BASE --> CFG
    CFG --> PROPS
    DRV --> CFG
    DRV --> WDM
    WDM --> BROWSER
    BASE -->|"Selenium W3C protocol"| BROWSER
    BROWSER -->|"HTTPS"| SUT

    classDef fr001 fill:#d6ebff,stroke:#2a6ebb,stroke-width:2px
    class FEAT,STEPS,LOGIN fr001
```

Blue = components carrying an `FR-001` trace. Unlike the prior (pre-code) Step 2
document, no out-of-scope placeholder components (`DashboardPage`,
`ResetPasswordPage`) appear here, because this diagram reflects what was actually
built, not a proposed target layout — neither class exists in `src/test/java`.

## Key Components and Responsibilities

| Component | Responsibility | FR/NFR |
| --- | --- | --- |
| `src/test/resources/features/login.feature` (`@TS_LOG_001`) | Business-readable specification of `AC-001`: asserts all six required controls are displayed plus both placeholder values. Carries an inline `# FR-001` trace comment. (`AD-001`, `AD-006`) | `FR-001` (`AC-001`) |
| `stepdefinitions.LoginSteps` — "all required login controls should be displayed" step | Fails the scenario when `LoginPage`'s missing-controls check returns a non-empty list, embedding the missing control names in the assertion message. Tagged `// FR-001`. (`AD-002`, `AD-006`) | `FR-001` |
| `stepdefinitions.LoginSteps` — Username/Password placeholder steps | Assert the Username field's placeholder equals `"Username"` and the Password field's placeholder equals `"Password"`. Tagged `// FR-001`. (`AD-002`) | `FR-001` |
| `pages.LoginPage` — missing-controls check | Evaluates all six required controls (logo, Username field, Password field, Login button, Forgot-password link, footer copyright + social links) independently, using selectors confirmed against the live DOM, and returns the names of those not visible. Sole owner of `FR-001` locators. (`AD-002`, `AD-006`) | `FR-001` |
| `pages.LoginPage` — placeholder readers | Read the `placeholder` DOM attribute for the step layer to compare; no assertion lives in the page class. (`AD-002`) | `FR-001` |
| `pages.LoginPage.open(baseUrl)` | Navigates to `base.url` and waits for the Username field, establishing `AC-001`'s "page finishes loading" precondition before any control check runs. Bound to the `Background` step. (`AD-003`) | `FR-001` (`AC-001`) |
| `pages.BasePage` | Shared explicit-wait helpers (visibility checks that convert a `TimeoutException` into a first-class `false`, so "not displayed" is a reportable outcome rather than a thrown error). (`AD-003`) | `FR-001` (supporting) |
| `config.ConfigReader` | Thread-safe singleton; resolves every key with `-D` → environment variable → `config.properties` precedence. Supplies `base.url`, `explicit.wait`, `page.load.timeout`, `browser`, `headless`. Fails closed on a non-`https` `base.url` (HTTPS guard adopted from `.claude/CLAUDE.md`; see [Open Questions](#open-questions) on `NFR-002`'s undefined status). (`AD-004`) | `FR-001` (supplies target URL and timeouts); HTTPS guard referenced as `NFR-002` by convention, **not** by an approved requirement |
| `driver.DriverManager` | Creates and disposes the browser session per thread via `ThreadLocal<WebDriver>`; applies the page-load timeout; deliberately applies **no** implicit wait. (`AD-005`) | `FR-001` (supporting) |
| `hooks.Hooks` | `@Before` launches the driver before the first step; `@After` attaches a failure screenshot (best-effort, never masking the original failure) and always quits the driver. Guarantees a fresh, isolated session per scenario. (`AD-005`, `AD-007`) | `FR-001` (diagnostics and isolation) |
| `runner.TestRunner` | JUnit 4 + Cucumber entry point; discovers `src/test/resources/features`, binds glue packages, emits pretty/HTML/JSON/JUnit-XML reports. (`AD-001`, `AD-007`) | `FR-001` (execution and reporting) |
| `src/test/resources/config.properties` | Declares the environment: `base.url` (the `.../auth/login` URL named in `AC-001`), `browser`, `headless`, `explicit.wait`, `page.load.timeout`, `allow.insecure.base.url`. (`AD-004`) | `FR-001` |
| `config.ConfigReaderTest` | Unit-tests `ConfigReader`'s `-D` → env → file precedence and the HTTPS fail-closed guard (including the explicit opt-out and malformed-URL/missing-key failure modes), without citing `NFR-002`. | Supports `AD-004`; not traced to any approved `NFR` |

## Data Flow

Verified `FR-001` / `AC-001` end-to-end flow, as actually executed by scenario
`@TS_LOG_001` (per `artifacts/verification-report.md`, commit `83fbab3`, **Pass**):

```mermaid
sequenceDiagram
    autonumber
    participant MVN as Maven Surefire
    participant RUN as TestRunner
    participant HK as Hooks
    participant DRV as DriverManager
    participant CFG as ConfigReader
    participant ST as LoginSteps
    participant LP as LoginPage / BasePage
    participant BR as Browser
    participant SUT as OrangeHRM demo site

    MVN->>RUN: run TestRunner (optional tag filter)
    RUN->>HK: @Before (scenario @TS_LOG_001)
    HK->>DRV: createDriver()
    DRV->>CFG: browser, headless, page.load.timeout
    DRV->>BR: launch session (no implicit wait)

    Note over ST,SUT: Background - Given the user is on the OrangeHRM login page
    RUN->>ST: Given step
    ST->>CFG: getBaseUrl()
    CFG-->>ST: https base.url (fails closed if not https)
    ST->>LP: open(baseUrl)
    LP->>BR: navigate
    BR->>SUT: GET /web/index.php/auth/login over HTTPS
    SUT-->>BR: login page DOM
    LP->>BR: waitForVisible(username) - AC-001 "page finished loading"

    Note over ST,BR: Then all required login controls should be displayed - FR-001
    RUN->>ST: Then step (FR-001)
    ST->>LP: findMissingLoginControls()
    loop each of 6 controls, independently, short visibility wait
        LP->>BR: visibilityOfElementLocated(locator)
        BR-->>LP: visible / timeout to false
    end
    LP-->>ST: list of missing control names (empty = pass)
    ST->>ST: assertTrue(missing.isEmpty()) with names in the message

    Note over ST,BR: And the placeholders - FR-001
    ST->>LP: getUsernamePlaceholder() / getPasswordPlaceholder()
    LP->>BR: read placeholder DOM attribute
    BR-->>LP: attribute values
    ST->>ST: assertEquals("Username") / assertEquals("Password")

    RUN->>HK: @After
    HK->>DRV: peekDriver() - screenshot attached only if failed
    HK->>DRV: quitDriver()
    DRV->>BR: quit + ThreadLocal.remove()
```

## Technology Choices

`pom.xml` and the full `src/` tree already exist and build/run successfully
(`mvn clean install -DskipTests` → BUILD SUCCESS; `mvn test` → all tests passing per
`artifacts/verification-report.md`). The table below documents the **confirmed, as-built**
stack, not a Step 5 recommendation.

| Decision | Choice | Rationale | Trade-offs |
| --- | --- | --- | --- |
| `AD-001` Browser automation + specification stack | Selenium WebDriver 4.27.0 + Cucumber-JVM 7.20.1 (`cucumber-java`/`cucumber-junit`) + JUnit 4.13.2, built with Maven + Surefire 3.5.2 | Selenium is the only way to assert *rendered visibility* of DOM controls as `AC-001` requires; Cucumber keeps `AC-001` expressible almost verbatim as a Gherkin scenario, preserving requirement-to-test traceability. | Selenium is slower and more environment-sensitive than API-level checks, but `FR-001` genuinely needs a real renderer. Cucumber adds a glue-maintenance layer; step-text drift can silently unbind a step. |
| `AD-002` Design pattern | Page Object Model with an abstract `BasePage`; zero Selenium calls in step definitions (confirmed: no `org.openqa.selenium` import in `LoginSteps.java`) | Confines all `FR-001` DOM/locator knowledge to `LoginPage`; a demo-site markup change is a one-file fix. Matches `.claude/CLAUDE.md`'s "Which file to extend" convention. | Indirection; risk of page classes accumulating unrelated readers as later stories are added. |
| `AD-003` Synchronization | Explicit waits only (`WebDriverWait` in `BasePage`); no implicit wait configured anywhere (confirmed: no `implicitlyWait` call in the codebase) | Deterministic, and makes a "not displayed" result cost exactly its own timeout instead of an invisible global one — essential for `FR-001`'s per-control checks. | Every new locator must choose a timeout deliberately; no global safety net. |
| `AD-004` Configuration | `ConfigReader` singleton over `config.properties` with `-D` → env → file precedence; HTTPS fail-closed guard on `base.url`, with a documented `allow.insecure.base.url` opt-out | One mechanism covers local runs and CI secret injection with no code change; centralizes the HTTPS guard mandated by `.claude/CLAUDE.md` at the single point where `base.url` is read; unit-tested by `ConfigReaderTest` (7/7 passing). | Global singleton state requires explicit save/restore in any unit test that mutates system properties (done in `ConfigReaderTest`). The HTTPS guard is implemented as a convention, not as proof of an approved `NFR-002` (see Open Questions). |
| `AD-005` Driver lifecycle | `DriverManager` with `ThreadLocal<WebDriver>`, created/torn down per scenario by `Hooks` | Thread-safe by construction, preparing for parallel execution later without a redesign; per-scenario isolation means no leftover form state can hide a defect. | Parallel execution is not automatically exercised by the JUnit 4 + `cucumber-junit` runner (see Scalability); per-scenario browser launch dominates runtime. |
| `AD-006` Failure reporting strategy | `LoginPage.findMissingLoginControls()` evaluates all six `FR-001` controls independently per run; collects missing-control names into one assertion rather than short-circuiting | Makes an `FR-001` failure diagnosable without a re-run — the message names exactly which control is absent. | Worst case (all controls missing) costs the sum of each control's own short timeout rather than one timeout. |
| `AD-007` Reporting and diagnostics | Cucumber `pretty`/`summary` console + HTML/JSON/JUnit-XML reports (`target/cucumber-reports/`); `Hooks` attaches a failure screenshot | JSON/XML are machine-readable for the Verify agent (Step 7, already consumed in `artifacts/verification-report.md`); the screenshot plus the missing-control list makes an `FR-001` failure diagnosable without a re-run. | Reports are build-local artifacts; no history or trend retention. |
| Driver binaries | WebDriverManager 5.9.2 | Resolves and caches matching driver binaries automatically; no committed binaries, no manual PATH setup. | Needs network access on a cold cache; auto-resolution can surprise after a browser auto-update. |
| Logging | SLF4J API + `slf4j-simple` binding | Minimal console diagnostics in `DriverManager`, `Hooks`, `ConfigReader`. | A simple binding offers no file appenders, routing, or per-package log levels; acceptable for a demo-scale suite. |
| Test-only dependency | `system-rules` 1.19.0 (`EnvironmentVariables` JUnit `@Rule`) | JUnit 4 has no supported API to set an environment variable for the running JVM; `ConfigReaderTest` needs this to deterministically prove env-over-file precedence. Requires Surefire `--add-opens` flags (configured in `pom.xml`). | An extra test-scoped dependency and a JVM `--add-opens` flag not in the original stack list; justified and confined to one test class. |
| Build | Maven + Surefire, JDK 11 target (`maven.compiler.release=11`) | Matches `.claude/CLAUDE.md`'s stated setup (`mvn clean install -DskipTests`, `mvn test`); Surefire scoped to `**/TestRunner.java` and `**/*Test.java` only, per convention. | JDK 11 forgoes newer language features. |

## SDLC Pipeline Components

| Type | Name | Purpose |
| --- | --- | --- |
| Agent | `.claude/agents/requirements.agent.md` (Step 1) | Produced the approved `artifacts/requirements1.md` (commit `877552a`; relocated FR-001/AC-001 verbatim from the superseded single-file `artifacts/requirements.md`, commit `172ef30`) that drives this document. |
| Agent | `.claude/agents/architect.agent.md` (Step 2) | Owns this document; thin invoker that delegates to `design-architecture`. |
| Agent | `.claude/agents/design-review.agent.md` (Step 3) | Next gate; reviews this document and raises `DR-###` findings. |
| Agent | `.claude/agents/planner.agent.md` (Step 4) | Confirms `impl-plan.md` against this document; the existing `TASK-001`–`TASK-015` plan already covers the implemented code — see [Assumptions and Constraints](#assumptions-and-constraints). |
| Agent | `.claude/agents/implementation.agent.md` (Step 5) | Already executed `TASK-001`–`TASK-012`; `src/` exists and is implemented. |
| Agent | `.claude/agents/review.agent.md` (Step 6) | Already executed (`TASK-013`); 0 Blocker/0 Major findings against `.claude/rules/code-quality.md` and `tests.md`. |
| Agent | `.claude/agents/verify.agent.md` (Step 7) | Already executed (`TASK-014`); `artifacts/verification-report.md` records a **Pass** verdict. |
| Agent | `.claude/agents/pr.agent.md` (Step 8) | Prior run opened a PR and wrote `artifacts/CHANGELOG.md`; this pipeline restart re-runs Steps 1–2 against the live PRD before any new PR is opened. |
| Skill | `design-architecture` | Owns this document's workflow and exact structure (source of truth for Step 2). |
| Skill | `sdlc-traceability` | `FR-###` / `NFR-###` / `AD-###` / `DR-###` / `TASK-###` ID conventions and the chain enforced throughout this document; `AD-001`–`AD-007` are reused (not renumbered) from the prior architecture run because the existing code's Javadoc already cites them. |
| Skill | `write-requirements`, `read-user-story` | Upstream (Step 1) inputs. |
| Skill | `design-review`, `plan-implementation`, `implement-task`, `code-review`, `verify-implementation`, `create-pr` | Downstream steps 3-8. |
| Rule | `.claude/rules/sdlc-artifacts.md` | Auto-applied to `artifacts/**/*.md`: stable IDs, Mermaid diagrams, `Not Found` over invention, confirmed-vs-assumed separation. Governs this file. |
| Rule | `.claude/rules/code-quality.md` | Auto-applied to `**/*.java` / `**/*.feature`: OWASP-safe, DRY, scope discipline; explicit HTTPS/masking/generic-error guidance for the login use case. |
| Rule | `.claude/rules/tests.md` | Auto-applied to test sources: coverage from acceptance criteria, requirement IDs in test names/comments, determinism. |
| Command | pipeline entry point (`/orchestrator.prompt`) | Drives the 8 steps and the human review gate per step. |
| State | `artifacts/ORCHESTRATION_LOG.md` | Per-step status, artifact, timestamps, and notes; records this fresh Step 1/Step 2 rerun. |

## Security Considerations

The framework holds no end-user data and exposes no attack surface of its own; its
security posture concerns **credential handling, transport, and target confinement**
— all already implemented and confirmed by direct code inspection.

- **Transport.** The HTTPS fail-closed guard in `ConfigReader.getBaseUrl()` is
  **preventive**: it rejects a non-`https` `base.url` before the browser ever
  navigates, with a documented, logged opt-out (`allow.insecure.base.url=true`) for a
  local non-TLS sandbox only. Unit-tested by `ConfigReaderTest` (rejects `http://`,
  honours the opt-out only when explicitly set, fails closed on a malformed/scheme-less
  URL). This is a project convention, not a defined, approved `NFR-002` — see
  [Open Questions](#open-questions).
- **Credentials.** `FR-001`/`@TS_LOG_001` needs **no** credentials at all (confirmed:
  `LoginSteps.java` resolves only `base.url` through `ConfigReader`); any future
  login-credential handling (AC2/AC3, explicitly out of scope) must be resolved through
  `ConfigReader`'s `-D` → env → file precedence, never hard-coded or logged, per
  `.claude/rules/code-quality.md`.
- **Secret hygiene.** No secret is logged at any layer (confirmed by inspection of
  `ConfigReader`, `DriverManager`, `Hooks` log statements — only non-secret values like
  browser name and scenario name are logged). The `-D` → env → file precedence means CI
  can inject secrets with no code or file change.
- **Authentication/authorization of the framework itself.** Not applicable — the
  framework is a client; OrangeHRM owns authentication. Login-flow authentication
  behavior (AC2/AC3) is explicitly out of `FR-001`'s scope and not implemented.
- **Input validation.** All inputs are build-time configuration, not untrusted user
  input. `ConfigReader` fails closed on a missing key (confirmed by
  `ConfigReaderTest.resolve_failsClosedOnMissingKey`) and treats a malformed or
  scheme-less URL as a guard failure (confirmed by
  `getBaseUrl_failsClosedOnMalformedUrl`).
- **Blast radius.** The target is a public demo instance and all `FR-001` interactions
  are read-only (navigate + read attributes), so a failing run cannot corrupt state.

## Reliability and Observability

- **Failure handling.** `BasePage.isVisible()` catches `TimeoutException` and returns
  `false`, making "not displayed" a reportable `FR-001` outcome instead of an
  exception. `DriverManager.createDriver()` quits a browser it started but had not yet
  registered if configuration fails partway, preventing orphaned processes.
  `Hooks.tearDown` wraps screenshot capture in its own `try/catch` and quits the driver
  in a `finally`, so neither a crashed session nor a screenshot failure can mask the
  original scenario failure or leak a browser.
- **Isolation.** Hooks run per scenario, not per suite: every scenario gets a fresh
  browser session, so no leftover form state can hide a defect. `@TS_LOG_001` is
  consequently order-independent.
- **Retries.** No retry/rerun mechanism — deliberate for determinism
  (`.claude/rules/tests.md`): a flaky `FR-001` failure stays visible rather than being
  retried away.
- **Timeouts.** Explicit wait and page-load timeout come from `config.properties`
  (`explicit.wait=10`, `page.load.timeout=30`); each of the six `FR-001` control checks
  uses its own short (3-second) visibility wait, valid because `open()` already
  confirmed the page loaded.
- **Observability.** SLF4J console logging of scenario start/finish/status and browser
  init; Cucumber `pretty`/`summary` console output; HTML, JSON, and JUnit-XML reports
  under `target/cucumber-reports/`; PNG screenshots attached to the scenario on
  failure. An `FR-001` failure message carries the exact missing control names, so
  triage needs no re-run (confirmed during Step 5 by a deliberate-break test, per
  `artifacts/impl-plan.md` `TASK-007`/`TASK-010` validation notes).
- **Gap.** No log file, no aggregation, no run-history retention. There is no
  "production" to monitor — the framework is run on demand.

## Scalability and Performance

- **`FR-001` happy path is fast.** All six controls are already visible when the group
  runs (`open()` gated on the Username field), so each check resolves on its first
  poll — confirmed by `artifacts/verification-report.md`'s passing run.
- **Worst case is bounded and sequential.** Each control check uses an independent
  short (3-second) visibility wait, so an all-controls-missing failure is bounded by
  the sum of those timeouts — the accepted price of naming *every* missing control
  instead of short-circuiting.
- **Primary bottleneck** is browser startup plus real network latency to the external
  demo site, both dominated by per-scenario session creation in `Hooks`, accepted in
  exchange for isolation.
- **Parallelism is prepared but not enabled.** `DriverManager`'s
  `ThreadLocal<WebDriver>` design is thread-safe, but the JUnit 4
  `@RunWith(Cucumber.class)` runner does not support parallel scenarios without
  migrating to `cucumber-junit-platform-engine` (JUnit 5) or a forked Surefire —
  **out of scope for `FR-001`**, noted so no downstream agent assumes parallel
  execution works out of the box.
- **Suite scale.** One scenario today (`@TS_LOG_001`), 8 total test cases (7
  `ConfigReaderTest` unit tests + 1 Cucumber scenario of 4 steps); growth is linear.
  The architecture scales by adding scenarios and Page Objects, not by restructuring
  layers.

## Deployment

There is nothing to deploy — the framework is a **build-and-run test artifact**, and
the system under test is an externally operated site.

- **Build:** `mvn clean install -DskipTests` (JDK 11+, Maven), per `.claude/CLAUDE.md`
  — confirmed working (`mvn -o compile` succeeds against the existing `pom.xml`).
- **Run:** `mvn test` from the repository root; single-scenario run via
  `-Dcucumber.filter.tags="@TS_LOG_001"`. Runtime overrides:
  `-Dbrowser=firefox -Dheadless=true`, `-Dvalid.username=... -Dvalid.password=...`.
- **Prerequisites:** a local browser matching `browser`, and network access to both the
  demo site and the WebDriverManager driver cache on a cold start.
- **Outputs:** Cucumber HTML/JSON/JUnit-XML reports under `target/cucumber-reports/`
  plus embedded failure screenshots — already produced by the prior verification run.
- **CI/CD:** **Not Found.** `.github/` on this branch is entirely untracked/git-ignored
  (`git ls-files .github` returns nothing; `git status --ignored` shows `.github/` as
  ignored) and contains only `modernize/java-upgrade` tool-use scaffolding on disk,
  with no `workflows/` directory. No committed CI workflow exists by any measure.
  `headless=true` and `-D`/env secret injection already make the design CI-ready;
  adding a workflow remains a small, self-contained follow-on change, not fixed in this
  document. Consistent with the prior run's accepted operating model
  (`artifacts/design-review.md` `DR-004`).

## Assumptions and Constraints

**Confirmed constraints (verified directly against the repository):**

- No application source under test lives here; the target is the live, externally
  hosted `https://opensource-demo.orangehrmlive.com` instance named in `AC-001`.
- `pom.xml` and the full `src/test/java` / `src/test/resources` tree already exist on
  this branch (`test/pipeline-rerun`), implemented by a prior completed pipeline run
  (commits `63ff6ea`..`75079fc`, `TASK-001`–`TASK-012`). `git diff` between the
  verification-report commit (`83fbab3`) and the current `HEAD` shows **no change** to
  `src/` or `pom.xml` — the implementation is unmodified since it was last verified
  passing.
- Step definitions contain no direct Selenium calls; locators and waits live only in
  `pages/*` (confirmed: `LoginSteps.java` imports only `ConfigReader`, `LoginPage`, and
  Cucumber/JUnit APIs).
- No implicit wait anywhere; explicit waits only (confirmed by inspection).
- `FR-001` is verified by exactly one scenario, `@TS_LOG_001`, with its `// FR-001`
  tagged step methods (`LoginSteps.java` lines 33, 40, 46).
- `DashboardPage` and `ResetPasswordPage`, named in `.claude/CLAUDE.md`'s target
  structure as placeholders for future stories, were **not** created — confirmed by
  listing `src/test/java/com/orangehrm/pages` (only `BasePage.java`, `LoginPage.java`).
  This document no longer carries them as diagram/table placeholders, correcting the
  prior (`3749dea`) proposal, which predated the implementation decision to omit them.
- The existing implementation already satisfies `FR-001`/`AC-001` end to end:
  `artifacts/verification-report.md` (commit `83fbab3`) records all 8 test cases
  passing (7 `ConfigReaderTest` + 1 Cucumber scenario, 4 steps), with the Step 6 code
  review (`TASK-013`) finding 0 Blocker/0 Major issues. **No architectural or code
  change is required by this Step 2 rerun** — this document records and confirms the
  as-built design against the current `requirements1.md` (commit `877552a`), which
  relocated `FR-001`/`AC-001` verbatim and unrenumbered from the superseded
  single-file `requirements.md` (commit `172ef30`) and did not change either
  requirement's substance from the prior approved version (commit `3acb3f5` /
  `c018952`), only file naming, its § Out of Scope elaboration, and its § Open
  Questions framing.
- `AD-001`–`AD-007` decision IDs are **reused, not renumbered**, from the prior
  architecture run (`3749dea`), per the `sdlc-traceability` never-renumber rule: the
  existing code's Javadoc already cites these IDs (e.g. `LoginPage.java`,
  `ConfigReader.java`, `DriverManager.java`), so reassigning them would orphan those
  citations.

**Assumptions (not verifiable from the repository alone):**

- The demo site's current DOM structure (class names, element hierarchy for the logo,
  Forgot-password link, and footer) remains stable; it was confirmed once, during the
  prior implementation run's `TASK-002` spike (inspection date 2026-11-24, Chrome 158,
  OrangeHRM OS 5.9 build). This document does not re-run that inspection; a regression
  would surface at the next `mvn test` execution, not in this static review.
- The demo site remains reachable and not rate-limiting; `@TS_LOG_001` cannot pass
  offline, and this framework has no stub or recorded-DOM fallback.

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Third-party demo-site markup change breaks an `FR-001` locator since the last verified run (`83fbab3`) | Medium | High — `@TS_LOG_001` would fail with no product defect | Locators are confined to `LoginPage`, so a fix is one-file; the independent per-control check (`AD-006`) names exactly which control broke. Step 7 (Verify) re-running `mvn test` is the detection mechanism — no change needed here. |
| Demo site unreachable, slow, or rate-limiting | Medium | High — suite cannot run | Page-load and explicit-wait timeouts from `config.properties` fail fast with a clear message; failure screenshot distinguishes "site down" from "control missing". No mitigation for sustained outage (accepted: no stub layer). |
| `NFR-002` is cited by convention (`.claude/CLAUDE.md`, implemented in `ConfigReader`) but not defined in any approved requirement | Confirmed | Medium — a requirement implied by code/config exists with no measurable acceptance criterion, so Step 7 cannot verify it against an approved artifact | Carried forward unresolved from the prior pipeline run's `design-review.md` (`DR-001`) and from `requirements1.md`'s own § Open Questions (commit `877552a`). Accepted as an inherited convention for this rerun; final choice of amending `requirements1.md` remains escalated to the user — see [Open Questions](#open-questions). |
| Browser auto-update outpaces the cached driver binary | Low | Medium | WebDriverManager resolves matching binaries per run; `DriverManager` logs the browser and quits a half-initialized session. |
| Parallelism is designed for (`ThreadLocal`) but not enabled by the chosen runner | Medium | Low-Medium — misleading capacity expectations if assumed active | Documented explicitly in Scalability: the JUnit 4 runner and default Surefire config do not execute scenarios in parallel. |
| `artifacts/impl-plan.md`'s `TASK-013`–`TASK-015` status fields previously read "Not started" even though `artifacts/ORCHESTRATION_LOG.md` already recorded Steps 6/7/8 `✅ Approved` and PR #2 was already open on GitHub | Resolved | Low-Medium (materialized as a fix, not left outstanding) | Flagged by Step 3 (`artifacts/design-review.md` `DR-010`); corrected by the Planner Agent's Step 4 run (commit `bc3e8b7`) to `Status: Done` with commit/evidence citations, independently re-confirmed by Step 3's second pass (2026-12-08). No further action needed. |

## Open Questions

- **Is `NFR-002` (HTTPS transport) a real, approved non-functional requirement, or
  only a project convention?** `.claude/CLAUDE.md` describes an HTTPS fail-closed
  guard and labels it `NFR-002`; `ConfigReader` already implements and
  `ConfigReaderTest` already unit-tests it. But `artifacts/requirements1.md` (commit
  `877552a`) mentions `NFR-002` only in § Out of Scope and § Open Questions as an
  explicitly unresolved, non-blocking item carried forward from the prior pipeline
  run — there is no `NFR-002` statement, measurable target, or acceptance criterion in
  any approved artifact, and no `NFR-001` exists. This document adopts the guard as an
  already-implemented design convention (`AD-004`) but does not treat `FR-001` as
  depending on it, and cannot itself define or approve `NFR-002`. **Escalated to the
  user, same disposition as the prior pipeline run:** either (a) a future Step 1
  revision adds a measurable `NFR-002` statement to `requirements1.md`, or (b) the
  convention is formally confirmed as intentionally out of scope of the requirements
  artifact. Non-blocking for `FR-001`/`AC-001`, which need no HTTPS-specific
  verification of their own. **Ruled by Step 3** (`artifacts/design-review.md`
  `DR-001`): unchanged from the prior pipeline run's disposition — option (b) is
  adopted as the working position so planning is not blocked; the final choice
  between (a) and (b) remains the user's.
- **Should the existing `artifacts/design-review.md` and `artifacts/impl-plan.md` be
  treated as current, or regenerated against this rerun?** Both were written during
  the prior pipeline run against the then-current architecture (commit `a0ce9f4`
  design review; `impl-plan.md` task list `TASK-001`–`TASK-015`). Since this Step 2
  rerun's architectural conclusion is "no change needed — existing code already
  satisfies `FR-001`/`AC-001`," and no `AD-###` or component changed, the existing
  `design-review.md` and `impl-plan.md` content remains materially accurate. This is
  **not** the same situation as the prior rerun's `DR-002` (where `impl-plan.md`
  referenced nonexistent code) — here the code genuinely exists and matches both
  documents. **Ruled by Step 3** (`artifacts/design-review.md` `DR-011`, `DR-010`):
  confirmed explicitly rather than assumed. `git diff 3749dea bac294f` shows this
  document's substance is unchanged from the version the prior `design-review.md`
  already reviewed, so `design-review.md` was **updated in place** — Review Inputs
  re-pointed at the current commits, and two findings (`DR-003`, `DR-005`) marked
  `Resolved` now that Step 5 is complete and the stale citation they described was
  already removed from `requirements.md`. Separately, Step 3 independently found
  (not flagged here originally) that `impl-plan.md`'s `TASK-013`–`TASK-015` status
  fields still read "Not started" despite `ORCHESTRATION_LOG.md` recording those
  steps `✅ Approved` and PR #2 already open on GitHub (`DR-010`) — flagged for the
  Planner Agent/orchestrator to correct before Step 4 proceeds on those statuses.
  **Both now resolved, independently re-confirmed by Step 3's second pass
  (2026-12-08):** the Planner Agent's Step 4 run (commit `bc3e8b7`) corrected
  `impl-plan.md`'s `TASK-013`–`TASK-015` statuses to `Done` (`DR-010` resolved),
  and the PR Agent's Step 8 run (commit `a5af5b0`) reused PR #2 rather than
  opening a duplicate (`DR-012` resolved). Neither required any further
  architecture change; both are confirmed closed in `artifacts/design-review.md`.
