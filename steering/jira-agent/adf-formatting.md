# ADF Formatting Guide

## When to Apply
Convert markdown drafts to ADF (Atlassian Document Format) only at **push time** — when creating or updating a Jira issue.

## Panel Types and Colors

| panelType | Color in Jira | Used for |
|-----------|---------------|----------|
| `info` | blue/grey | User Story, Business Impact, Preconditions, Background, Extra info, default |
| `note` | purple/pink | Acceptance criteria, Technical Analysis |

**Rule:** If a section is not listed above, use `info` (blue).

## ADF Structure

Each section is wrapped in a panel node. Section title is bold text inside the panel.

```json
{
  "version": 1,
  "type": "doc",
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [
        { "type": "paragraph", "content": [{ "type": "text", "text": "Section Title", "marks": [{ "type": "strong" }] }] },
        { "type": "paragraph", "content": [{ "type": "text", "text": "Section content..." }] }
      ]
    }
  ]
}
```

## Story ADF Structure
```json
{
  "version": 1,
  "type": "doc",
  "content": [
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* User Story */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Preconditions */ ] },
    { "type": "panel", "attrs": { "panelType": "note" }, "content": [ /* Acceptance criteria */ ] },
    { "type": "panel", "attrs": { "panelType": "note" }, "content": [ /* Technical Analysis */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Out of scope (optional) */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Background */ ] }
  ]
}
```

## Bug ADF Structure
```json
{
  "version": 1,
  "type": "doc",
  "content": [
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Business Impact */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Affected Environments */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Steps to reproduce */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Expected Result */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Actual Result */ ] },
    { "type": "panel", "attrs": { "panelType": "note" }, "content": [ /* Root cause */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Reproducible */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Extra info (optional) */ ] }
  ]
}
```

## Spike ADF Structure
```json
{
  "version": 1,
  "type": "doc",
  "content": [
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* User Story */ ] },
    { "type": "panel", "attrs": { "panelType": "note" }, "content": [ /* Acceptance criteria */ ] },
    { "type": "panel", "attrs": { "panelType": "note" }, "content": [ /* Technical Analysis */ ] },
    { "type": "panel", "attrs": { "panelType": "info" }, "content": [ /* Out of scope (optional) */ ] }
  ]
}
```

## ADF Content Nodes

- **Bold text:** `{ "type": "text", "text": "...", "marks": [{ "type": "strong" }] }`
- **Inline code:** `{ "type": "text", "text": "...", "marks": [{ "type": "code" }] }`
- **Bullet list:** `{ "type": "bulletList", "content": [{ "type": "listItem", "content": [...] }] }`
- **Ordered list:** `{ "type": "orderedList", "content": [{ "type": "listItem", "content": [...] }] }`
- **Link:** `{ "type": "text", "text": "link text", "marks": [{ "type": "link", "attrs": { "href": "url" } }] }`
- **Hard break:** `{ "type": "hardBreak" }`

## Content Format Field
When calling `createJiraIssue` or `updateJiraIssue`, set content format to `adf`.
