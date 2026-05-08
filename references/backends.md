# Backend Commands Reference

## GitHub CLI (`gh`)

### Prerequisites
```bash
gh auth login          # one-time setup
gh auth status         # verify
```

### Create issue
```bash
# Write body to temp file first (avoids shell quoting issues)
cat > /tmp/issue-body.md << 'EOF'
<ticket body here>
EOF

gh issue create \
  --title "PROJ-NNN: <title>" \
  --body-file /tmp/issue-body.md \
  --label "story" \
  --assignee "@me"

# Capture the issue number from output (e.g. "https://github.com/org/repo/issues/42")
ISSUE_NUM=42
# Then create local mirror:
cp /tmp/issue-body.md ./tasks/GH-${ISSUE_NUM}.md
```

### Update issue status (via label)
```bash
gh issue edit 42 --add-label "in-progress" --remove-label "todo"
gh issue close 42 --comment "Completed in PR #57"
```

### List open issues
```bash
gh issue list --label "story" --state open
```

### Add a comment
```bash
gh issue comment 42 --body "Blocked by GH-38 — waiting on auth middleware"
```

---

## GitHub REST API

### Environment variables required
```bash
export GITHUB_TOKEN=ghp_xxxx
export GITHUB_REPO=org/repo-name   # e.g. acme/backend-api
```

### Create issue
```bash
curl -s -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$GITHUB_REPO/issues \
  -d "{
    \"title\": \"PROJ-NNN: <title>\",
    \"body\": $(jq -Rs . < /tmp/issue-body.md),
    \"labels\": [\"story\"]
  }" | jq '.number'
```

### Update issue
```bash
ISSUE_NUM=42
curl -s -X PATCH \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$GITHUB_REPO/issues/$ISSUE_NUM \
  -d '{"state": "closed"}'
```

---

## Jira CLI (`jira`)

Install: https://github.com/ankitpokhrel/jira-cli

### Prerequisites
```bash
jira init    # one-time: sets JIRA_BASE_URL, auth
jira me      # verify
```

### Create issue
```bash
jira issue create \
  --project PROJ \
  --type Story \
  --summary "NNN: <title>" \
  --body-from-file /tmp/issue-body.md \
  --priority Medium

# Output includes issue key, e.g. PROJ-42
# Create local mirror:
cp /tmp/issue-body.md ./tasks/PROJ-42.md
```

### Transition issue
```bash
jira issue move PROJ-42 "In Progress"
jira issue move PROJ-42 "Done"
```

### List issues
```bash
jira issue list --project PROJ --status "In Progress"
```

### Add comment
```bash
jira issue comment add PROJ-42 --body "Blocked pending design sign-off"
```

---

## Jira REST API

### Environment variables required
```bash
export JIRA_BASE_URL=https://yourorg.atlassian.net
export JIRA_USER=you@example.com
export JIRA_API_TOKEN=xxxx          # from id.atlassian.com/manage-profile/security
export JIRA_PROJECT_KEY=PROJ
```

### Create issue
```bash
BODY=$(jq -Rs . < /tmp/issue-body.md)

curl -s -X POST \
  -u "$JIRA_USER:$JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  "$JIRA_BASE_URL/rest/api/3/issue" \
  -d "{
    \"fields\": {
      \"project\": { \"key\": \"$JIRA_PROJECT_KEY\" },
      \"summary\": \"NNN: <title>\",
      \"description\": {
        \"type\": \"doc\",
        \"version\": 1,
        \"content\": [{ \"type\": \"paragraph\", \"content\": [{ \"type\": \"text\", \"text\": $BODY }] }]
      },
      \"issuetype\": { \"name\": \"Story\" }
    }
  }" | jq '.key'
```

### Transition issue (get transition IDs first)
```bash
# Get available transitions
curl -s -u "$JIRA_USER:$JIRA_API_TOKEN" \
  "$JIRA_BASE_URL/rest/api/3/issue/PROJ-42/transitions" | jq '.transitions[] | {id, name}'

# Apply transition (replace 31 with correct ID for "In Progress")
curl -s -X POST \
  -u "$JIRA_USER:$JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  "$JIRA_BASE_URL/rest/api/3/issue/PROJ-42/transitions" \
  -d '{"transition": {"id": "31"}}'
```

---

## Local Markdown Fallback

When no remote backend is available, all state lives in `./tasks/`.

### Issue ID convention
Use `PROJ-NNN` where `PROJ` is a 2–5 letter prefix derived from the repo/project name, and `NNN` is a zero-padded incrementing number. Determine the next number by checking existing files:

```bash
ls ./tasks/*.md | grep -oP '\d+' | sort -n | tail -1
```

### No additional CLI commands needed.
All operations are file read/write on `./tasks/<id>.md` and `./tasks/summary.md`.
