## Summary

Second pull request for the same FR-001 delivery, opened at the user's explicit request alongside the existing PR #2 (which remains open). This PR is built from a new branch (`feature/fr-001-login-controls-v2`, cut from `test/pipeline-rerun`) rather than reusing an existing branch, so it carries the identical, already-verified implementation and artifact set as PR #2.

Delivers FR-001 (login page displays all required controls) with architecture (AD-001–AD-007), Page Object Model, explicit-wait synchronization, configuration management with an HTTPS fail-closed guard, and full unit/integration test coverage (8/8 tests passing, independently re-confirmed live).

## Relationship to PR #2

- **PR #2** (https://github.com/guptarame/orangehrm_claude_capstone/pull/2, `test/pipeline-rerun` → `main`) is **still open** and was intentionally left untouched.
- This PR is an **additional**, parallel PR requested by the user — not a replacement. Both PRs currently propose the same `src/`, `pom.xml`, and `artifacts/` content against `main`; only one should ultimately be merged to avoid applying the same change twice.

## Changes Made

### Core Framework

- `pom.xml` — Maven project bootstrap: Selenium 4.27.0, Cucumber-JVM 7.20.1, JUnit 4.13.2, WebDriverManager 5.9.2, SLF4J 2.0.16, Surefire reporting plugins
- `src/test/java/com/orangehrm/config/ConfigReader.java` — Singleton configuration loader, `-D` → env → properties precedence, HTTPS fail-closed guard (AD-004)
- `src/test/java/com/orangehrm/config/ConfigReaderTest.java` — 7 unit tests (precedence chain, HTTPS guard, insecure opt-out, error cases)
- `src/test/java/com/orangehrm/driver/DriverManager.java` — `ThreadLocal<WebDriver>` lifecycle (Chrome/Firefox/Edge via WebDriverManager), explicit-wait only (AD-005)
- `src/test/java/com/orangehrm/pages/BasePage.java` — Shared explicit-wait helpers, no implicit waits
- `src/test/java/com/orangehrm/pages/LoginPage.java` — Owns all 6 FR-001 control locators; independent per-control evaluation (AD-006)
- `src/test/java/com/orangehrm/hooks/Hooks.java` — Cucumber `@Before`/`@After` lifecycle, failure screenshot capture (AD-005, AD-007)
- `src/test/java/com/orangehrm/runner/TestRunner.java` — JUnit 4 + Cucumber entry point, multi-format reporting
- `src/test/java/com/orangehrm/stepdefinitions/LoginSteps.java` — Gherkin bindings, zero Selenium imports (AD-002)
- `src/test/resources/features/login.feature` — `@TS_LOG_001` scenario verifying all 6 controls + 2 placeholder values
- `src/test/resources/config.properties` — Environment configuration

### Artifact Documentation

- `artifacts/requirements.md` — FR-001/AC-001, re-derived from Confluence PRD id=13271042
- `artifacts/architecture.md` — AD-001–AD-007, as-built record
- `artifacts/design-review.md` — DR-001–DR-012 (0 Critical, 1 High historical/resolved, 5 Medium, 6 Low)
- `artifacts/impl-plan.md` — TASK-001–TASK-015, all Done with evidence
- `artifacts/verification-report.md` — Pass verdict, 8/8 tests
- `artifacts/CHANGELOG.md` — Unreleased section, DR-005 marked Resolved

## Test Evidence

```
mvn -o clean test
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```
7 `ConfigReaderTest` unit tests + 1 `@TS_LOG_001` Cucumber scenario (4 steps), re-confirmed live against `https://opensource-demo.orangehrmlive.com`.

**Requirement coverage:** FR-001 → `@TS_LOG_001` (4/4 steps passing) + 6 locators confirmed by the TASK-002 DOM spike. AC-001 → verified end-to-end (all 6 controls + 2 placeholder values visible after page load).

## Known Limitations

- **DR-001 (open, escalated to user):** NFR-002 (HTTPS transport) has no formal definition in `requirements.md` — implemented/tested in code (AD-004) but not an approved requirement. Decision is the user's.
- **DR-004 (accepted):** No CI workflow; verification is local-only (`mvn test`).
- **Minor (Step 6, accepted):** Test-scoped `system-rules` 1.19.0 dependency is unmaintained upstream since ~2017; no CVE, no production exposure.
- **Nit (Step 6, accepted):** `ConfigReader.resolveOrDefault` is a small single-caller private helper — acceptable as-is.
- **Out-of-scope behaviors:** password masking, successful login flow, error validation, forgot-password navigation — explicitly deferred per `requirements.md` § Out of Scope.
- **Duplicate-PR risk:** this PR and PR #2 currently propose the same change to `main`. Only one should be merged — see Reviewer Checklist.

## Reviewer Checklist

- [ ] Requirements traceability: FR-001 → `@TS_LOG_001` + 6 confirmed locators; every TASK-### traces to commits
- [ ] Test coverage: 8/8 passing (7 unit + 1 integration), re-confirmed live
- [ ] Code quality: POM boundary intact (zero Selenium in `LoginSteps`), no implicit waits, no hardcoded secrets
- [ ] Architecture compliance: AD-001–AD-007 implemented and verified
- [ ] Document quality: all artifacts complete, accurate, internally consistent
- [ ] Known limitations understood (DR-001, DR-004, Minor, Nit)
- [ ] Security: HTTPS guard fails closed without opt-out; no secrets in code, logs, or this PR description
- [ ] Changelog current
- [ ] **Decide which of PR #1, PR #2, and this PR should actually be merged** — do not merge more than one for the same FR-001 change

## Traceability Matrix

| Artifact | ID | Description | Status |
|---|---|---|---|
| requirements.md | FR-001 | Login page displays all required controls | ✅ Approved |
| requirements.md | AC-001 | All 6 controls + 2 placeholders visible after page load | ✅ Approved |
| requirements.md | NFR-002 (DR-001) | HTTPS transport convention | ⏳ Escalated, non-blocking |
| architecture.md | AD-001–AD-007 | Full 4-layer stack with reporting | ✅ Approved |
| design-review.md | DR-001–DR-012 | 12 findings, no unresolved Critical/High | ✅ Approved |
| impl-plan.md | TASK-001–TASK-015 | 15 tasks, all Done | ✅ Completed |
| verification-report.md | Verdict: Pass | 8/8 tests, AC-001 verified end-to-end | ✅ Approved |

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
