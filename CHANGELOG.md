## 2026-12-29 — Repository verification refresh

- Verified current `main` commit `a6297d69778ae3dece6d3b105eab1a35345e7bd1` passed Go CI [run #246](https://github.com/matteojose3112-bit/agentforge/actions/runs/52424382837) and Pages deployment [run #117](https://github.com/matteojose3112-bit/agentforge/actions/runs/52424381692).
- Reaffirmed that `docs/MANUAL_QA.md` is a prepared human test plan, not completed manual QA evidence.
- The live provider-backed model/tool cycle remains blocked by unavailable API credits; no paid request or production configuration change was made.

# Changelog

All notable changes to AgentForge are documented here.

## [Unreleased]

### Guided workspace manual QA preparation — 2026-12-28
- Added `docs/MANUAL_QA.md` with a human-run checklist for CSV upload/inspection, deterministic mapping suggestions, confidence and conflict handling, operator confirmation, report output, API failure handling, responsive layouts, and accessibility.
- Reconciled the roadmap's current-direction summary with the already committed screenshots and mapping feature; the manual browser pass remains an open validation gate and is not represented as completed.
- Kept the live provider-backed model/tool smoke test separate and outstanding pending available OpenAI API credits.

### Deterministic CRM field-mapping suggestions — 2026-12-28
- Added local, deterministic header and sample-value heuristics for likely stage, deal-value, and lead-source columns in the guided workspace.
- Displayed high/medium/low confidence and the evidence behind each suggestion; low-confidence suggestions remain unselected.
- Preserved editable mappings and the explicit operator-confirmation checkpoint before report generation. No model call, API contract change, production configuration change, or external action is required.


### Portfolio evidence and evaluation coverage — 2026-12-28
- Recorded the three committed AgentForge workspace screenshots as complete portfolio evidence; the root README embeds all three images.
- Reconciled the v0.4 roadmap with the existing fixture-backed evaluation suite covering healthy, weak, incomplete, and edge-case pipelines, including deterministic metrics and grounded recommendations.
- Kept live provider-backed model/tool validation blocked pending available OpenAI API credits; no paid request or production configuration change was made.

### Security hardening — 2026-12-27
- Pinned OpenAI provider requests to the official API endpoint by removing public endpoint configurability, preventing accidental bearer-token disclosure to caller-selected hosts.
- Kept local provider tests isolated with package-internal endpoint configuration and added a default-endpoint regression test.
- No live provider request or production configuration change was made.

### Maintenance review — 2026-12-25
- Confirmed the latest `main` Go CI run (#218) and GitHub Pages deployment run (#89) passed on commit `c7377e9`.
- Kept live provider-backed model/tool validation marked as blocked by the previously recorded API-credit limitation; no paid provider request was made.
- Reviewed open dependency update PRs #24 and #25; neither was merged as part of this maintenance pass.
- No application-code or production-service changes were required.

### Security hardening — 2026-12-20
- Rendered workspace activity-log messages as text nodes instead of interpolating them into HTML, preventing error or status strings from being interpreted as markup.


### Live provider smoke-test attempt — 2026-12-01
- Configured the repository's `OPENAI_API_KEY` Actions secret and manually ran the live provider smoke workflow on `main` with `gpt-4.1-mini`.
- Confirmed the workflow preflight detected the credential and the request reached the OpenAI API.
- The provider returned HTTP 429 because the API account has no credits remaining; the model/tool round-trip did not complete.
- Recorded live provider validation as attempted but blocked by API billing, not as a code failure or successful test. The deterministic no-key demos, fake-provider tests, and deployed read-only workspace remain usable without API credits.

### Version metadata alignment — 2026-11-12
- Updated the CLI's default development version to `0.4.0-dev` to distinguish the current v0.4 implementation from the earlier v0.3.0 release.
- Updated the CLI version regression test and documented `0.4.0` as the intended release-build version; no release tag or published release is implied.


### Reproducible CLI demo — 2026-11-10
- Added `docs/CLI_DEMO.md` with a clean-checkout, no-API-key walkthrough using the real Go CLI and four synthetic Sales Operations fixtures.
- Documented expected healthy-pipeline metrics, scenario comparison commands, optional CSV inspection, PowerShell equivalents, and the read-only/synthetic-data evidence boundary.
- Updated the README and roadmap; live provider-backed model execution and portfolio screenshots remain outstanding.

### Fake-provider model-loop regression coverage — 2026-11-10
- Added end-to-end fake-provider tests for the CSV inspection and sales operations report tool cycles, including tool-call/result linkage and final assistant responses.
- Asserted deterministic sales report metrics and required observations, recommended actions, and limitations are handed back to the provider as tool output.
- Added explicit default-deny coverage for the sales operations report permission; these tests require no API key or paid model request.
- The live provider-backed model/tool smoke test, reproducible CLI demo, and portfolio screenshots remain outstanding.


### Live report workflow verification and API contract hardening — 2026-11-09
- Successfully generated the sales operations report from the deployed GitHub Pages workspace through the authenticated Render Go API after the operator-confirmed mapping checkpoint.
- The live v0.4 browser workflow now covers authenticated CSV inspection, explicit mapping approval, and authenticated read-only report generation.
- Merged PR #10 (`1442902`) to `main`, adding stronger `/api/report` contract assertions for report title, lead counts, win rate, open pipeline value, missing-data counts, observations, recommended actions, and limitations.
- Added `TestReportRequiresConfiguredBearerToken` to verify unauthenticated `/api/report` requests return HTTP 401 and configured Bearer authentication succeeds.
- Latest pre-merge CI checks passed, including Go tests, workspace JavaScript syntax validation, `go vet`, CLI build, and API build. Post-merge workflow runs were not independently confirmed in this documentation update.
- The live provider-backed model/tool smoke test remains outstanding; no model-driven execution is claimed.


### Live workspace integration verification — 2026-11-08
- Confirmed the deployed GitHub Pages workspace connects to the Render-hosted Go API using the configured bearer token.
- Successfully ran the sample CRM CSV through the authenticated `/api/inspect` endpoint from the browser workspace; the Go runtime returned the inspection results and the workflow paused at the operator mapping-confirmation checkpoint.
- Updated the Render service source branch from the former feature branch to `main` and deployed the CORS preflight fix from PR #8 (commit `d6da8e2`).
- Authenticated `/api/report` generation remains to be exercised through the workspace; no live model/provider cycle has been claimed.


### Deployment and live API verification — 2026-11-08
- Deployed the Go HTTP API to Render Free in Virginia at https://agentforge-api-s4zx.onrender.com, tracking `main` with automatic deploys after CI checks pass.
- Configured the generated `AGENTFORGE_API_TOKEN` secret and restricted browser CORS to the GitHub Pages origin; no secret is stored in the repository or public frontend. Updated the Render service to track `main` and deployed the PR #8 CORS authorization-preflight fix.
- Verified the deployed `/healthz` endpoint returns HTTP 200 with the expected AgentForge health payload.
- Verified unauthenticated requests to `/api/inspect` and `/api/report` are rejected with HTTP 401.
- Authenticated sample CSV inspection has since been successfully tested from the deployed browser workspace. Authenticated report generation remains unverified against the live deployment; the API's report behavior remains covered by repository tests pending that final live check.

### Configuration and credential safety
- Added preflight validation for missing OpenAI credentials, untouched template placeholders, accidental `Bearer ` prefixes, and whitespace; errors explain how to correct the local configuration without exposing the secret.
- Added provider-constructor and CLI tests for credential validation cases. This validation does not claim to verify remote key validity or permissions.
- Fixed credential validation order so an accidental `Bearer ` prefix receives its specific guidance before the generic whitespace check.
- Added a placeholder-only `.env.example` for `OPENAI_API_KEY`; the real `.env` remains ignored by Git.
- Documented shell-specific ways to load the environment variable and clarified that AgentForge does not automatically parse dotenv files.

### CLI usability
- Added `go run ./cmd/agentforge -version` to the quick-start sequence and explained the version/build metadata shown by local versus release-style builds.
- Clarified that direct-mode input is passed to the selected tool unchanged: structured tools expect JSON, while `echo` accepts plain text.
- Replaced the minimal flag listing with structured CLI help covering direct and agent modes, usage examples, required environment configuration, mutually exclusive input options, and default-deny permissions.
- Improved individual flag descriptions and made `-h`/`-help` return successfully after printing help.
- Added a CLI help regression test and synchronized README, demo guide, and roadmap documentation.

### CLI and build metadata
- Expanded `-version` output to include the application version, Git commit, and UTC build timestamp.
- Added linker-variable defaults so local builds remain usable while release builds can embed build metadata.
- Documented Linux/macOS and PowerShell release-style build commands in the README.

### Documentation and project direction — 2026-11-05
- Reconciled the README with the implemented v0.3.0 repository baseline and explicitly separated automated/local verification from the still-outstanding live provider smoke test.
- Reworked the roadmap to define v0.4 as a focused, read-only AI Sales Operations Assistant built on the existing CRM pipeline analysis capabilities.
- Added phased acceptance criteria for synthetic evaluation datasets, grounded recommendations, end-to-end tests, and a reproducible portfolio demonstration.
- Clarified that persistence, human approval, scheduling, background workers, and UI work remain evidence-driven future scope rather than current capabilities.

### v0.4 initial implementation slice — 2026-11-05
- Added the read-only `sales_ops_report` tool, composing existing CRM pipeline metrics into a concise operations snapshot with observations, data-quality signals, and rule-based follow-up actions.
- Registered the report in direct CLI and model-backed agent modes behind the dedicated default-deny permission `tool.sales_ops.report`.
- Added deterministic tests for report schema, metrics, recommendation triggers, missing closed outcomes, and invalid input.
- Added a synthetic sales operations snapshot and documented its CLI usage, output scope, and limitations.

### Previously implemented, unreleased changes
- Published the AgentForge project landing page on GitHub Pages at https://matteojose3112-bit.github.io/agentforge/.
- Added the live project-site link near the top of the README and updated the roadmap to record the successful Pages deployment.
- Added a CRM lead-pipeline analysis tool for configurable won/lost stages, open and closed lead counts, win rate, estimated pipeline values, missing fields, and stage/source breakdowns.
- Registered lead-pipeline analysis for direct CLI and model-backed agent execution with the dedicated `tool.leads.analyze` permission.
- Added deterministic tests for stage classification, custom/default status mappings, missing data, numeric validation, and the synthetic CRM case study.
- Added JSON file input for direct CLI tool execution, avoiding shell-escaping long CSV payloads.
- Added a synthetic CRM lead-pipeline example and portfolio case study with reproducible expected output.
- Require an explicit provider-supported model ID in agent mode instead of shipping an unverified default model name.
- Added a read-only text analysis tool with word, Unicode character, line, and estimated reading-time metrics.
- Added a bounded CSV analysis tool reporting row/column counts, missing values, and min/max/mean for fully numeric columns.
- Registered CSV analysis in direct CLI and model-backed agent modes with the dedicated `tool.csv.analyze` permission.
- Added CSV parser, size, row-count, header, numeric-summary, and agent-loop tests; documented a no-key CSV demo.
- Registered text analysis in direct CLI and model-backed agent modes, with a dedicated permission string and a 256 KiB input limit.
- Added unit tests and a no-API-key demo command for the new capability.

## [0.3.0] — Model and tool integration
- Added vendor-neutral model, message, tool-call, and provider contracts.
- Added an OpenAI Responses API adapter using the standard library HTTP client.
- Added a bounded model/tool loop with strict tool registration.
- Added JSON Schema validation for tool inputs and outputs, plus default-deny permission allow-listing.
- Added a JSON-schema-described local echo tool and provider/agent tests.
- Added CLI agent mode with environment-based API key configuration.
- Added a hands-on demo guide and contribution guidelines.
- Expanded the README with architecture flow, quick start, safety boundaries, and current limitations.

## [0.2.0] — Reliable task execution
- Added task IDs, lifecycle statuses, UTC timestamps, structured results, duration, and attempt counts.
- Added lifecycle and attempt events with structured `log/slog` output and an optional event callback.
- Added context-aware execution timeouts and cancellation handling.
- Added bounded retries for tools that explicitly opt in as retryable; retries default to disabled.
- Expanded tests for task metadata, event sequences, failures, cancellation, timeouts, and retry safety.

## [0.1.0] — Initial foundation
- Created the Go module and command-line entry point.
- Added a typed tool contract and minimal execution runner.
- Added a local echo tool and runner unit tests.
- Added Makefile commands, GitHub Actions CI, architecture notes, and roadmap.

## [0.3.1] — Documentation synchronization — 2026-11-03
- Refreshed README and roadmap to match the implemented v0.3.0 Go runtime, OpenAI Responses adapter, schema validation, and default-deny permissions.
- Reaffirmed the project's early-stage status, explicit tool permissions, and non-production limitations.
- Clarified the live API smoke test as the immediate next validation step; persistence and human approval remain future work.


## Documentation maintenance — 2026-11-27

- Reconciled README and roadmap with completed v0.4 synthetic evaluation, fake-provider model-loop regression coverage, the no-key CLI demo, and authenticated live API report generation.
- Kept the live provider-backed model/tool smoke test and portfolio screenshots outstanding.
- Clarified that deployed API workflows remain read-only and production readiness is not claimed.


## 2026-12-20 — Runtime boundary review

- Reconciled the current release notes around the deployed authenticated read-only Sales Operations workflow and deterministic CSV/report tools.
- Kept live provider-backed execution explicitly unverified because the connected API account has no available credits; no runtime behavior or deployment was changed in this documentation review.


## Maintenance review — 2026-12-21

- Reviewed the current Go CLI, bounded agent loop, OpenAI Responses adapter, HTTP API, Render configuration, and CI workflow.
- Current `main` CI, Go tests, `go vet`, CLI build, workspace JavaScript syntax check, and API build are passing on `52e8a415`.
- The deployed Sales Operations endpoints remain bearer-protected and read-only; the live model/provider round-trip remains blocked by API account credits, while deterministic tools and fake-provider tests remain available.
- Two GitHub Actions dependency update PRs remain open for review. No dependency PR was merged and no production service configuration or data was changed.
- No additional application-code change was justified by this review; retain the bounded tool surface rather than adding complexity.
