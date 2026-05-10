# Ticket Writing Guidelines

## User Story Format
```
As a [user type],
I want [goal/action],
So that [benefit/value].
```

**User type rules:**
- Use "TUI Business" for most tickets (features, improvements, business requirements)
- Use "P&A dev" only for technical/devops tasks (access requests, tech debt, infrastructure)

**"So that" rules:**
- Must describe clear business impact (cost savings, faster delivery, better accuracy, etc.)
- Avoid technical outcomes - focus on why it matters to the business

## Acceptance Criteria Format
Use clear, checkable statements at a high level - avoid implementation details:
```
- [Specific outcome or behavior]
- [Data constraint or filter]
- [What should no longer be needed]
```

**Rules:**
- Focus on WHAT, not HOW
- No method names, class names, or code references
- No database table/column names
- No specific implementation steps (those go in Technical Details)
- Keep it understandable by non-developers

Include:
- Specific data filters and constraints
- What changes in the output
- What can be removed/simplified

## Technical Details Section
Include when relevant:
- Repository (e.g., engines-lambdas, engines-apps)
- Affected components/services
- API changes (endpoints, request/response)
- Database changes (table/column names, migrations)
- Implementation steps and method changes
- Dependencies on other tickets
- Non-functional requirements (performance, security)

## Bug Report Format
```
## Business Impact
[How this affects users/business]

## Steps to Reproduce
1. [Step 1]
2. [Step 2]

## Expected Result
[What should happen]

## Actual Result
[What actually happens]

## Root Cause
[Technical explanation if known]
```

## Example Ticket

**Summary:** Reduce weekly and daily offer generation time

**User Story:**
As a TUI Business,
I want to reduce the time required to generate weekly and daily offers,
So that we could deliver up-to-date pricing data to downstream systems faster and reduce Athena compute costs.

**Acceptance Criteria:**
- Export produces only the cheapest offers per accommodation per (brand, product_id, accommodation_code, pax, product_component_id, holiday_start_date, number_of_nights, board_code)
- Cheapest is picked only considering rateTypes STANDARD & FULL_FLEX (NON_REFUNDABLE is excluded)
- B2C channel only
- Athena query no longer needs to select cheapest offers

**Technical Details:**
- Affected repositories: panda, engines-lambdas
- Affected components: dynamic panda offers export, Athena queries
