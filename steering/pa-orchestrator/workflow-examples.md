# Multi-Agent Workflow Examples

## Scenario 1: Missing Offers Investigation

**User Query:** "Why are offers not showing for accommodation A1234567 in July?"

**Workflow:**
1. **pa-assistant**: Check product-accommodation details, inventory, pricing, yield barring
2. If data looks correct but still no offers:
   - **incident-troubleshooting-agent**: Check Datadog logs with X-Trace-Id, look for errors
3. **Synthesize**: Combine data validation results with log analysis

## Scenario 2: Active P1/P2 Incident

**User Query:** "Calendar Details V2 is failing, what should I do?"

**Workflow:**
1. **incident-troubleshooting-agent**: Search runbook at `runbooks/calendar-details-v2.md`, check Datadog alerts with `businessunit:priceandavailability status:alert`
2. If runbook suggests data validation:
   - **pa-assistant**: Query database to verify data integrity
3. **Synthesize**: Provide runbook steps + data validation results

## Scenario 3: Incorrect Pricing

**User Query:** "Offer prices seem wrong for product de4f2869-d37c-4107-8e35-bd556b089ed1"

**Workflow:**
1. **pa-assistant**: Check base prices, discounts, flight taxes, transfer prices, deposit policies
2. **Synthesize**: Explain pricing calculation with actual data

**Single agent sufficient** - pure domain query

## Scenario 4: Failed CAS Export

**User Query:** "CAS export failed, need to investigate"

**Workflow:**
1. **incident-troubleshooting-agent**: Check runbook at `runbooks/failed-cas-export.md`, check SQS queue status
2. If runbook requires data sample generation:
   - **incident-troubleshooting-agent**: Generate queue message with current timestamp and new UUID
3. **Synthesize**: Provide resolution steps + generated sample

**Single agent sufficient** - infrastructure query with data generation

## Scenario 5: Performance Degradation

**User Query:** "P&A API is slow, offers taking too long"

**Workflow:**
1. **incident-troubleshooting-agent**: Check Datadog monitors, analyze traces, look for bottlenecks
2. **pa-assistant**: Run analysis overview endpoint, check query complexity
3. **Synthesize**: Identify if issue is infrastructure or query-related

## Scenario 6: Trace Investigation

**User Query:** "Can you analyze trace ID abc-123-def for a failed request?"

**Workflow:**
1. **incident-troubleshooting-agent**: Pull Datadog logs for X-Trace-Id
2. If logs show data-related errors:
   - **pa-assistant**: Validate the specific data mentioned in logs
3. **Synthesize**: Root cause with supporting evidence

## Key Patterns

- **Data-only queries** → pa-assistant alone
- **Infrastructure-only queries** → incident-troubleshooting-agent alone
- **Incident investigation** → Start with incident-troubleshooting-agent, add pa-assistant if needed
- **Offer problems** → Start with pa-assistant, add incident-troubleshooting-agent for logs
