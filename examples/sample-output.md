# Sample Output (`n8n-hubspot-pipeline-stage-exit-criteria-gatekeeper`)

All identifiers, names, emails, and channel targets below are synthetic test data for documentation purposes.

## 1. Non-Compliant Transition Evaluation & Simulated Revert (Dry-Run)

```json
{
  "dealId": "100042",
  "dealName": "zzz_TEST_Northwind_Rollout",
  "stageLabel": "Discovery / Scoping Complete",
  "targetStage": "presentationscheduled",
  "previousStage": "qualifiedtobuy",
  "currentStage": "presentationscheduled",
  "revertToStage": "qualifiedtobuy",
  "ownerId": "200015",
  "isTestDeal": true,
  "compliant": false,
  "skipped": false,
  "violations": [
    {
      "field": "associations.contacts / decision_maker_confirmed",
      "code": "MISSING_DECISION_MAKER",
      "message": "No Decision Maker contact associated or confirmed on deal."
    },
    {
      "field": "hs_next_step",
      "code": "INVALID_NEXT_STEP_DATE",
      "message": "Next Step must include a future YYYY-MM-DD date (Next step date '2026-10-15' is in the past or today)."
    },
    {
      "field": "discovery_notes",
      "code": "INSUFFICIENT_DISCOVERY_NOTES",
      "message": "Discovery Notes must be at least 25 characters (current length: 10)."
    }
  ],
  "revertApplied": false,
  "simulated": true,
  "revertedAt": "2026-11-30T14:05:12.400Z"
}