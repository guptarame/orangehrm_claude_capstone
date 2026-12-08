---
name: write-requirements
description: "Extract one functional requirement per ingested user story/Confluence source and document each source in its own artifacts/requirementsN.md file (one FR, one acceptance criterion, one traceability row). Used by the Requirements Agent (Step 1)."
---

# Skill: Write Requirements

This skill is loaded by the **Requirements Agent** (Step 1 of the Agentic SDLC Pipeline) to turn one or more ingested user stories into clear, testable functional requirements.

If requirements come from more than one Confluence page or user story, run Steps 1–3 once per source. Each source gets its **own** artifact: `artifacts/requirements1.md`, `artifacts/requirements2.md`, `artifacts/requirements3.md`, … — numbered by ingestion order, one file per source, never merged into a shared file. `FR-###` IDs stay globally unique and sequential across every `artifacts/requirements*.md` file (see Step 2), so every downstream step can still resolve any `FR-###` to exactly one file.

## Step 1 — Read and extract each user story
For each source (a `userstory.md` file, or a Jira/Confluence page):
1. Load the [[read-user-story]] skill to ingest that story.
2. Extract the **primary functional requirement** — the single, core behavior that source is asking for.
3. Extract the **acceptance criteria** explicitly stated in it. Do not infer criteria that are not written down.
4. Identify any explicitly stated constraints (security, compliance, HTTPS, masking, etc.) — capture them as out-of-scope notes if not part of the core FR.

## Step 2 — Distill one functional requirement per source
- Express exactly **one** functional requirement per source, in clear, testable language.
- Assign it the next sequential `FR-###` ID using the [[sdlc-traceability]] convention: glob every existing `artifacts/requirements*.md` file, find the highest `FR-###` across all of them, and use the next number — regardless of which file it will land in. IDs already assigned to earlier sources are never reused or renumbered, even across files.
- The requirement must be independently verifiable — a tester must be able to confirm it passes or fails without interpretation.
- Do not infer additional requirements from a story. If a story implies multiple behaviors, document only the one explicitly asked for and list the rest as out-of-scope for that source.

**Good:** "When a user navigates to the OrangeHRM login page, the system shall display the Username field with placeholder text 'Username'." — one behavior, independently testable, scoped to exactly what the story states.
**Bad:** "The login page should work correctly and let users log in securely."
— vague, untestable without interpretation, and bundles display, authentication, and security into one requirement.

## Step 3 — Write artifacts/requirementsN.md
Determine `N` for this source: count the existing `artifacts/requirements*.md` files and use the next number (re-running a source that already has a file updates that same file instead of creating a new one). Create or update `artifacts/requirementsN.md` using this exact structure:
```markdown
# Requirements

## User Story Reference
<paste or summarise this source's "As a … I want … so that …" statement>

## Business Objective
<one sentence on why this requirement matters>

## Functional Requirement

### FR-###: <requirement title>
**Statement:** <clear, testable requirement statement>
**Source:** <confluence page id/title, or userstory.md>
**Priority:** High | Medium | Low

## Acceptance Criterion

### AC-### (FR-###)
**Given** <precondition>
**When** <action>
**Then** <expected outcome>

## Traceability
| ID | Source | Status |
| --- | --- | --- |
| FR-### | <confluence page id/title, or userstory.md> | Approved |

## Out of Scope
- <anything this source does not ask for>
- <non-functional, integration, security, operational requirements unless explicit>
```
### Rules
| Field | Rule |
| --- | --- |
| File scope | One source per file — never combine two sources' FRs into one `requirementsN.md` |
| FR statement | Must be independently testable; one behavior only |
| Acceptance criteria | Limit to exactly **one** primary criterion that validates this file's FR |
| FR numbering | Always the next unused `FR-###` across *all* `artifacts/requirements*.md` files; never reuse or renumber an existing one |
| Out of scope | List every inferred or implied behavior that is NOT in this source's story |
| Language | Precise and unambiguous — avoid "should", prefer "shall" |

## Step 4 — Review and commit
1. Verify each `artifacts/requirementsN.md` captures its own source's FR accurately and traceably, and that no earlier file's FR/AC entry was altered or renumbered.
2. Confirm each acceptance criterion is directly testable without interpretation.
3. Commit with:
   ```bash
   git add artifacts/requirements*.md
   git commit -m "docs: capture requirements for <user-story-name(s)>

   Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>"
   ```
4. Report the commit result, the full list of `artifacts/requirements*.md` files now present, and any open questions before handing off to the **Architect Agent** (Step 2).
