# Portfolio case study: read-only Sales Operations reporting

## Overview

AgentForge demonstrates how a controlled Go runtime can turn a synthetic CRM export into a repeatable Sales Operations snapshot. The workflow is designed for an operations coordinator preparing a weekly pipeline review: inspect the data, confirm the field mapping, then generate a deterministic report with data-quality signals and conservative follow-up prompts.

The example uses fictional records only. It does not connect to a live CRM, contact leads, or modify source data.

## Business scenario

A small service business exports its leads before a weekly review. The coordinator needs to understand:

- How many leads are in the pipeline and how they are distributed across won, lost, and open outcomes
- The closed-lead win rate, using won leads divided by all closed leads
- The value represented by open opportunities
- Whether key stage, value, or source fields are missing
- Which areas merit an operator's attention before the review

The workflow separates calculated facts from rule-based prompts. It does not infer why a lead was lost, forecast revenue, benchmark performance, or rank individual leads.

## Demonstration workflow

1. **Inspect the CSV.** The operator supplies a CRM export. AgentForge returns its columns, row counts, missing-value counts, and sample values.
2. **Review and confirm mappings.** The operator checks which source columns represent stage, estimated value, and source. Inspection does not silently trigger report generation.
3. **Generate a separate report.** The operator supplies the CSV again with the confirmed mappings. The report tool calculates pipeline metrics and adds conservative review prompts.
4. **Compare scenarios.** The same report capability runs against four checked-in synthetic fixtures: healthy, weak, incomplete, and edge-case pipelines.

The inspection and report steps are separate. In the guided agent workflow, the runtime enforces a new-user-turn checkpoint after inspection before report generation. The local CLI is stateless, so the operator supplies the input again for the report run.

## Reproduce the demo

Requirements: Go 1.23 or newer. No API key, model call, external service, or paid model usage is required.

From the repository root:

```bash
go test ./...
go vet ./...
go run ./cmd/agentforge -tool csv_inspect -input-file examples/evaluations/inspection_input.json
go run ./cmd/agentforge -tool sales_ops_report -input-file examples/evaluations/healthy_pipeline.json
go run ./cmd/agentforge -tool sales_ops_report -input-file examples/evaluations/weak_pipeline.json
go run ./cmd/agentforge -tool sales_ops_report -input-file examples/evaluations/incomplete_pipeline.json
go run ./cmd/agentforge -tool sales_ops_report -input-file examples/evaluations/edge_case_pipeline.json
```

The four report fixtures and their deterministic acceptance criteria are documented in [SALES_OPS_EVALUATION.md](SALES_OPS_EVALUATION.md). A shorter command-by-command walkthrough is available in [CLI_DEMO.md](CLI_DEMO.md).

## Example result: healthy pipeline

The healthy synthetic fixture contains six leads:

| Metric | Result |
| --- | ---: |
| Total leads | 6 |
| Won | 2 |
| Lost | 1 |
| Open | 3 |
| Closed | 3 |
| Win rate (won / closed) | 66.7% |
| Open pipeline value | 40,000 |
| Missing statuses / values / sources | 0 / 0 / 0 |

The report includes the calculated values, observations, rule-based review prompts, and explicit limitations. The other fixtures exercise a weaker observed win rate, incomplete CRM fields, and an empty/header-only edge case.

## What this demonstrates

- **Business analysis:** pipeline counts, closed-lead win rate, open pipeline value, and data completeness
- **Data handling:** CSV inspection, explicit column mapping, and validation before analysis
- **Workflow design:** separate inspection and reporting steps with an enforced checkpoint in agent mode
- **Reliable execution:** deterministic tool outputs, bounded inputs, schema validation, and regression fixtures
- **AI safety boundaries:** tools are registered by the application and require explicit permissions; the report capability is read-only

## Architecture and verification boundary

AgentForge is a Go runtime with a provider interface, typed tool registry, input validation, explicit permission allow-list, and bounded execution. The v0.4 Sales Operations workflow is exposed through a protected Go HTTP API and a guided GitHub Pages workspace.

The repository documents successful authenticated CSV inspection and report generation through the deployed workspace, along with fake-provider tests for the agent/tool loop. Standard Go CI and GitHub Pages deployment are independently verified by GitHub Actions.

A live model/provider tool cycle remains a separate validation item and requires a configured API credential and supported model. The deterministic CLI fixture demo does not prove live provider integration, persistent conversations, durable approvals, production readiness, or real-world business impact.

## Responsible presentation

- All included records are synthetic; do not substitute real customer or confidential CRM data in a public demo.
- Metrics describe only the supplied snapshot and depend on the operator's stage and value mappings.
- Recommendations are prompts for human review, not claims that a business process is failing.
- The workflow is read-only and does not update a CRM or contact customers.
- AgentForge is an early-stage developer project, not a production-ready CRM analytics product.
