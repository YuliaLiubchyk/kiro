# Ticket Writing Guidelines

## General Rules
- Three ticket types: **Story**, **Bug**, **Spike**
- If the ticket type is not clearly stated in the conversation, ASK the user which type to create
- Default project: OT (onePlatform TRIPS)
- Default team label: p&a_io_team
- Technical Service Area: TUI Price and Availability (customfield_12288: 31855)

## User Story Template

**Actor rules:**
- Use the consuming system as actor (e.g., "Sales NGS", "Sales NGS AO", "P&A")
- Do NOT use "user" — P&A doesn't know about end user behavior
- Use "P&A" for internal improvements and tech tasks

**Description format:**
```markdown
## User Story

**As a** [consuming system or team]
**I want to** [goal/action]
**So that** [business impact - cost savings, faster delivery, better accuracy, etc.]
```

**Formatting rule:** "As a", "I want to", and "So that" must always be bold in the draft and in ADF output.

## Preconditions
[What must be true before this can be implemented]

## Acceptance criteria
[Clear, checkable statements - focus on WHAT, not HOW]
- [Specific outcome or behavior]
- [Data constraint or filter]
- [What should no longer be needed]

## Technical Analysis
[Repository, affected components, API/DB changes, implementation notes]

## Out of scope (optional)
[What is explicitly NOT part of this ticket]

## Background
[Context, links to related tickets, discussions]
```

**Acceptance criteria rules:**
- Focus on WHAT, not HOW
- No method names, class names, or code references
- No database table/column names
- Keep it understandable by non-developers

**Required Jira fields:**
- Project: OT
- Issue Type: Story
- Epic Link: ask user
- Team: p&a_io_team
- Priority: ask user if not obvious
- Technical Service Area: TUI Price and Availability
- Programme Increment: ask user or keep empty

## Bug Template

**Description format:**
```markdown
## Business Impact
[How this affects users/business/downstream systems]

## Affected Environments
[List all environments where the issue is reproduced]

## Steps to reproduce
1. [Step 1]
2. [Step 2]

## Expected Result
[What should happen]

## Actual Result
[What actually happens]

## Root cause
[Technical explanation if known]

## Reproducible
YES / NO

## Extra info (optional)
[Additional context, logs, traces]
```

**Required Jira fields:**
- Project: OT
- Issue Type: Bug
- Summary: effect of the issue
- Priority: ask user
- Team: p&a_io_team
- Epic Link: ask user
- OT Environment: where the bug was discovered
- Technical Service Area: TUI Price and Availability
- Holiday Products: often AO (Stay) and/or Package

## Spike Template

**Description format:**
```markdown
## User Story

**As a** [consuming system or team]
**I want to** [what needs to be investigated or answered]
**So that** [why this matters]

## Acceptance criteria
[What defines "done" for this investigation]
- [Specific deliverable or decision]
- [Proposed approach if known]

## Technical Analysis
[Context: why this spike is needed, what triggered it, related tickets/monitors]

## Out of scope (optional)
[What is explicitly NOT part of this spike]
```

**Required Jira fields:**
- Project: OT
- Issue Type: Spike
- Epic Link: ask user
- Team: p&a_io_team
- Priority: ask user if not obvious
- Technical Service Area: TUI Price and Availability
