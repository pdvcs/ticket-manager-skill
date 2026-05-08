# ticket-manager skill

A Claude Code skill that provides structured ticket and issue management for software projects. Keeps planning, tracking, and architecture decisions consistent and co-located with your code.

## What it does

When you ask Claude to plan work, create a ticket, track progress, or break down a feature, this skill activates and:

- Creates and maintains ticket files under `engineering/tasks/`
- Keeps a single-page project summary at `engineering/tasks/summary.md`
- Produces planning documents under `engineering/plans/` for complex work
- Records irreversible design choices as ADRs under `engineering/decisions/`
- Enforces a Definition of Done checklist on every ticket, with human-only sign-off for manual testing

Works with **Jira**, **GitHub Issues**, or **local markdown files** — auto-detected in that order.

## Trigger phrases

The skill activates on phrases like:

> "let's plan", "create a task for", "add a ticket", "track this work", "what's the plan", "break this into stories", "add this to the backlog", "what needs doing"

It also triggers automatically when starting any non-trivial feature or bug fix — tickets are always created *before* code is written.

## Project layout

```
<project-root>/
└── engineering/
    ├── tasks/
    │   ├── summary.md        ← always exists; single source of truth
    │   └── PROJ-001.md       ← one file per ticket
    ├── plans/
    │   └── <topic>.md        ← created when a ticket needs upfront design
    └── decisions/
        └── ADR-001-<slug>.md ← architecture decision records
```

## Ticket types and sizing

| Type | When to use |
|---|---|
| Epic | Large body of work; belongs to exactly one wave |
| Story | User-facing deliverable completable within one wave |
| Task | Technical work with no direct user value |
| Bug | Defect with observed vs expected behaviour |

Sizes run `VS` → `S` → `M` → `L` → `XL` → `XXL`. An `XXL` ticket must be broken down before work starts.

## Waves

A **wave** is a named delivery group (Wave 1, Wave 2, …) used to organise tickets in `summary.md`. Every ticket has a `wave` field. An Epic belongs to exactly one wave — if it slips, the wave number is updated rather than assigning the Epic to two waves.

## Definition of Done

Every ticket carries a `dod_checklist` in its JSON frontmatter. A ticket cannot move to `done` until all applicable items are `true`:

| Field | Set by |
|---|---|
| `acceptance_criteria_met` | Claude Code |
| `automated_tests_pass` | Claude Code |
| `manual_tests_signed_off` | **Human only** |
| `pr_reviewed_and_merged` | Claude Code |
| `changelog_updated` | Claude Code |
| `summary_updated` | Claude Code |

Claude Code will never set `manual_tests_signed_off` to `true` — that field requires explicit human sign-off.

## File structure

```
ticket-manager-skill/
├── SKILL.md                          ← main skill instructions (loaded on trigger)
└── references/
    ├── templates.md                  ← copy-paste ticket, plan, and ADR templates
    ├── backends.md                   ← Jira and GitHub API/CLI command reference
    ├── ci-and-automation.md          ← changelog format, ADR index script, CI gate
    └── ticket-manager-tutorial.md   ← how this skill was built (meta)
```

## Installation

Copy or symlink this directory into your Claude Code skills path, or add it to your project's `.claude/skills/` directory. The skill is picked up automatically from the `SKILL.md` frontmatter.
