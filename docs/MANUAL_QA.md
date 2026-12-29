# AgentForge guided workspace — manual QA checklist

This checklist is for a human browser pass against the published GitHub Pages workspace. It is a test plan, not evidence that the checks have passed.

## Before starting

- [ ] Open the [published AgentForge workspace](https://matteojose3112-bit.github.io/agentforge/) in a current desktop browser.
- [ ] Record the date, browser/version, operating system, viewport size, and whether the workspace is in local-demo or connected-API mode.
- [ ] Use only the repository's synthetic CRM sample data. Do not upload client or other personal data.
- [ ] If testing connected-API mode, use an authorized bearer token locally in the workspace connection panel. Do not paste tokens into notes, screenshots, issue reports, or this checklist.
- [ ] Keep the API read-only; do not attempt CRM writes or other external actions.

## CSV upload and inspection

- [ ] Upload the synthetic CRM CSV and confirm the file name and column headers are displayed.
- [ ] Confirm row/column counts and per-column inspection evidence appear without a page error.
- [ ] Try a malformed or unsupported file and confirm the workspace shows a useful error and remains usable.
- [ ] Try an empty CSV or header-only CSV and confirm the empty-data state is understandable.

## Mapping suggestions and operator control

- [ ] Confirm likely opportunity-stage, deal-value, and lead-source columns receive suggestions where the headers/sample values support them.
- [ ] Check that each suggestion shows its confidence level and a concise evidence/rationale explanation.
- [ ] Confirm low-confidence suggestions are not silently preselected.
- [ ] Use a CSV where two mappings could plausibly compete for one column; confirm the conflict is made visible and the ambiguous suggestion is downgraded rather than silently accepted.
- [ ] Manually change each mapping and confirm the selected values remain editable.
- [ ] Confirm the report cannot proceed until the operator explicitly reviews and confirms the mappings.

## Report generation and results

- [ ] Complete the mapping confirmation flow and generate the read-only sales operations report.
- [ ] Confirm the report displays the expected pipeline metrics, data-quality signals, observations, and follow-up priorities.
- [ ] Compare the output with the documented synthetic fixture expectations in [Sales Operations evaluation](SALES_OPS_EVALUATION.md).
- [ ] Confirm the report does not claim unsupported causes, forecasts, or actions and does not modify source data.
- [ ] Return to the mapping step, change a field, and confirm the report flow reflects the revised mapping.

## Connection and failure handling

- [ ] In connected-API mode, confirm a valid authorized connection can inspect and generate a report.
- [ ] Confirm missing/invalid authorization produces a clear failure state without exposing the token.
- [ ] Confirm switching to local-demo mode is clearly identified and does not imply that the Go API was called.
- [ ] Confirm a failed request can be retried or the user can recover without refreshing into a broken state.

## Responsive and accessibility pass

- [ ] Repeat the core upload → map → confirm → report flow at desktop, tablet, and mobile viewport widths.
- [ ] Check for clipped content, horizontal overflow, unreadable tables, and controls that are difficult to use.
- [ ] Complete the flow using only the keyboard; verify visible focus and logical tab order.
- [ ] Check form labels, button names, status/error announcements, contrast, and zoom at 200%.
- [ ] Check the browser console for uncaught errors during the core flow.

## Record results

For each item, record **Pass**, **Fail**, or **Not tested**, plus a concise note. Capture screenshots only with synthetic data and with credentials/tokens fully absent. File actionable defects with browser/version, viewport, reproduction steps, expected behavior, actual behavior, and sanitized console output.

Do not mark the manual QA gate complete until the browser pass is actually performed and its results are recorded. This checklist does not replace the separate live provider-backed model/tool smoke test, which remains blocked pending available API credits.
