# General Guidelines

## Projects Location
All projects are in `/Users/yuliialiubchyk/work_projects/`

### Main Projects
| Project | Description |
|---------|-------------|
| `engines-apps` | P&A API - query app (offers API), query-proxy, panda-cache, command app. Database schema (liquibase). |
| `engines-lambdas` | AWS Lambdas and Step Functions definitions. |
| `panda` | Dynamic PandA - ms-unite, ms-search, ms-precalc. FDP export jobs (fdp-export-nl). Dynamic accommodation offers. |
| `cas` | CaS (Candidate Selection) service - offers filtering/selection API. Uses OpenSearch as database. |
| `runbooks` | P&A runbooks and playbooks - incident handling (p1-p2), upgrades, troubleshooting. |
| `bruno` | Bruno API collections for testing P&A and CaS APIs across environments. |
| `engines-functional-tests` | Functional/integration tests for P&A APIs. |
| `gatling-performance-kotlin` | Performance/load testing with Gatling. |
| `terraform-aws-engines` | Terraform for AWS infrastructure (Aurora DB, S3, KMS, Datadog). |
| `terraform-aws-eks-engines` | Terraform for EKS cluster (ArgoCD, IAM, ingress, API Gateway). |
| `k8s-cluster-state-engines` | K8s pod configs for engines-apps (query app, panda-cache, etc.) per environment. |
| `terraform-aws-sns-integrations` | Terraform for lambdas, SQS, DLQ, Step Functions, Athena configs per environment. Submodule: `sns-subscription` (lambda configs connected to SNS). |

## File Content Searching

NEVER use grep, rg, ag, xargs grep, or piped find | grep in shell.

ALWAYS use one of these built-in tools:
- `grep` tool: regex search across files with path and include filters
- `search_in_files_by_text` / `search_in_files_by_regex`: IntelliJ-powered search with file masks (e.g., fileMask *.java)
- `search_text` / `search_regex`: fast project search with path glob filters

## File Finding

NEVER use find, fd, or ls -R in shell to locate files.

ALWAYS use one of these built-in tools:
- `glob` tool: find files by glob pattern (e.g., **/*Test*.java)
- `find_files_by_name_keyword`: fast fuzzy filename search via indexes
- `find_files_by_glob`: glob search within a project
- `search_file`: glob-based file search within a project

## Clean Code Principles

- Functions should do one thing, be small, and have meaningful names
- No side effects. Command-query separation
- Minimal function arguments — 3+ is a smell, consider Introduce Parameter Object
- Code should be self-documenting. Comments that restate code are noise
- No dead code, no commented-out code
- No public methods that exist only for tests — test behavior through the public API
- Inline single-use boolean variables — `val isEmpty = list.isEmpty(); if (isEmpty)` adds noise. Just use `if (list.isEmpty())`
- Name functions after what they do: prefer `filterUpdates`, `applyUpdatesIfNewer`, `toInventoryBlocks` over `updates`, `process`, `convert`. Extension functions should read as natural transformations: `updates.toInventoryBlocks()`
- Error handling: don't return null when you can throw or use sealed results. Don't swallow exceptions
- The Boy Scout Rule: if you touch it, leave it cleaner

## Agent Delegation

When asked to review code, branches, or merge requests, delegate to `reviewer-agent`:
- "review my branch" → delegate to reviewer-agent
- "review MR" → delegate to reviewer-agent  
- "check my changes" → delegate to reviewer-agent

When asked about Jira tickets or to write ticket descriptions, delegate to `jira-agent`.
