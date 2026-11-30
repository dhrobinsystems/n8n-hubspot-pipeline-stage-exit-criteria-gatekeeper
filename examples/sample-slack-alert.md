:rotating_light: *Deal Stage Gatekeeper Alert — zzz_TEST_Northwind_Rollout* (`ID: 100042`)
*Owner:* Jordan Sample (`rep@example.invalid`)
*Action:* [DRY-RUN / NO MUTATION] Would revert from `presentationscheduled` to `qualifiedtobuy`.
*Missing Exit Criteria (Discovery / Scoping Complete):*
• *MISSING_DECISION_MAKER* (`associations.contacts / decision_maker_confirmed`): No Decision Maker contact associated or confirmed on deal.
• *INVALID_NEXT_STEP_DATE* (`hs_next_step`): Next Step must include a future YYYY-MM-DD date (Next step date '2026-10-15' is in the past or today).
• *INSUFFICIENT_DISCOVERY_NOTES* (`discovery_notes`): Discovery Notes must be at least 25 characters (current length: 10).