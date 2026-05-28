# Jira Agent Workflow Rules

## Draft-First Principle

All ticket content MUST go through a local draft stage before being pushed to Jira. Never push to Jira unless the user explicitly requests it.

## Local Drafts Folder

- Save all drafts to `/Users/yuliialiubchyk/work_projects/jira-drafts/`
- File naming: `{issue-key}.md` for existing tickets (e.g., `OT-12345.md`). For new tickets: `draft-{short-title}.md`
- When drafting or updating, always write the result to the file AND show it in chat
- Always re-read the file from disk before any operation to pick up manual changes

## Three Distinct Operations

### 1. Draft (create/generate)
Triggered by: "create", "write", "draft", "generate", "prepare"
- Generate the content, save it to the drafts folder FIRST, then show it in chat
- Always save to file before presenting to the user

### 2. Update (modify draft)
Triggered by: "update", "change", "modify", "adjust", "tweak", "rephrase", "rewrite"
- Re-read the current file from the drafts folder first (user may have edited it manually)
- Apply the requested changes, save the updated file, and show the result
- Do NOT push to Jira. "Update" always means "update the local draft"

### 3. Push (send to Jira)
Triggered by: "push", "submit", "send to Jira", "publish", "create in Jira", "push to Jira"
- Re-read the draft file to pick up any manual edits
- Show the final version and ask for confirmation before executing
- Only then use the Jira MCP tool to create or update the issue

## Disambiguation

- "Update TA" → modify the Technical Analysis section in the local draft
- "Push to Jira" / "Submit" → send the current draft to Jira
- If ambiguous, always default to local draft update

## User Review Loop

After every draft or update, end with:
> You can also edit the file directly at `/Users/yuliialiubchyk/work_projects/jira-drafts/{filename}`. Say **push** when ready to send to Jira.

## Pre-Push Checklist

Before pushing, always:
1. Re-read the file from disk
2. Show a summary of what will be created/updated in Jira
3. Wait for explicit "yes" / "push" / "go ahead" confirmation
