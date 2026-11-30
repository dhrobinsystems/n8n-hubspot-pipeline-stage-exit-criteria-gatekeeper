# n8n HubSpot Pipeline Stage Exit Criteria Gatekeeper

Inspects HubSpot deal stage transitions in real time against stage-specific required properties and contact associations, reverting non-compliant deals and notifying the deal owner in Slack.

```mermaid
flowchart LR
  A["Webhook: HubSpot Deal Stage Change"] --> B["Code: Normalize Stage Event"]
  B --> C["Code: Load Gatekeeper Config"]
  C --> D["HTTP: Fetch HubSpot Deal & Contacts"]
  D --> E["Code: Evaluate Exit Criteria"]
  E --> F{"IF: Stage Exit Criteria Met?"}
  F -->|Yes| G["Code: Log Compliant Transition"]
  F -->|No| H{"IF: Live Revert Enabled?"}
  H -->|Live & Enabled| I["HTTP: Revert HubSpot Deal Stage"]
  H -->|Dry-Run / Disabled| J["Code: Simulate Deal Revert"]
  I --> K["Code: Merge Revert Outcome"]
  J --> K
  K --> L["HTTP: Lookup Deal Owner"]
  L --> M["Code: Format Slack Violation Alert"]
  M --> N["Slack: Send Rep Gatekeeper Notice"]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Sales pipelines often degrade when deals advance prematurely without verified buyer stakeholders, concrete next steps, or substantive discovery context. Relying solely on front-end form validation or human reminders creates inconsistent data and inaccurate forecast rollups.

| Engineering Dimension | Problem in Naive Automations | How This Gatekeeper Solves It |
| --- | --- | --- |
| **Reliability** | Unhandled HubSpot API 429/5xx errors or missing payloads halt the entire execution without context. | Error branches (`continueErrorOutput`) route fetch and revert failures to structured handlers instead of silently dropping events. |
| **Idempotency & Loops** | Reverting a deal stage (`PATCH /crm/v3/objects/deals/{id}`) can trigger another webhook event if not guarded by stage rule checks. | Fallback stages target earlier pipeline stages where fewer or no gatekeeper blocks apply, and dry-run defaults prevent accidental mutations. |
| **Safety Gates** | Going straight to live stage reversions risks disrupting active deals during rule tuning. | Defaults to `GATEKEEPER_DRY_RUN=true`, supports `GATEKEEPER_REVERT_ENABLED`, and allows filtering synthetic `zzz_TEST_` records. |
| **Observability** | Reps receive vague alerts without knowing which exact field or association failed inspection. | Evaluates each criterion independently and emits structured violation codes, field paths, and human-readable remediation details. |
| **Schema & Data Integrity** | Deals may lack contact associations, have past-due next step dates, or contain placeholder notes. | Validates contact associations (`associations.contacts`), parses `YYYY-MM-DD` future dates in `hs_next_step`, and enforces minimum lengths on `discovery_notes`. |
| **Failure Modes** | Missing deal owners or Slack delivery issues break the downstream notification step. | Uses `continueErrorOutput` on owner lookup and Slack dispatch so partial failures are isolated and logged cleanly. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[HubSpot Webhook POST]
          |
          v
[1. Code: Normalize Stage Event] (filters dealstage changes, standardizes fields)
          |
          v
[2. Code: Load Gatekeeper Config] (reads env flags & stage exit criteria map)
          |
          v
[3. HTTP: Fetch HubSpot Deal & Contacts] --(onError)--> [Code: Format Fetch Error]
          |
          v
[4. Code: Evaluate Exit Criteria] (checks contact, next step date, notes, amount)
          |
          v
[5. IF: Stage Exit Criteria Met?]
     |-- True  --> [6. Code: Log Compliant Transition]
     |-- False --> [7. IF: Live Revert Enabled?]
                        |-- True  --> [8. HTTP: Revert HubSpot Deal Stage] --\
                        |-- False --> [9. Code: Simulate Deal Revert] -------+
                                                                             |
                                                                             v
                                                              [10. Code: Merge Revert Outcome]
                                                                             |
                                                                             v
                                                              [11. HTTP: Lookup Deal Owner]
                                                                             |
                                                                             v
                                                              [12. Code: Format Slack Violation Alert]
                                                                             |
                                                                             v
                                                              [13. Slack: Send Rep Gatekeeper Notice]
```

### Mermaid Diagram

```mermaid
flowchart TD
  W["Webhook: HubSpot Deal Stage Change"] --> N1["Code: Normalize Stage Event"]
  N1 --> N2["Code: Load Gatekeeper Config"]
  N2 --> N3["HTTP: Fetch HubSpot Deal & Contacts"]
  N3 -->|Success| N4["Code: Evaluate Exit Criteria"]
  N3 -->|Error| E1["Code: Format Fetch Error"]
  N4 --> N5{"IF: Stage Exit Criteria Met?"}
  N5 -->|Compliant| N6["Code: Log Compliant Transition"]
  N5 -->|Non-Compliant| N7{"IF: Live Revert Enabled?"}
  N7 -->|Yes| N8["HTTP: Revert HubSpot Deal Stage"]
  N7 -->|No| N9["Code: Simulate Deal Revert"]
  N8 --> N10["Code: Merge Revert Outcome"]
  N9 --> N10
  N10 --> N11["HTTP: Lookup Deal Owner"]
  N11 --> N12["Code: Format Slack Violation Alert"]
  N12 --> N13["Slack: Send Rep Gatekeeper Notice"]
```

### Stage-by-Stage Node Breakdown

1. **Triggers (`Webhook: HubSpot Deal Stage Change`)**: Listens on `POST /webhook/hubspot-deal-stage-gatekeeper` for HubSpot deal property-change events (`dealstage`). Uses `responseMode: "onReceived"` to return an immediate `200 OK` acknowledgment to HubSpot before downstream inspection completes.
2. **Config & Normalization (`Code: Normalize Stage Event`, `Code: Load Gatekeeper Config`)**: Handles both single-object and batch array webhook payloads, ignores non-`dealstage` mutations, normalizes `dealId`, `newStage`, and `previousStage`, and loads environment flags plus stage rules.
3. **Data Fetching & Extraction (`HTTP: Fetch HubSpot Deal & Contacts`, `HTTP: Lookup Deal Owner`)**: Queries HubSpot CRM v3 Deals (`GET /crm/v3/objects/deals/{dealId}`) with required deal properties and `contacts` associations, and resolves owner details (`GET /crm/v3/owners/{ownerId}`) when formatting notifications.
4. **Validation & Diffing (`Code: Evaluate Exit Criteria`, `IF: Stage Exit Criteria Met?`)**: Evaluates stage-specific exit requirements (`decision_maker`, `next_step_future`, `discovery_notes`, `amount_positive`) and computes `revertToStage` from `previousStage` or the rule's configured fallback stage.
5. **Mutation & Simulation (`IF: Live Revert Enabled?`, `HTTP: Revert HubSpot Deal Stage`, `Code: Simulate Deal Revert`, `Code: Merge Revert Outcome`)**: When `GATEKEEPER_DRY_RUN=false` and `GATEKEEPER_REVERT_ENABLED=true`, patches `dealstage` back via `PATCH /crm/v3/objects/deals/{dealId}`; otherwise records a simulated revert without mutating CRM data.
6. **Notification & Error Handling (`Code: Format Slack Violation Alert`, `Slack: Send Rep Gatekeeper Notice`, `Code: Format Fetch Error`)**: Formats actionable violation messages for Slack and isolates API errors cleanly.

## Prerequisites & Required Scopes / Credentials

### Required HubSpot Scopes & Credentials

Configure a HubSpot Private App or OAuth credential in n8n (`hubspotApi`, placeholder name `YOUR_HUBSPOT_CREDENTIAL`, ID `YOUR_HUBSPOT_CREDENTIAL_ID`) with:
- `crm.objects.deals.read`
- `crm.objects.deals.write`
- `crm.objects.contacts.read`
- `crm.schemas.deals.read`
- `crm.objects.owners.read` (for owner lookup)

### Required Slack Credential

Configure a Slack API credential (`slackApi`, placeholder name `YOUR_SLACK_CREDENTIAL`, ID `YOUR_SLACK_CREDENTIAL_ID`) with:
- `chat:write`
- `channels:read` or `groups:read` (as needed for target channel/conversation resolution)

### n8n Version & Runtime Settings

- Self-hosted or cloud **n8n v1.40+** with `executionOrder` set to `v1`.
- Environment variables configured in your n8n runtime (see `.env.example`).

### Pre-Run Checklist

- [ ] Confirm custom or standard deal properties exist in HubSpot (`hs_next_step`, `discovery_notes`, `decision_maker_confirmed`, `amount`, `dealstage`).
- [ ] Verify internal stage IDs in `Code: Load Gatekeeper Config` match your HubSpot deal pipeline stages (for example, `presentationscheduled`, `decisionmakerboughtin`, `contractsent`, `closedwon`).
- [ ] Keep `GATEKEEPER_DRY_RUN=true` during initial testing.
- [ ] Create synthetic test deals prefixed with `zzz_TEST_` and synthetic contact emails ending in `.invalid` (such as `rep@example.invalid`).

## Quick Start & Staged Go-Live Steps

### Step 1: Import the Workflow

1. Open n8n and import `workflow.json`.
2. Attach your `YOUR_HUBSPOT_CREDENTIAL` and `YOUR_SLACK_CREDENTIAL` credentials to the HTTP and Slack nodes.
3. Replace `YOUR_SLACK_CHANNEL_NAME` in `Code: Format Slack Violation Alert` and `Slack: Send Rep Gatekeeper Notice` with your target test channel or user DM target.

### Step 2: Dry-Run Verification (No CRM Mutations)

Ensure `GATEKEEPER_DRY_RUN=true` is set in your environment, then send a test webhook payload to your n8n webhook URL:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-deal-stage-gatekeeper" \
  -H "Content-Type: application/json" \
  -d '{
    "eventId": "evt-test-001",
    "subscriptionType": "deal.propertyChange",
    "propertyName": "dealstage",
    "propertyValue": "presentationscheduled",
    "previousValue": "qualifiedtobuy",
    "objectId": "100001",
    "portalId": "900001",
    "occurredAt": "2026-11-30T12:00:00.000Z"
  }'
```

Inspect the execution log to verify:
- `Code: Evaluate Exit Criteria` produces accurate `violations`.
- `IF: Live Revert Enabled?` routes to `Code: Simulate Deal Revert` (`revertApplied: false`, `simulated: true`).
- Slack receives the formatted dry-run alert without modifying the deal in HubSpot.

### Step 3: Controlled Sandbox / Test Deal Live Check

1. Create a test deal in HubSpot named `zzz_TEST_Pipeline_Gate_Check`.
2. Set `GATEKEEPER_DRY_RUN=false` and `GATEKEEPER_REVERT_ENABLED=true` in a staging/sandbox n8n instance.
3. Move `zzz_TEST_Pipeline_Gate_Check` into a gated stage while missing a required property (such as `discovery_notes` or a future `hs_next_step` date).
4. Confirm the deal reverts to `revertToStage` and Slack logs the violation.

### Step 4: Production Cutover

1. Activate the workflow in production after stakeholder sign-off.
2. Monitor execution logs for HTTP status codes, revert counts, and Slack delivery outcomes.
3. Clean up any `zzz_TEST_` records once verification is complete.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `GATEKEEPER_DRY_RUN` | `boolean` | `true` | When `true`, skips live HubSpot `PATCH` stage reversions and marks actions as simulated. |
| `GATEKEEPER_REVERT_ENABLED` | `boolean` | `true` | Master switch for stage reversion when `GATEKEEPER_DRY_RUN` is `false`. |
| `GATEKEEPER_SLACK_DM_ENABLED` | `boolean` | `true` | Controls Slack alert formatting/dispatch behavior in runtime configuration. |
| `GATEKEEPER_FALLBACK_STAGE` | `string` | `qualifiedtobuy` | Default stage ID used if `previousStage` is unavailable or matches `targetStage`. |
| `GATEKEEPER_TEST_PREFIX` | `string` | `zzz_TEST_` | Prefix used to identify synthetic test deals by `dealname`. |
| `GATEKEEPER_IGNORE_TEST_DEALS` | `boolean` | `false` | When `true`, bypasses evaluation for deals starting with `GATEKEEPER_TEST_PREFIX`. |
| `GATEKEEPER_DECISION_MAKER_ASSOC_TYPE` | `string` | `decision_maker` | Substring matched against contact association labels/types when checking decision-maker presence. |
| `GATEKEEPER_MAX_RETRIES` | `number` | `3` | Configured retry ceiling available to runtime config consumers. |
| `GATEKEEPER_RETRY_DELAY_MS` | `number` | `1000` | Base retry backoff delay in milliseconds available to runtime config consumers. |

## Data / Payload / Field / Assertion Reference

### Normalized Webhook Event Input

```json
{
  "dealId": "100001",
  "newStage": "presentationscheduled",
  "previousStage": "qualifiedtobuy",
  "portalId": "900001",
  "occurredAt": "2026-11-30T12:00:00.000Z"
}
```

### Stage Exit Criteria Rules & Assertions

| Rule Key | Evaluated Field / Association | Assertion Logic |
| --- | --- | --- |
| `decision_maker` | `associations.contacts`, `decision_maker_confirmed` | Passes if a contact association label/type matches `GATEKEEPER_DECISION_MAKER_ASSOC_TYPE`, `decision_maker_confirmed` is `"true"`, or at least one contact is associated with the deal. |
| `next_step_future` | `hs_next_step` | Extracts a `YYYY-MM-DD` date string and verifies that the end of that UTC day (`T23:59:59Z`) is strictly greater than `Date.now()`. |
| `discovery_notes` | `discovery_notes` | Trims whitespace and checks character length against the stage's `minDiscoveryNotesLength` (default `25` or `50`). |
| `amount_positive` | `amount` | Parses numeric value and verifies `!Number.isNaN(amountNum) && amountNum > 0`. |

### Exit Criteria Evaluation Output

```json
{
  "dealId": "100001",
  "dealName": "zzz_TEST_Acme_Expansion",
  "stageLabel": "Discovery / Scoping Complete",
  "targetStage": "presentationscheduled",
  "previousStage": "qualifiedtobuy",
  "currentStage": "presentationscheduled",
  "revertToStage": "qualifiedtobuy",
  "ownerId": "200001",
  "isTestDeal": true,
  "compliant": false,
  "skipped": false,
  "violations": [
    {
      "field": "hs_next_step",
      "code": "INVALID_NEXT_STEP_DATE",
      "message": "Next Step must include a future YYYY-MM-DD date (Missing hs_next_step value)."
    }
  ],
  "evaluatedAt": "2026-11-30T12:00:01.250Z"
}
```

## Error Handling, Rate Limits & Edge Cases

- **HTTP 401 / 403 (Authentication / Scopes)**: HubSpot rejects requests if the token lacks required scopes or has expired. Verify `YOUR_HUBSPOT_CREDENTIAL` scopes and re-authenticate in n8n.
- **HTTP 404 (Deal or Owner Not Found)**: If a webhook references a deleted deal or missing owner, `HTTP: Fetch HubSpot Deal & Contacts` routes to `Code: Format Fetch Error`, and `HTTP: Lookup Deal Owner` continues with fallback owner labels (`Deal Owner`, `rep@example.invalid`).
- **HTTP 429 (Rate Limits) & 5xx (Transient Errors)**: HubSpot enforces burst and rolling rate limits. Reduce webhook concurrency, stagger bulk stage updates in HubSpot, and monitor error branches.
- **Empty or Malformed Webhook Payloads**: `Code: Normalize Stage Event` skips non-`dealstage` events and entries missing `objectId` / `dealId` without throwing uncaught exceptions.
- **Concurrent Stage Transitions**: Rapid consecutive edits on the same deal may arrive out of order. Always inspect the live deal state returned by `GET /crm/v3/objects/deals/{dealId}` before reverting.
- **Rollback & Recovery**: If a deal is reverted unintentionally during rule updates, set `GATEKEEPER_DRY_RUN=true` immediately, restore the deal stage in HubSpot, and adjust `stageRules` in `Code: Load Gatekeeper Config`.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Webhook executes, but `Code: Normalize Stage Event` outputs 0 items | Event `propertyName` is not `dealstage` or `dealId`/`objectId` is missing | Confirm the HubSpot webhook subscription is subscribed to `deal.propertyChange` for `dealstage`. |
| `HTTP: Fetch HubSpot Deal & Contacts` fails with `403 Forbidden` | Missing `crm.objects.deals.read` or `crm.objects.contacts.read` scope | Add required scopes to your HubSpot Private App and refresh credentials. |
| `hs_next_step` fails even when text mentions a date | Date is not formatted as `YYYY-MM-DD` or is today/in the past | Standardize rep next steps to include a future `YYYY-MM-DD` date or update the date regex rule in `Code: Evaluate Exit Criteria`. |
| Deal does not revert in HubSpot when violations occur | `GATEKEEPER_DRY_RUN` is `true` or `GATEKEEPER_REVERT_ENABLED` is `false` | Set `GATEKEEPER_DRY_RUN=false` and `GATEKEEPER_REVERT_ENABLED=true` in environment variables after testing. |
| Slack node errors on channel lookup | Channel name is invalid or bot lacks access to private channel | Use a valid channel name/ID in `YOUR_SLACK_CHANNEL_NAME` and invite the Slack app to the channel. |

## Repository Layout

```text
n8n-hubspot-pipeline-stage-exit-criteria-gatekeeper/
├── workflow.json              # Importable n8n workflow definition
├── README.md                  # Engineering documentation and architecture guide
├── DISCLAIMER.md              # Liability limitation and automation risk disclaimer
├── LICENSE                    # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md               # Version history in Keep a Changelog format
├── .env.example               # Environment variable template with safe placeholders
├── .gitignore                 # Git ignore rules for secrets, env files, and OS/IDE artifacts
└── examples/
    └── sample-output.md       # Sanitized sample evaluation, revert, and Slack alert outputs
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-pipeline-stage-exit-criteria-gatekeeper`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
