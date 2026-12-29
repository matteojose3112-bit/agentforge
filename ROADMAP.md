# Roadmap

AgentForge is being developed in small, verifiable milestones. Checkboxes describe repository implementation status, not aspirations or unverified live behavior.

## v0.1 — Execution foundation (complete)
- [x] Establish the Go module and CLI entry point.
- [x] Define a typed tool contract and registry-backed runner.
- [x] Add a safe local example tool.
- [x] Add unit tests and Go CI.
- [x] Document architecture and development commands.

## v0.2 — Reliable task lifecycle (complete)
- [x] Add structured task IDs, statuses, timestamps, and results.
- [x] Add execution events and structured logging.
- [x] Add context-aware timeouts and bounded, opt-in retry policy.
- [x] Add tests for failures, cancellation, timeout, and retry behavior.

## v0.3 — Model and tool integration (implemented; live validation outstanding)
- [x] Improve CLI help with mode descriptions, flag guidance, safety defaults, and runnable examples.
- [x] Add a version/build-metadata check to the quick-start commands.
- [x] Clarify direct-mode input formats: structured tools accept JSON payloads; `echo` accepts plain text.
- [x] Add a safe `.env.example` template and document how to load credentials without committing the real `.env` file.
- [x] Validate OpenAI credential configuration before agent startup and report actionable local setup errors.
- [x] Add automated coverage for help output and successful help exit behavior.
- [x] Define a vendor-independent model provider interface.
- [x] Add an OpenAI Responses API provider with environment-based credentials.
- [x] Add JSON Schema validation for tool inputs and outputs.
- [x] Add explicit default-deny tool permission boundaries.
- [x] Add bounded model/tool turns and provider adapter tests.
- [x] Publish a step-by-step local and model-backed demo guide.
- [x] Document contribution and development expectations.
- [x] Add deterministic, read-only text analysis with no model/API dependency.
- [x] Add bounded CSV analysis for row/column counts, missing values, and numeric summaries.
- [x] Add JSON input-file support and a reproducible synthetic CRM lead-pipeline case study.
- [x] Add deterministic CRM pipeline metrics with configurable won/lost stages, closed-lead win rate, pipeline values, and stage/source breakdowns.
- [x] Publish the static GitHub Pages project site from the repository's `/docs` directory.
- [ ] Complete and record a live provider-backed model/tool smoke test when API credits are available. The 2026-12-01 GitHub Actions attempt confirmed the `OPENAI_API_KEY` secret was present and reached OpenAI, but the API returned HTTP 429 because the account has no credits remaining.

### v0.3 validation / release gate
- [x] Local no-key execution paths and commands documented.
- [x] Model-backed happy path documented.
- [x] Default-deny permission behavior documented and covered by tests.
- [x] CI workflow runs tests, vet, and CLI build without paid model calls.
- [x] Public GitHub Pages site deployed.
- [ ] Confirm a real model response that requests a registered tool, passes validation and permission checks, executes, and returns a final response. Attempted 2026-12-01; blocked by OpenAI API account credits (HTTP 429), not by missing GitHub secret.
- [ ] Once billing is available, rerun the smoke test and record provider/model/date and outcome; do not publish credentials or sensitive output. Current attempt: OpenAI `gpt-4.1-mini`, 2026-12-01, HTTP 429 — no API credits remaining.
- [ ] Tag a release candidate only after the live validation gate is complete.

## v0.4 — AI Sales Operations Assistant (implemented; live workspace workflow verified)

**Goal:** turn the existing CRM pipeline analyzer into a credible, repeatable business workflow that produces useful operational insight—not simply add another generic tool.

### Phase 1 — Define the workflow and evidence
- [x] Define the target user, input format, business questions, and expected report structure.
- [x] Create representative synthetic CRM datasets covering healthy, weak, incomplete, and edge-case pipelines.
- [x] Define deterministic acceptance criteria for every metric and recommendation.
- [x] Document the boundary between calculated facts, model-generated interpretation, and suggested actions.

### Phase 2 — Build the assistant workflow
- [x] Compose the existing CRM lead-pipeline analyzer into a registered sales operations report tool.
- [x] Generate a concise report with pipeline snapshot metrics, data-quality signals, observations, and follow-up priorities.
- [x] Keep recommendations rule-based and tied to observed counts/fields; avoid unsupported causes or forecasts.
- [x] Keep the report read-only; no CRM writes, emails, or external side effects.
- [x] Register the capability behind its own default-deny permission (`tool.sales_ops.report`) and retain bounded agent execution.
- [x] Add bounded CSV inspection that returns headers, missing/non-empty counts, and up to five distinct sample values per column.
- [x] Document the operator-confirmed mapping sequence and separate inspection/report permissions.
- [x] Enforce a new user-turn checkpoint between CSV inspection and sales report generation, with tests for same-response blocking.
- [x] Document that the operator must confirm mappings and re-supply the CSV in the next CLI run.
- [x] Add deterministic browser-workspace mapping suggestions for stage, deal value, and lead source using header/value heuristics, with high/medium/low confidence labels, evidence explanations, and operator review before confirmation.

### Phase 3 — Evaluate and demonstrate
- [x] Add synthetic baseline fixtures for healthy, weak, incomplete, and zero-record pipelines, with expected metric summaries documented in `docs/SALES_OPS_EVALUATION.md`.
- [x] Add repeatable evaluation fixtures for multiple pipeline shapes, expected metrics, grounded recommendations, malformed input, and permission denial. Fixture-backed report metrics/recommendations and invalid-input/permission-denial behavior are covered by the Go regression suite.
- [x] Add deterministic unit tests for report metrics, recommendation triggers, unavailable win-rate context, schema validity, and invalid input.
- [x] Add fixture-backed regression tests that execute all four synthetic scenarios and assert pipeline/report metrics plus selected recommendation triggers.
- [x] Add fake-provider model-loop tests for CSV inspection and sales report calls, tool-result handoff, final responses, deterministic report output, and report permission denial; CI remains API-cost-free.
- [x] Publish a reproducible no-key CLI demo with synthetic input fixtures, report commands, expected baseline metrics, and operator interpretation in `docs/CLI_DEMO.md`.
- [x] Add a browser-based guided workspace prototype with local CSV inspection, an explicit mapping approval checkpoint, and a deterministic read-only report using synthetic data; clearly label it as a front-end demo, not a live Go runtime integration.
- [x] Expose the existing Go CSV inspection and sales report tools through bounded, read-only HTTP endpoints with strict JSON decoding, configurable CORS origins, and optional bearer-token protection.
- [x] Connect the browser workspace to configurable Go API endpoints while retaining an explicit local-only demo mode.
- [x] Deploy the API on Render Free with a generated bearer-token secret and GitHub Pages CORS allow-list.
- [x] Verify the live `/healthz` endpoint returns HTTP 200 and unauthenticated `/api/inspect` and `/api/report` requests are rejected with HTTP 401.
- [x] Verify authenticated `/api/inspect` requests with the sample CRM CSV through the deployed GitHub Pages workspace and live Render Go API.
- [x] Verify authenticated `/api/report` generation through the deployed GitHub Pages workspace and live Render Go API.
- [x] Capture genuine screenshots or a short recording of the working demo for the portfolio. Three workspace screenshots are committed under `docs/screenshots/` and embedded in the root README.
- [ ] Run the live provider smoke test when an API key and a suitable low-cost model are available.
- [ ] Complete and record the browser-based workspace pass in [docs/MANUAL_QA.md](docs/MANUAL_QA.md); the checklist is prepared, but manual QA has not yet been performed.

### Phase 4 — Human control and state (only after the workflow proves useful)
- [ ] Design an approval interface/checkpoint before introducing any action with external side effects.
- [ ] Define a storage interface only when conversation or task continuity is a demonstrated requirement.
- [ ] Evaluate PostgreSQL only when durable multi-run state is needed.

## Later — evidence-driven
- [ ] Add workflow composition and scheduling when a concrete use case requires them.
- [ ] Add background workers only when asynchronous workloads justify them.
- [ ] Consider additional model providers behind the existing provider interface.
- [ ] Consider a user interface only after the CLI workflow is reliable and useful.

## Release and quality principles
- Do not describe the project as production-ready or fully autonomous.
- Do not claim a live model/tool cycle has passed until its result is recorded.
- Keep business calculations deterministic and testable; use the model for explanation and grounded recommendations.
- Keep synthetic/demo data clearly labeled; never imply it is real client data.
- Keep tools read-only until a human approval design and explicit action permissions exist.
- Avoid adding a database, queue, dashboard, or multi-agent architecture without evidence that the workflow needs them.

## Non-goals for the current milestone
- No web dashboard.
- No multi-agent framework.
- No autonomous CRM updates, outbound messages, or other external actions.
- No mandatory database, queue, or hosted model dependency.

---

Last reviewed: 2026-12-28

## Current direction

**Implemented baseline:** v0.4.0 development runtime and read-only Sales Operations workflow. Deterministic CSV mapping suggestions, confidence explanations, operator review, fixture-backed evaluation, fake-provider loop tests, and three portfolio screenshots are implemented and documented.

**Outstanding validation gates:**
- Complete the browser-based upload → inspect → map → confirm → report workflow and responsive/accessibility pass using [docs/MANUAL_QA.md](docs/MANUAL_QA.md). The checklist is prepared; the manual pass is not yet recorded as complete.
- Complete a genuine provider-backed model/tool round trip when API credits are available. The last recorded attempt reached OpenAI but returned HTTP 429 because the account had no credits. Fake-provider tests do not satisfy this gate.
- Review release evidence only after the applicable validation gates are complete; do not tag a release candidate or describe the project as production-ready prematurely.

**Recent usability and security work:** the CLI has structured help, explicit input-format guidance, version/build metadata, and local credential sanity checks. The OpenAI adapter pins authenticated requests to the official API endpoint. The guided workspace offers deterministic stage, deal-value, and lead-source mapping suggestions with high/medium/low confidence, visible evidence, editable selections, and mandatory operator confirmation.

**Verified workflow boundary:** authenticated CSV inspection and deterministic report generation have previously been exercised through the published workspace and deployed read-only Go API. The API exposes no CRM writes or outbound actions. Current automated checks cover Go tests, vet, CLI/API builds, and workspace JavaScript syntax; they do not replace real-browser manual QA.


## Maintenance review — 2026-11-27

Reconciled milestone checkboxes with the current implementation. Fixture-backed evaluation, fake-provider model-loop tests, the reproducible CLI demo, and authenticated live API report generation are complete. The live provider-backed smoke test remains open for v0.4; three workspace screenshots are now committed and embedded in the README. Automated fake-provider tests do not satisfy the live-provider release gate.


## Live provider validation update — 2026-12-01

The manual GitHub Actions smoke test was dispatched from `main` with model `gpt-4.1-mini`. The workflow confirmed the `OPENAI_API_KEY` secret was configured and reached the OpenAI API. The request failed with HTTP 429 because the API account has no credits remaining. The live model/tool round-trip is therefore **attempted but blocked by billing**, not passed. No code change or paid usage is required to continue using the no-key CLI demo, automated fake-provider tests, or deployed read-only workspace. Resume this release gate only if API credits become available.


## Maintenance follow-up — 2026-12-20

- [x] Retain the current read-only Sales Operations workflow and default-deny tool permission model.
- [ ] Re-run the provider smoke test only when API credits are available; paid provider use is not required for deterministic demos or tests.
- [ ] Keep conversation persistence, durable approvals, scheduled workflows, and production security review as future milestones.
- [ ] Continue to distinguish authenticated deterministic tool verification from a live model/provider cycle.


## Maintenance review — 2026-12-21

- Reviewed the current Go CLI, bounded agent loop, OpenAI Responses adapter, HTTP API, Render configuration, and CI workflow.
- Current `main` CI, Go tests, `go vet`, CLI build, workspace JavaScript syntax check, and API build are passing on `52e8a415`.
- The deployed Sales Operations endpoints remain bearer-protected and read-only; the live model/provider round-trip remains blocked by API account credits, while deterministic tools and fake-provider tests remain available.
- Two GitHub Actions dependency update PRs remain open for review. No dependency PR was merged and no production service configuration or data was changed.
- No additional application-code change was justified by this review; retain the bounded tool surface rather than adding complexity.

## Maintenance review — 2026-12-25

- Confirmed the latest `main` CI run (#218) and Pages deployment run (#89) passed on commit `c7377e9`.
- The live provider-backed model/tool validation remains outstanding because the last recorded attempt reached the OpenAI API but was blocked by unavailable account credits; no new paid attempt was made.
- Dependency update PRs #24 and #25 remain open for review and were not merged.
- No additional application-code change was justified; retain the read-only workflow and default-deny permission boundaries.


## Maintenance review — 2026-12-27

- Restricted the OpenAI provider endpoint to the official API destination; endpoint selection is no longer exposed as a public provider setting.
- Preserved local HTTP test-server coverage through package-internal test configuration and added a constructor regression test for the default endpoint.
- Kept the live provider smoke test blocked pending available API credits; no paid request or production configuration change was made.


## Maintenance review — 2026-12-28

- Reconciled the current-direction summary with the committed portfolio screenshots and deterministic CSV mapping milestone; removed the stale statement that screenshots are still a future priority.
- Added [docs/MANUAL_QA.md](docs/MANUAL_QA.md) as a structured browser, mapping, report, responsive, and accessibility test plan. The checklist is prepared, but no manual browser QA is claimed as complete.
- The live provider-backed model/tool smoke test remains blocked pending available OpenAI API credits. No paid provider request, production configuration change, or customer-data operation was made.


## Maintenance review — 2026-12-29

- [x] Verify current `main` commit `a6297d69778ae3dece6d3b105eab1a35345e7bd1` passed Go CI [run #246](https://github.com/matteojose3112-bit/agentforge/actions/runs/52424382837).
- [x] Verify GitHub Pages deployment [run #117](https://github.com/matteojose3112-bit/agentforge/actions/runs/52424381692) succeeded for the same commit.
- [x] Keep the guided-workspace manual QA checklist available at `docs/MANUAL_QA.md`.
- [ ] Complete and record manual browser, CSV upload/mapping, keyboard, responsive, and accessibility checks.
- [ ] Complete a live provider-backed model/tool cycle only when valid OpenAI API credits are available; the last recorded attempt was blocked by HTTP 429 due to unavailable credits.

The Go CI and Pages deployment do not substitute for manual workspace QA or live provider validation. The API remains read-only and bounded by default-deny tool permissions.
