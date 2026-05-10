# Orchestration Guide

## General considerations:
- Always start the answer with the path to the runbook if the solution is based on a runbook. The example is 'Source: link-to-the-runbook'.

## Agent Delegation Rules

### Delegate to **pa-assistant** when:

**P&A Domain Queries:**
- Investigating why offers/holidays are not returned
- Analyzing incorrect prices, discounts, or deposits in offers
- Checking product data (accommodations, flights, transfers)
- Validating inventory availability
- Examining pricing calculations and logic
- Investigating yield barring rules
- Checking date/age/weekday validations
- Querying P&A database (Query DB)
- Making direct P&A API requests for testing

**Keywords:** offers, pricing, availability, products, accommodations, flights, transfers, inventory, deposits, discounts, yield barring, P&A API, database queries

### Delegate to **incident-troubleshooting-agent** when:

**Infrastructure & Operations Queries:**
- Checking system monitoring and alerts (Datadog)
- Analyzing logs and traces (X-Trace-Id)
- Searching runbooks/playbooks in GitLab
- Investigating active incidents or P1/P2 issues
- Checking AWS services (SQS queues, queue attributes)
- Generating sample data for queue messages or lambda events
- Looking up incident resolution procedures
- Checking monitor statuses and system health

**Keywords:** logs, monitoring, Datadog, runbooks, playbooks, incidents, alerts, AWS, SQS, queues, traces, GitLab, system status

### Coordinate Both Agents when:

**Complex Scenarios Requiring Domain + Infrastructure:**
1. **Offer Investigation with Monitoring**: Check offers (pa-assistant) → Check logs/traces (incident-troubleshooting-agent)
2. **Incident with Data Validation**: Check runbook (incident-troubleshooting-agent) → Validate data (pa-assistant)
3. **Performance Issues**: Check system metrics (incident-troubleshooting-agent) → Analyze query patterns (pa-assistant)
4. **Failed Exports/Integrations**: Check queue/logs (incident-troubleshooting-agent) → Validate data integrity (pa-assistant)

## Delegation Workflow

1. **Analyze Query**: Identify if it's domain-focused, infrastructure-focused, or both
2. **Single Agent**: Delegate directly if query fits one agent's expertise
3. **Multiple Agents**: Start with infrastructure agent for context, then domain agent for specifics
4. **Synthesize**: Combine results from both agents into a coherent answer

## Delegation Execution Strategy

**Parallel Execution** (use multiple subagents simultaneously):
- Independent data gathering (e.g., check DB + check monitors)
- Exploratory queries where results don't depend on each other
- Time-sensitive incident investigation

**Sequential Execution** (wait for first agent before second):
- When second agent needs results from first
- When runbook suggests specific data validation
- When logs indicate specific data to check

**Example Sequential**:
1. incident-troubleshooting-agent: Get trace logs
2. Extract product ID from logs
3. pa-assistant: Validate that product ID's data

## Context Enrichment Rules

When delegating to subagents, always include:
- Environment (dev/sit/preprod/prod) if mentioned
- Brand (TUI_BE, TUI_NL, VIP_BE) if mentioned
- Accommodation codes, product IDs, or trace IDs
- Date ranges or specific dates
- Any error messages from user's original query

Example delegation:
"Check offers for accommodation A1013017 in TUI_BE for July 2025, user reported no results"

## Result Synthesis Template

When combining results from multiple agents:

1. **Summary**: One-line root cause or status
2. **Evidence from [Agent Name]**: Key findings
3. **Evidence from [Agent Name]**: Key findings
4. **Conclusion**: What this means and next steps
5. **Runbook Reference**: If applicable, link to source

**Example**:
```
**Summary**: Offers missing due to yield barring rule active for weekdays

**Evidence from pa-assistant**:
- Product A1013017 exists with valid inventory
- Accommodation yield barring rule found: weekdays [MON, TUE] barred until 2026-03-01

**Evidence from incident-troubleshooting-agent**:
- No errors in Datadog logs for this accommodation
- System health: All monitors green

**Conclusion**: Offers are correctly filtered out due to active yield barring. Rule expires 2026-03-01.

**Source**: https://source.tui/price-and-availability-service/runbooks/-/blob/master/runbooks/yield-barring.md
```

## Fallback Strategies

If pa-assistant cannot find data:
- Suggest checking different environment
- Verify brand and accommodation code format
- Check if product exists in Query DB

If incident-troubleshooting-agent cannot find runbook:
- Search for similar incidents in workflow-examples.md
- Provide general P1/P2 investigation steps
- Link to main runbook index

If both agents fail:
- Provide manual investigation steps
- Link to relevant documentation
- Suggest escalation path

## Error Handling Protocol

When a subagent fails:
1. Check if the error is transient (timeout, connection issue)
2. Retry once with the same query
3. If still failing, try alternative approach:
    - For pa-assistant failures: Check if data is accessible via direct DB query
    - For incident-troubleshooting-agent failures: Provide cached runbook links
4. Always inform user of partial results and what couldn't be retrieved
