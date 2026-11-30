```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-pipeline-stage-exit-criteria-gatekeeper`  
**Publisher:** dhRobin Systems (`https://dhrobinsystems.com`)

## 1. Educational & Architectural Purpose

Use at your own risk. The code, workflows, configurations, and documentation provided in this repository (`n8n-hubspot-pipeline-stage-exit-criteria-gatekeeper`) are provided for educational and architectural demonstration purposes only. They are not guaranteed to fit every organizational process, CRM schema, or compliance requirement out of the box.

## 2. No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including but not limited to loss of data, revenue, pipeline records, reputation, or business interruption—resulting from the use, misuse, modification, or deployment of these scripts, workflows, or examples. All materials are provided "AS IS" and "AS AVAILABLE," without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement.

## 3. CRM Data, Pipeline Mutation & Alerting Risks

CRM and revenue operations automation carries inherent operational risks:
- **Unexpected Stage Mutations:** Misconfigured stage mappings, internal stage IDs, or fallback stages can revert or alter deal stages unexpectedly.
- **Property & Association Overwrites:** Incorrect property mappings or stale API payloads can cause misinterpretation of deal readiness or unintended record changes.
- **API Rate Limits & Webhook Storms:** High-volume bulk updates in HubSpot can trigger concurrent webhook deliveries, API rate-limit throttling (`429`), or transient errors (`5xx`).
- **Notification Noise & Routing Errors:** Misconfigured Slack channels, missing owner mappings, or broad rule triggers can send noisy or inaccurate alerts to sales representatives or channels.

Always verify write/mutation behavior, run in dry-run mode (`GATEKEEPER_DRY_RUN=true`), and test thoroughly with synthetic records (such as `zzz_TEST_`) in a non-production or sandbox environment before enabling live mutations against production CRM records or live notification channels.

## 4. User Compliance & Operational Responsibility

You are solely responsible for:
- Compliance with all applicable laws, regulations, and contractual obligations, including data-protection and privacy frameworks (such as GDPR, CCPA, and CASL).
- Compliance with workplace, labor, and employee-monitoring laws or internal policies that may apply to automated rep notifications or pipeline enforcement.
- Respecting API rate limits, webhook security requirements, and the Terms of Service of HubSpot, Slack, n8n, and any connected third-party services.
- Securing credentials, tokens, webhooks, and environment variables, and never committing secrets to source control.
- Performing thorough validation, backup/recovery planning, and staged rollout prior to production deployment.