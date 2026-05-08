# Templates

## JSON Frontmatter — Full Example

Copy this into a new ticket file and fill in each field.

~~~markdown
```json
{
  "id": "PROJ-042",
  "title": "Implement rate limiting on the API",
  "type": "story",
  "status": "todo",
  "wave": 2,
  "size": "M",
  "target_date": null,
  "created": "2025-04-26",
  "updated": "2025-04-26",
  "manual_test": true,
  "manual_test_reason": "Rate limit behaviour varies by client IP; cannot reliably simulate in CI",
  "sign_off_role": "QA",
  "signed_off_by": null,
  "signed_off_date": null,
  "plan": "plans/rate-limiting.md",
  "decisions": ["decisions/ADR-003-rate-limit-strategy.md"],
  "pr_links": [],
  "blocked_by": [],
  "blocks": [],
  "automated_tests": [
    "tests/test_rate_limit.py::test_limit_enforced",
    "tests/test_rate_limit.py::test_limit_resets"
  ],
  "dod_checklist": {
    "acceptance_criteria_met": false,
    "automated_tests_pass": false,
    "manual_tests_signed_off": false,
    "pr_reviewed_and_merged": false,
    "changelog_updated": false,
    "summary_updated": false
  }
}
```
~~~

**Size guide:**

| Size | Meaning | Rough effort |
|---|---|---|
| VS | Very Small | < 2 hours |
| S | Small | ~half a day |
| M | Medium | 1–2 days |
| L | Large | 3–5 days |
| XL | Extra Large | 1–2 weeks; consider splitting |
| XXL | Too Large | Must be broken down before work starts |

---

## Ticket Template (`tasks/<PROJ-NNN>.md`)

```markdown
# <PROJ-NNN>: <Title>

| Field | Value |
|---|---|
| **ID** | <PROJ-NNN> |
| **Type** | Epic / Story / Task / Bug |
| **Status** | ⏳ Todo |
| **Wave** | Wave N — <name> |
| **Created** | YYYY-MM-DD |
| **Updated** | YYYY-MM-DD |
| **Plan** | [plans/<topic>.md](../plans/<topic>.md) _(if applicable)_ |

## Description

_What needs to be done and why. Avoid implementation details here._

## Acceptance Criteria

1. Given <context>, when <action>, then <outcome>.
2. ...

## Automated Tests

_List test files / functions that verify the acceptance criteria above._

- `tests/test_auth.py::test_login_success`
- `tests/test_auth.py::test_login_invalid_password`

> If no automated tests exist yet, write: `NONE — see Manual Testing block below`

## ⚠️ MANUAL_TEST _(remove section if not needed)_

**Reason automation not feasible:** <visual/OAuth/hardware/etc.>

| Step | Action | Expected Result | Tested By | Date |
|---|---|---|---|---|
| 1 | | | | |

**Acceptance sign-off required from:** <QA / Product Owner / etc.>

## Definition of Done

- [ ] Acceptance criteria met
- [ ] Automated tests pass
- [ ] Manual tests signed off _(if required — human sign-off only)_
- [ ] PR reviewed and merged
- [ ] Changelog updated
- [ ] `tasks/summary.md` updated

## Dependencies

- **Blocked by:** <PROJ-NNN> — <title>
- **Blocks:** <PROJ-NNN> — <title>
- **Related:** <PROJ-NNN> — <title>

## Notes

_Design decisions, risks, external links, ADRs, etc._
~~~

---

## `tasks/summary.md` Template

```markdown
# Project Task Summary

> Auto-maintained by Claude Code. Manual edits welcome but will be overwritten on next update.

_Last updated: YYYY-MM-DD_

---

## Waves

### Wave 1 — Foundation
_Goal: <one sentence describing the wave's objective>_
_Target: YYYY-MM-DD_

| ID | Title | Type | Status | Plan | Notes |
|---|---|---|---|---|---|
| PROJ-1 | Example epic | Epic | ⏳ Todo | | |

### Wave 2 — <name>
_Goal: ..._

| ID | Title | Type | Status | Plan | Notes |
|---|---|---|---|---|---|

---

## Backlog (unscheduled)

| ID | Title | Type | Size | Status | Notes |
|---|---|---|---|---|---|

---

## Architecture Decisions

| ADR | Title | Status | Related Tickets |
|---|---|---|---|
| [ADR-001](../decisions/ADR-001-example.md) | Example decision | ✅ Accepted | PROJ-1 |

## Legend

| Symbol | Meaning |
|---|---|
| ✅ | Done / Accepted |
| 🚧 | In Progress / Proposed |
| ⏳ | Todo |
| ⛔ | Blocked |
| ❌ | Cancelled / Superseded |
| ⚠️ | Deprecated |

**Size:** VS (Very Small) · S · M · L · XL · XXL

---

## Manual Testing Tracker

_Tickets with `MANUAL_TEST` blocks that need sign-off:_

| Ticket | Reason | Sign-off Role | Signed Off By | Date |
|---|---|---|---|---|
| PROJ-7 | Visual layout check | QA | | |
```

---

## Plan Document Template (`plans/<topic>.md`)

```markdown
# Plan: <Topic>

| Field | Value |
|---|---|
| **Status** | Draft / Approved / Superseded |
| **Created** | YYYY-MM-DD |
| **Last updated** | YYYY-MM-DD |
| **Related tickets** | PROJ-N, PROJ-M |

## Problem Statement

_What problem does this plan address? Why does a decision need to be made?_

## Options Considered

### Option A — <name>
**Pros:** ...
**Cons:** ...

### Option B — <name>
**Pros:** ...
**Cons:** ...

## Decision

_Which option was chosen and why._

## Implementation Approach

_High-level steps. This is still a plan, not a spec — keep it directional._

1. ...
2. ...

## Open Questions

- [ ] <question> — owner: <name>
- [ ] ...

## References

- [Link to ADR / RFC / external doc]
```

---

## ADR Template (`decisions/ADR-NNN-<slug>.md`)

~~~markdown
```json
{
  "id": "ADR-NNN",
  "title": "<Decision title>",
  "status": "proposed",
  "created": "YYYY-MM-DD",
  "updated": "YYYY-MM-DD",
  "related_tickets": ["PROJ-N"],
  "related_plans": ["plans/<topic>.md"],
  "supersedes": null,
  "superseded_by": null
}
```

# ADR-NNN: <Decision Title>

| Field | Value |
|---|---|
| **Status** | Proposed / Accepted / Deprecated / Superseded |
| **Created** | YYYY-MM-DD |
| **Last updated** | YYYY-MM-DD |
| **Related tickets** | PROJ-N, PROJ-M |
| **Supersedes** | ADR-NNN _(if applicable)_ |
| **Superseded by** | ADR-NNN _(fill in if this ADR is later superseded)_ |

## Context

_What situation or requirement prompted this decision? What forces are at play?_

## Decision

_State the decision clearly in one or two sentences. Start with "We will…"_

## Consequences

### Positive
- ...

### Negative / Trade-offs
- ...

### Neutral
- ...

## Options Considered

### Option A — <n> _(chosen)_
**Pros:** ...
**Cons:** ...

### Option B — <n>
**Pros:** ...
**Cons:** ...

## References

- [Link to RFC / spike / external resource]
- Related plan: [plans/<topic>.md](../plans/<topic>.md)
~~~
