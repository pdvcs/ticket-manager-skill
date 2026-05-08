---
name: ticket-manager
description: >
  Structured issue/ticket management for software projects. Use this skill whenever
  the user asks to plan work, create a task, create a ticket, define an epic or story,
  break down features, track progress, or organise upcoming work into issues.
  Also triggers when starting work on a non-trivial feature or bug — always create
  or update tickets BEFORE writing code. Trigger on phrases like "let's plan",
  "create a task for", "add a ticket", "track this work", "what's the plan",
  "break this into stories", "add this to the backlog", "what needs doing", or
  any time a project's ./engineering/tasks or ./engineering/plans directories are mentioned.
  Works with Jira, GitHub Issues, or falls back to local markdown files.
---

# Ticket Manager Skill

Provides a lightweight, corporate-friendly process for planning and tracking software work.
Supports **Jira**, **GitHub Issues**, and **local markdown** (auto-detected, in that order).

---

## Quick Reference

| Situation | Action |
|---|---|
| Starting new work | Detect backend → create ticket(s) → update `./engineering/tasks/summary.md` |
| Completing a task | Update ticket status + `./engineering/tasks/summary.md` |
| Complex feature | Create `./engineering/plans/<topic>.md` first, reference from ticket |
| Blocked work | Mark `[BLOCKED: reason]` in summary + ticket |
| Non-trivial testing | Add `MANUAL_TEST` block + JSON frontmatter to ticket |
| Significant design decision | Create `./engineering/decisions/ADR-NNN-<slug>.md`, reference from ticket/plan |

---

## 1. Backend Detection

Run these checks in order and stop at the first match:

```bash
# 1. Jira — CLI
jira --version 2>/dev/null && echo "jira-cli"

# 2. Jira — env vars (REST API fallback)
[ -n "$JIRA_BASE_URL" ] && [ -n "$JIRA_API_TOKEN" ] && echo "jira-api"

# 3. GitHub Issues — CLI
gh issue list --limit 1 2>/dev/null && echo "github-cli"

# 4. GitHub Issues — env var (REST API fallback)
[ -n "$GITHUB_TOKEN" ] && git remote get-url origin 2>/dev/null | grep -q github && echo "github-api"

# 5. Local markdown fallback
echo "local"
```

Store the result in `$TICKET_BACKEND` for the rest of the session.
See `references/backends.md` for full API/CLI command details for each backend.

---

## 2. Directory Layout

```
<project-root>/
└── engineering/
    ├── tasks/
    │   ├── summary.md          ← Always exists; single source of truth
    │   └── <issue-id>.md       ← Created for non-trivial issues (always local even if remote backend used)
    ├── plans/
    │   └── <topic>.md          ← Created when planning is needed; referenced from tickets
    └── decisions/
        └── ADR-NNN-<slug>.md   ← Architecture Decision Records; referenced from tickets/plans
```

Create `engineering/tasks/`, `engineering/plans/`, and `engineering/decisions/` if they don't exist.

---

## 3. Ticket Anatomy

Every ticket must contain these sections (use the template in `references/templates.md`):

1. **JSON frontmatter** — Machine-readable metadata block at the top of the file (see §3a)
2. **Header** — ID, title, type (Epic/Story/Task/Bug), status, wave
3. **Description** — What and why, not how
4. **Acceptance Criteria** — Numbered list; each item is verifiable
5. **Automated Tests** — List test file(s)/functions that cover this ticket, or `NONE`
6. **Manual Testing block** — Required if any criteria can't be automated (see §6)
7. **Dependencies** — Links to blocking/blocked-by tickets or plans/decisions
8. **Notes** — Anything else (risks, links)

### §3a. JSON Frontmatter

Every ticket opens with a fenced ` ```json ``` ` block containing machine-readable metadata. See `references/templates.md` for the full field list and a copy-paste example.

**Required fields:** `id`, `title`, `type`, `status`, `wave`, `size`, `created`, `updated`, `manual_test`, `sign_off_role`, `signed_off_by`, `signed_off_date`, `target_date`, `pr_links`, `plan`, `decisions`, `blocked_by`, `blocks`, `automated_tests`, `dod_checklist`

**Key field rules:**
- `type`: `"epic"` `"story"` `"task"` `"bug"` — Epics belong to **one wave only**; update the wave number if scope shifts
- `status`: `"todo"` `"in-progress"` `"blocked"` `"done"` `"cancelled"`
- `size`: `"VS"` `"S"` `"M"` `"L"` `"XL"` `"XXL"` — XXL must be broken down before work starts
- `target_date`: optional ISO date `"YYYY-MM-DD"`; directional, not a hard deadline
- `pr_links`: append-only array; Claude Code appends on PR open, never removes
- `signed_off_by` / `signed_off_date` / `dod_checklist.manual_tests_signed_off`: **human-only fields — Claude Code must never write a non-null/true value to these**
- `automated_tests`: always present; empty array `[]` if none

**Querying (see `references/templates.md` for full scripts):**
```bash
rg '"manual_test": true' ./engineering/tasks/          # tickets needing manual testing
rg '"status": "blocked"' ./engineering/tasks/          # blocked tickets
```
---

## 4. `tasks/summary.md` Structure

```markdown
# Project Task Summary

_Last updated: YYYY-MM-DD_

## Waves

### Wave 1 — <Name>
| ID | Title | Type | Status | Notes |
|---|---|---|---|---|
| PROJ-1 | User auth | Epic | ✅ Done | |
| PROJ-2 | Login page | Story | 🚧 In Progress | |
| PROJ-3 | Password reset | Story | ⛔ Blocked | Waiting on PROJ-1 |

### Wave 2 — <Name>
...

## Architecture Decisions

| ADR | Title | Status | Related Tickets |
|---|---|---|---|
| [ADR-001](../engineering/decisions/ADR-001-jwt-auth.md) | Use JWT for stateless auth | ✅ Accepted | PROJ-1, PROJ-2 |

## Legend
✅ Done | 🚧 In Progress | ⏳ Todo | ⛔ Blocked | ❌ Cancelled
ADR status: ✅ Accepted | 🚧 Proposed | ⚠️ Deprecated | ❌ Superseded
```

**Update rules:**
- Update `engineering/tasks/summary.md` after every significant unit of work (completing a ticket, blocking discovered, wave finished, ADR accepted).
- Never let summary drift more than one work session behind actual state.
- If a plan exists for a ticket, add a `Plan:` link in the Notes column.
- When a new ADR is created, add it to the Architecture Decisions table immediately.

---

## 5. Definition of Done

Every ticket carries a `dod_checklist` object in its JSON frontmatter. Claude Code updates these boolean fields as work progresses. The ticket may only be moved to `"status": "done"` when **all applicable items are `true`**.

| Field | Who sets it | Notes |
|---|---|---|
| `acceptance_criteria_met` | Claude Code | All AC items verifiably satisfied |
| `automated_tests_pass` | Claude Code | CI green or tests run locally without failure |
| `manual_tests_signed_off` | **Human only** | `null` if no manual testing required; `false` until signed off |
| `pr_reviewed_and_merged` | Claude Code | Set `true` after merge confirmed |
| `changelog_updated` | Claude Code | Set `true` after `CHANGELOG.md` entry written |
| `summary_updated` | Claude Code | Set `true` after `engineering/tasks/summary.md` updated |

**Invariant:** `manual_tests_signed_off` must be `null` (not required) or `true` before a ticket can be `"done"`. Claude Code must **never** set `manual_tests_signed_off` to `true`. If it is `false` and all other DoD items are complete, Claude Code must stop, note that human sign-off is still required, and leave the ticket in `"in-progress"`.

### §5a. PR Linking

When Claude Code opens a pull request for a ticket, it must:
1. Append the PR URL to `pr_links` in the ticket's JSON frontmatter
2. Set `dod_checklist.pr_reviewed_and_merged` to `false` (pending)
3. Update it to `true` once the PR is confirmed merged

Claude Code must **never remove** an entry from `pr_links`, even after merge.

---

## 6. Manual Testing Protocol

When automated acceptance criteria are not possible, **both** of the following are required:

1. Set `"manual_test": true` in the JSON frontmatter (with `manual_test_reason`, `sign_off_role`, `signed_off_by`, `signed_off_date`)
2. Add the `MANUAL_TEST` markdown block for human readability and step-by-step instructions

```markdown
## ⚠️ MANUAL_TEST

**Reason automation not feasible:** <e.g. visual layout, third-party OAuth flow, hardware>

| Step | Action | Expected Result | Tested By | Date |
|---|---|---|---|---|
| 1 | <describe action> | <describe outcome> | | |
| 2 | ... | ... | | |

**Acceptance sign-off required from:** <role, e.g. QA, Product Owner>
```

When sign-off is completed, update **both** the markdown table row and the JSON frontmatter fields `signed_off_by`, `signed_off_date`, and `dod_checklist.manual_tests_signed_off`. See `references/templates.md` for the structured query script.

---

## 7. Planning Documents

Create `./engineering/plans/<topic>.md` when a ticket requires significant design decisions, research, or architecture choices before implementation can begin.

Plan document structure:
```markdown
# Plan: <Topic>

_Status: Draft | Approved | Superseded_
_Created: YYYY-MM-DD | Last updated: YYYY-MM-DD_

## Problem Statement
## Options Considered
## Decision
## Implementation Approach
## Open Questions
## References
```

Reference from ticket: `Plan: [engineering/plans/auth-strategy.md](../plans/auth-strategy.md)`

---

## 8. Architecture Decision Records (ADRs)

Create `./engineering/decisions/ADR-NNN-<slug>.md` when a decision is **significant and hard to reverse** — technology choices, cross-cutting architectural patterns, security posture, major data model choices.

**When to write an ADR (not a plan):**
- Decision affects multiple tickets/epics
- Future engineers will wonder "why did they do it this way?"
- Reversing the decision would require substantial rework

**When NOT to write an ADR:** routine implementation details, decisions that can be changed cheaply, anything already captured in a plan's "Decision" section.

**ADR numbering:** `ADR-NNN` where NNN is a zero-padded integer. Check `./engineering/decisions/` for the next number:
```bash
ls ./engineering/decisions/ | grep -oP '\d+' | sort -n | tail -1
```

**ADR statuses:** `Proposed` → `Accepted` → `Deprecated` / `Superseded`

When an ADR supersedes another, update the old one's status and add a `Superseded by:` line.

After creating an ADR:
1. Add it to the `## Architecture Decisions` table in `engineering/tasks/summary.md`
2. Reference it in any related ticket's JSON frontmatter `"decisions"` field
3. Reference it in any related plan's `## References` section

See `references/templates.md` for the full ADR template.

---

## 9. Workflow: Creating Tickets

### Step 1 — Determine scope
- **Epic**: Large body of work targeting a single wave. An Epic belongs to exactly one wave — its planned delivery wave. If it slips, update the wave number; do not assign an Epic to multiple waves.
- **Story**: User-facing deliverable, completable within one wave
- **Task**: Technical work (no direct user value, e.g. "Set up CI pipeline")
- **Bug**: Defect with observed vs expected behaviour

### Step 2 — Check if a plan is needed
Create a plan if any of these are true:
- More than 3 significant unknowns
- Architecture decision with irreversible consequences
- Cross-team dependencies
- Estimated XL or XXL size (see §3a for size definitions)

### Step 3 — Create the ticket

**Local backend:**
```
./engineering/tasks/<PROJ-NNN>.md   (use next available number from summary.md)
```

**GitHub CLI:**
```bash
gh issue create \
  --title "<title>" \
  --body "$(cat /tmp/issue-body.md)" \
  --label "<epic|story|task|bug>" \
  --assignee "@me"
# Capture issue number → create ./engineering/tasks/GH-<number>.md with same content
```

**Jira CLI:**
```bash
jira issue create \
  --project <PROJECT_KEY> \
  --type Story \
  --summary "<title>" \
  --body-from-file /tmp/issue-body.md
# Capture issue key → create ./engineering/tasks/<KEY>.md with same content
```

See `references/backends.md` for REST API equivalents and environment variable setup.

### Step 4 — Update `engineering/tasks/summary.md`
Add the new ticket row immediately. Never create a ticket without updating the summary.

---

## 10. Workflow: Updating Tickets

Update ticket file and `summary.md` when:
- Work starts (⏳ → 🚧)
- Work completes (🚧 → ✅) — add completion date and test file references
- Blocked (any → ⛔) — add blocker reason
- Cancelled (any → ❌) — add reason

For remote backends, mirror status updates via CLI/API (see `references/backends.md`).

---

## 11. Keeping Things Current

Claude Code **must**:
- Check `engineering/tasks/summary.md` at session start if it exists (understand current project state).
- Create or update tickets **before** writing implementation code for any non-trivial work.
- Update `engineering/tasks/summary.md` before ending a work session.
- Never leave a ticket in 🚧 without a note in the task file describing current state.
- Append to `pr_links` and update `dod_checklist` fields when opening or merging a PR.
- Update `CHANGELOG.md` and set `dod_checklist.changelog_updated: true` when closing a ticket.
- Regenerate `engineering/decisions/INDEX.md` whenever an ADR is created or its status changes.

Claude Code **must never**:
- Set `signed_off_by` or `signed_off_date` to any non-null value.
- Set `manual_tests_signed_off` to `true`.
- Remove entries from `pr_links`.
- Mark a ticket `"done"` while any applicable DoD item is `false`.

### Changelog, ADR index, CI gate

Full format examples and ready-to-copy scripts for all three are in `references/ci-and-automation.md`.

**Changelog:** append a [Keep a Changelog](https://keepachangelog.com) entry to `CHANGELOG.md` on every ticket close, grouped under `Added / Changed / Fixed / Removed / Security`, including ticket ID and PR link.

**ADR index:** regenerate `decisions/INDEX.md` from each ADR's JSON frontmatter after any ADR create or status change.

**CI gate (`ci/check_tickets.py`):** fails the build if any `"done"` ticket has incomplete DoD items or `manual_tests_signed_off` is not `true`. Copy from `references/ci-and-automation.md`.