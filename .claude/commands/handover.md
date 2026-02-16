---
description: Update HANDOVER.md with session progress and accomplishments
allowed-tools: Read, Edit, AskUserQuestion, Bash(git add:*), Bash(git commit:*), Bash(git push:*)
---

# /handover - Session Handover Update

Update HANDOVER.md with the current session's progress and accomplishments.

## Steps

### 1. Gather Session Information

Ask the user for:
- **Session title** (e.g., "Repository Review & Skill Development")
- **Main accomplishments** (bullet points, e.g., "Created /handover skill", "Moved HANDOVER.md to root")
- **Key learnings** (what was learned about Git/GitHub/Claude Code)
- **Next priorities** (numbered list of what's next)

### 2. Read Current HANDOVER.md

Read the file to understand:
- Current structure and formatting
- Latest session number
- Markdown style (emojis, tables, headers)

### 3. Format New Session Section

Create a new session following the existing pattern:
```markdown
### ✅ SESSION [N] - [Title]
[Date]

[Numbered list of accomplishments with emoji indicators (✅/🔄/⏳)]
- Item with description
- Links to PRs/branches if relevant

[Learnings subsection if applicable]

[Next steps if needed]
```

Use consistent:
- Emojis: ✅ done, 🔄 in progress, ⏳ planned, ❓ unclear
- Headers: `### ✅ SESSION N - Title`
- Tables when showing status comparisons
- Links to GitHub PRs/issues/branches

### 4. Insert New Session at Top

Place the new session section right after the "## Co jsme dělali v tomto sezení" header, before existing sessions.

Preserve all previous sessions below.

### 5. Edit HANDOVER.md

Use Edit tool to insert the new session at the correct location.

### 6. Stage, Commit, and Push

```bash
git add HANDOVER.md
git commit -m "Update HANDOVER.md: [session title]"
git push origin [current-branch]
```

Ask user for confirmation before pushing.

## Important Notes

- Keep the file readable and well-formatted
- Use Czech language for content
- Maintain consistency with existing sessions
- Include links to related PRs/issues when relevant
- Update "Aktuální stav" section at the end with current date and status
