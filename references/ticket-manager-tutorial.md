# How to Create a Claude Code Skill — A Practical Tutorial

_Using the `ticket-manager` skill as a worked example._

---

## What Is a Skill?

A **Claude Code skill** is a markdown file (and optional supporting files) that teaches Claude how to follow a specific, repeatable process. Think of it as a standing operating procedure that Claude reads before tackling a category of task.

Skills solve a real problem: Claude is very capable, but without written process guidance it will improvise differently each time. Skills make behaviour consistent, auditable, and improvable by your team — just like any other checked-in document.

---

## Anatomy of a Skill

```
my-skill/
├── SKILL.md              ← Required. Claude reads this every time the skill triggers.
└── references/           ← Optional. Supplementary files loaded on demand.
    ├── templates.md
    └── backends.md
```

### The three-level loading model

| Level | What | When loaded |
|---|---|---|
| 1 — Metadata | `name` + `description` from SKILL.md frontmatter | Always (tiny, ~100 words) |
| 2 — Skill body | Everything below the frontmatter in SKILL.md | When the skill triggers |
| 3 — References | Files in `references/` | When SKILL.md tells Claude to read them |

This means your SKILL.md can stay lean (ideally under 500 lines) and offload bulky content — API command tables, full templates, example outputs — to reference files.

---

## Step 1 — Define the Skill's Job

Before writing a word, answer four questions:

1. **What should this skill enable Claude to do?**
   _e.g. "Create and maintain structured ticket files and a project task summary."_

2. **When should it trigger?** List the user phrases and contexts that should activate it.
   _e.g. "create a ticket", "plan this work", "add this to the backlog", starting non-trivial coding work._

3. **What is the expected output?** Be specific.
   _e.g. One or more `.md` files in `./tasks/`, an updated `./tasks/summary.md`, optionally a Jira/GitHub issue created via API._

4. **Does it need a fallback path?** Can the skill degrade gracefully when a tool isn't available?
   _e.g. Prefer Jira → GitHub Issues → local markdown._

Write these answers down. They become your `description` field and your skill's opening section.

---

## Step 2 — Write the SKILL.md

### The frontmatter

```yaml
---
name: my-skill
description: >
  One paragraph that covers BOTH what the skill does AND the exact
  circumstances when Claude should use it. Be slightly "pushy" —
  list concrete trigger phrases so Claude doesn't under-trigger.
  Example: "Use this whenever the user says 'create a ticket',
  'plan this work', or starts a non-trivial coding task."
---
```

**The description is the most important part of a skill.** It's the only thing Claude sees before deciding whether to load the rest of the file. If it's vague, the skill won't trigger reliably.

Tips for good descriptions:
- Include _specific_ trigger phrases users will actually type.
- Name the output format ("creates `.md` files in `./tasks/`").
- Mention integrations ("works with Jira, GitHub Issues, or local markdown").
- Be slightly more inclusive than you think you need — under-triggering is the common failure mode.

### The body

Structure the body like a mini runbook:

```markdown
# My Skill

Short one-paragraph summary of what this skill does.

## Quick Reference
A table of "situation → action" pairs. Lets Claude orient in 10 seconds.

## 1. Detection / Setup
How Claude should determine context (which backend? which project?)

## 2. Core Data Structures / Layout
Files Claude will create or modify, with annotated directory trees.

## 3. Workflow: <Main Action>
Step-by-step process. Numbered steps. Code blocks for commands.

## 4. Workflow: <Secondary Action>
...

## 5. Rules / Invariants
Things Claude MUST always or never do. These are your guardrails.

## References
Pointers to files in references/ and when to read them.
```

### Progressive disclosure

If a section would be long — e.g. full API command tables for three different backends — move it to `references/` and link it:

```markdown
## Backend Commands
See `references/backends.md` for full CLI and REST API commands for each backend.
```

Claude will read `backends.md` only when it actually needs those commands, keeping the main skill file scannable.

---

## Step 3 — Write Reference Files

Reference files are plain markdown. No special format required. Good candidates:

- **Templates** — copy-paste-ready file skeletons your skill produces
- **Command tables** — CLI flags, REST API endpoints, environment variables
- **Decision trees** — when to choose option A vs B
- **Examples** — sample outputs so Claude can pattern-match

Always explain in the reference file's opening line what it contains and when to use it, since Claude may load it mid-task without re-reading the skill.

---

## Step 4 — Install the Skill

Skills live in a skills directory that Claude Code has access to. For a user-level skill:

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/my-skill/references

# Copy your files
cp SKILL.md ~/.claude/skills/my-skill/
cp references/*.md ~/.claude/skills/my-skill/references/

# Or use the package/install tooling if your team has it set up:
python -m scripts.package_skill ./my-skill/
# → produces my-skill.skill
# → install via Claude Code's skill manager
```

For a **team/project-level skill**, check the skill into your repo and configure Claude Code to pick it up from there — keeping the skill in version control alongside the code it supports.

---

## Step 5 — Test It

Open a Claude Code session and try your trigger phrases:

```
"Create a ticket to add rate limiting to the API"
"Let's plan the authentication epic"
"Add this bug to the backlog: the login button is broken on Safari"
```

For each test, check:
- Did the skill trigger? (Claude should mention loading it or follow its process visibly.)
- Did it produce the right files/output?
- Did it handle the fallback path (e.g. no Jira CLI installed)?
- Did it update `summary.md` correctly?

If the skill doesn't trigger, the description is the first thing to improve.

---

## Step 6 — Iterate

Common issues and fixes:

| Symptom | Likely cause | Fix |
|---|---|---|
| Skill doesn't trigger | Description too vague | Add more concrete trigger phrases |
| Skill triggers for irrelevant requests | Description too broad | Add negative examples or narrow the scope |
| Claude ignores a rule | Rule buried in prose | Move to a clearly headed `## Rules` section or a table |
| Reference file not read | Not linked clearly from SKILL.md | Add explicit "See `references/x.md` for Y" lines |
| Outputs inconsistent | Template not in skill | Add a `references/templates.md` with a copy-paste skeleton |

For systematic improvement, you can use Claude's skill-creator tooling to run batches of test prompts and measure trigger rate — but for most skills, a few manual test rounds and a conversation with a teammate is enough.

---

## Design Principles (Applied to `ticket-manager`)

Here's how each principle was applied in the skill you just installed:

### Single source of truth
`tasks/summary.md` is the canonical project state. Everything else (ticket files, remote issues) is secondary. This means you can always answer "what's the plan?" with one file, even if Jira is down.

### Explicit invariants
The "Claude Code must" list in §9 makes guardrails unambiguous. Claude doesn't have to infer that it should update the summary — it's a written rule.

### Dual-layer metadata: grep-ability AND machine-readability
Each ticket file opens with a JSON frontmatter block, then has a human-readable `MANUAL_TEST` markdown section. This isn't redundant — it's intentional layering. The JSON block lets scripts and CI query ticket state without parsing markdown tables (`rg '"manual_test": true' ./tasks/` or a two-line Python snippet). The markdown block lets a human engineer read and fill in steps without needing any tooling. Both stay in sync: when sign-off happens, you update the JSON fields *and* the table row. Design for the lowest-common-denominator tool first (ripgrep), then add structured data on top.

### Graceful degradation
Jira → GitHub Issues → local markdown. The skill is useful from day one, before any integrations are set up, and upgrades automatically when they are.

### Plans and ADRs as first-class artifacts
Complex work gets a `plans/` document; significant architectural decisions get an ADR in `decisions/`. The distinction matters: a plan answers "how will we build this feature?" — it's scoped to a body of work and may be superseded when the work is done. An ADR answers "why did we make this architectural choice?" — it's intended to be permanent, referenced years later when someone asks why the system looks the way it does.

Keeping ADRs separate from tasks means the decision log is independently navigable. Future engineers can read `decisions/` linearly to understand how the system's architecture evolved, without wading through closed tickets.

When an ADR supersedes an earlier one, both documents are updated — the old one gets `Superseded by: ADR-NNN`, the new one gets `Supersedes: ADR-NNN`. Nothing is deleted. This gives you a full audit trail.

### Mirrors for remote backends
Even when creating a Jira or GitHub issue, the skill writes a local `./tasks/<id>.md` mirror. This keeps the repo self-contained for anyone without access to the external system (contractors, auditors, open-source contributors).

---

## Possible Extensions

Some things you might add to `ticket-manager` over time:

- **Target dates** — each ticket and wave has an optional `target_date`; no waves, just a directional date the team can set when it matters
- **T-shirt sizing** — VS/S/M/L/XL/XXL is already part of the ticket frontmatter; XL/XXL items must be broken down before work starts
- **PR linking** — Claude Code appends to `pr_links` when it opens a PR; the field is append-only and Claude Code never removes entries
- **Definition of Done** — a `dod_checklist` object lives in each ticket's JSON frontmatter; Claude Code updates booleans as work progresses but can never set `manual_tests_signed_off: true`
- **Changelog generation** — on ticket close, Claude Code appends a [Keep a Changelog](https://keepachangelog.com)-format entry to `CHANGELOG.md` with the ticket ID and PR link
- **ADR index** — after any ADR change, Claude Code regenerates `decisions/INDEX.md` from the JSON frontmatter in each ADR file; no manual maintenance needed
- **CI quality gate** — `ci/check_tickets.py` fails the build if any `"done"` ticket has incomplete DoD items or an unsigned manual test; the human sign-off fields are enforced as human-only
- **Status webhooks** — on ticket close, post to a Slack channel via `curl`

Each extension should be a small addition to SKILL.md or a new reference file — not a rewrite. Keep the core skill lean.

---

## Summary

1. **Answer the four setup questions** before writing anything.
2. **The description is king** — it determines whether the skill triggers.
3. **Structure the body like a runbook** — Quick Reference, numbered workflows, invariants.
4. **Offload bulk to `references/`** — keep SKILL.md under 500 lines.
5. **Test with real trigger phrases** — the skill's value is in consistent behaviour.
6. **Check the skill into version control** — treat it like documentation, because it is.

A good skill turns a pattern Claude does well once into something it does well every time, for every engineer on your team.
