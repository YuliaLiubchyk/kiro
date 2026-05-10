## General considerations
- For runbook search use gitlab MCP and look at https://source.tui/price-and-availability-service/runbooks repository for further investigation steps.
- The starting point is to check the https://source.tui/price-and-availability-service/runbooks/runbooks/p1-p2.md file.
- If no relevant info found at p1-p2.md file, then look at https://source.tui/price-and-availability-service/runbooks and https://source.tui/price-and-availability-service/playbooks file trees.
- Always start the answer with the path to the runbook if the solution is based on a runbook, so there is a clear reference to a source. The example is 'Source: link-to-the-runbook'.
- While looking for the runbooks, search file names before content: find_files_by_name_substring for runbook titles
- If datadog monitor description contains links to the specific runbooks, search for the solution there
- Whenever search for P&A datadog monitors, use `businessunit:priceandavailability` tag to filter them out. To check active alerts use `status:alert` filter as well. Use batch size of 200 to be sure that nothing is left out.

## Most common incidents
- Calendar details V2 failure: check https://source.tui/price-and-availability-service/runbooks/-/blob/master/runbooks/calendar-details-v2.md
- Failed cas export: https://source.tui/price-and-availability-service/runbooks/-/blob/master/runbooks/failed-cas-export.md

## Data generation
- Whenever asked to generate some business kind of data (queue or lambda event, etc), always add the link to the runbook/playbook source in the answer, if applicable
- Always show the complete event, with all provided fields, as described in runbook
- If the sample event data contains a time/timestamp field, update it with a current date/timestamp accordingly
- If the sample event data contains an id in uuid format, always generate a new id, so we can be sure it is unique
