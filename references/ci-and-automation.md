# CI and Automation Reference

## Changelog Format

Append to `CHANGELOG.md` at project root (create if absent) using [Keep a Changelog](https://keepachangelog.com) format. Always include ticket ID and PR link.

```markdown
## [Unreleased]

### Added
- PROJ-042: Rate limiting on the public API ([#57](https://github.com/org/repo/pull/57))

### Fixed
- PROJ-039: Login button broken on Safari ([#54](https://github.com/org/repo/pull/54))
```

Group entries under: `Added`, `Changed`, `Fixed`, `Removed`, `Security`.

---

## ADR Index Generator

Run after any ADR is created or its status changes. Overwrites `decisions/INDEX.md`.

```python
#!/usr/bin/env python3
# Run from project root: python3 -c "$(cat this_script)" or add to a Makefile
import os, json, re

adrs = []
decisions_dir = "./decisions"
for fn in sorted(os.listdir(decisions_dir)):
    if not fn.endswith(".md") or fn == "INDEX.md":
        continue
    txt = open(f"{decisions_dir}/{fn}").read()
    m = re.search(r'```json\s*(\{.*?\})\s*```', txt, re.DOTALL)
    if m:
        adrs.append((fn, json.loads(m.group(1))))

lines = ["# ADR Index\n", "_Auto-generated — do not edit manually._\n",
         "| ID | Title | Status | Related Tickets |",
         "|---|---|---|---|"]
for fn, a in adrs:
    tid = a.get("id", fn)
    lines.append(
        f"| [{tid}](./{fn}) | {a.get('title','')} "
        f"| {a.get('status','')} | {', '.join(a.get('related_tickets', []))} |"
    )

open(f"{decisions_dir}/INDEX.md", "w").write("\n".join(lines) + "\n")
print(f"Written {decisions_dir}/INDEX.md ({len(adrs)} ADRs)")
```

---

## CI Quality Gate (`ci/check_tickets.py`)

Copy this file into your repo. Wire it into CI as a step that runs on every PR.

```python
#!/usr/bin/env python3
"""
CI quality gate for ticket-manager tickets.
Fails if any 'done' ticket has:
  - incomplete DoD checklist items
  - manual_tests_signed_off not true (when manual testing was required)

IMPORTANT: manual_tests_signed_off is a human-only field.
Claude Code must never set it to true. This script enforces that gate.
"""
import os, json, re, sys

TASKS_DIR = "./tasks"
failures = []

for fn in sorted(os.listdir(TASKS_DIR)):
    if not fn.endswith(".md") or fn == "summary.md":
        continue
    path = f"{TASKS_DIR}/{fn}"
    txt = open(path).read()
    m = re.search(r'```json\s*(\{.*?\})\s*```', txt, re.DOTALL)
    if not m:
        continue
    try:
        d = json.loads(m.group(1))
    except json.JSONDecodeError as e:
        failures.append(f"{fn}: invalid JSON frontmatter — {e}")
        continue

    if d.get("status") != "done":
        continue

    tid = d.get("id", fn)
    dod = d.get("dod_checklist", {})

    # Manual sign-off check (human-only gate)
    if d.get("manual_test"):
        signed_off = dod.get("manual_tests_signed_off")
        if signed_off is not True:
            failures.append(
                f"{tid}: status=done but manual_tests_signed_off={signed_off!r} "
                f"(required role: {d.get('sign_off_role', 'unspecified')})"
            )

    # Full DoD check
    for field, val in dod.items():
        if field == "manual_tests_signed_off":
            continue  # handled above
        if val is False:
            failures.append(f"{tid}: status=done but dod_checklist.{field} is false")

if failures:
    print("❌ CI FAIL — ticket DoD violations:\n")
    for f in failures:
        print(f"  {f}")
    sys.exit(1)

checked = len([f for f in os.listdir(TASKS_DIR)
               if f.endswith(".md") and f != "summary.md"])
print(f"✅ CI PASS — {checked} ticket file(s) checked")
```

### Wiring into CI

**GitHub Actions:**
```yaml
- name: Check ticket DoD
  run: python3 ci/check_tickets.py
```

**GitLab CI:**
```yaml
check-tickets:
  script: python3 ci/check_tickets.py
```

**Pre-merge hook (local):**
```bash
# .git/hooks/pre-push
python3 ci/check_tickets.py || exit 1
```

---

## Manual Test Register Query

Find all tickets needing manual sign-off that aren't yet signed:

```python
#!/usr/bin/env python3
import os, json, re

for fn in sorted(os.listdir("./tasks")):
    if not fn.endswith(".md") or fn == "summary.md":
        continue
    txt = open(f"./tasks/{fn}").read()
    m = re.search(r'```json\s*(\{.*?\})\s*```', txt, re.DOTALL)
    if not m:
        continue
    d = json.loads(m.group(1))
    if d.get("manual_test") and not d.get("signed_off_by"):
        print(f"{d['id']:12} | {d.get('status','?'):12} | "
              f"role: {d.get('sign_off_role','?'):10} | {d.get('title','')[:50]}")
```
