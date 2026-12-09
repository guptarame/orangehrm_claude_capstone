# Requirements

## User Story Reference

**US-AUTH-001 — Login Functionality for OrangeHRM Portal** (Epic: Authentication & Access Management)

As a registered user (Admin/Employee) of the OrangeHRM system, I want to securely
log into the application using my credentials, so that I can access my
designated dashboard and perform role-based HR management tasks.

Target URL: `https://opensource-demo.orangehrmlive.com/web/index.php/auth/login`

## Business Objective

Before any credential-handling behavior (successful login, failed login, or
field validation) can be meaningfully tested, the login page itself must
reliably render every control a user needs to attempt authentication.

## Functional Requirement

### FR-001: Login page displays all required controls

**Statement:** When a user navigates to the OrangeHRM login page
(`.../auth/login`), the system shall display all of the following elements:
the company logo/branding banner; a Username input field with placeholder
text "Username"; a Password input field with placeholder text "Password"; a
"Login" submit button; a "Forgot your password?" link; and a footer
containing the OrangeHRM copyright notice and social links.

**Source:** Confluence page 13271042 ("Login Functionality for OrangeHRM
Portal"), AC1.1
**Priority:** High

## Acceptance Criterion

### AC-001 (FR-001)

**Given** the user navigates to the OrangeHRM login page at
`https://opensource-demo.orangehrmlive.com/web/index.php/auth/login`
**When** the page finishes loading
**Then** the company logo/branding banner, the Username field (placeholder
"Username"), the Password field (placeholder "Password"), the "Login"
button, the "Forgot your password?" link, and the footer (OrangeHRM
copyright and social links) are all visible on the page

## Traceability

| ID | Source | Status |
| --- | --- | --- |
| FR-001 | Confluence page 13271042, AC1.1 | Approved |

## Out of Scope

- **AC1.2 — Password masking:** the password field masking entered
  characters (dots/asterisks) is a distinct, independently testable
  security/UI behavior, not part of the "controls are present" check in
  FR-001.
- **AC2 — Successful login (positive flow):** authentication with a valid
  registered Username/Password (e.g. `Admin` / `admin123`), redirect to
  `.../dashboard/index`, and the loading spinner/indicator shown during the
  authentication request.
- **AC3 — Unsuccessful login (negative flows):** the `"Invalid credentials"`
  error banner for an invalid username and/or incorrect password, and the
  `"Required"` inline validation messages shown under the Username and/or
  Password fields when either is left blank on submit.
- **AC4 — Password recovery link navigation:** clicking "Forgot your
  password?" navigating to `.../auth/requestPasswordResetCode`.
- **Test Scenarios table (TS_LOG_001–TS_LOG_007):** the PRD's enumerated test
  scenarios exercise AC1.2–AC4 above; none of them independently test FR-001
  and are therefore out of scope of this document (they remain inputs for
  the test-design work covered by later pipeline steps).
- **HTTPS/transport security:** the PRD contains no explicit statement of an
  HTTPS or other transport-security requirement. `.claude/CLAUDE.md` and the
  existing code (`ConfigReader.getBaseUrl()`) enforce an HTTPS fail-closed
  guard and label it `NFR-002` by convention, but no `NFR-001`/`NFR-002`
  statement, measurable target, or acceptance criterion is defined in this
  PRD, so no non-functional requirement is approved here. This gap was
  already flagged in the prior pipeline run's `artifacts/architecture.md`
  and `artifacts/design-review.md` as needing user escalation; it remains
  unresolved and is restated under Open Questions below rather than invented
  as an approved NFR.
- **Preconditions (valid account, server/DB availability, modern browser,
  JavaScript enabled):** environmental/setup assumptions stated in the PRD,
  not testable system behaviors, so not expressed as functional
  requirements.

## Open Questions

- **Is an HTTPS/transport-security non-functional requirement in scope for
  this pipeline?** The PRD (Confluence page 13271042) does not state one.
  The existing codebase enforces an HTTPS fail-closed guard by convention
  (`.claude/CLAUDE.md`, `ConfigReader`) under the label `NFR-002`, with no
  `NFR-001` defined. This should be escalated to the user/product owner to
  either (a) add an explicit non-functional requirement to the PRD so it can
  be captured here with a measurable acceptance criterion, or (b) confirm it
  is intentionally out of scope of the requirements artifact and remains a
  code-level convention only.
- No other ambiguity or conflict was found. FR-001 (login-page-controls
  display) was selected as the single, independently testable functional
  requirement under the "one behavior only" rule; AC2–AC4 and the
  TS_LOG_### scenarios in the PRD are explicitly deferred to future FRs
  rather than bundled into FR-001.
- **Convention migration note:** this content was previously published as
  the single-file `artifacts/requirements.md` (commit `172ef30` and
  earlier). On 2026-12-09, following the multi-file requirements convention
  adopted in commit `7d51e5f`, the PRD (Confluence page 13271042, version 2,
  last edited 2026-09-26 — unchanged since the prior run) was re-fetched
  live via the Confluence REST API and independently re-derived. The result
  was identical to the superseded `artifacts/requirements.md`, so FR-001 and
  AC-001 were relocated verbatim into this file (`artifacts/requirements1.md`)
  without renumbering, and the old single-file artifact was removed.
