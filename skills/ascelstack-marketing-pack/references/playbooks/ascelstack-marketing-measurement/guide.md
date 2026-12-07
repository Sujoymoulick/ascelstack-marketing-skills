
# Marketing measurement

## Objective
Translate CAC, LTV, ROAS, ROI, CTR, CPC, CPL, CPA, MRR, ARR, churn, attribution, cohorts, revenue forecasts, A/B tests, CRO and dashboards into a decision, action plan and measurable review.

## Activation conditions
Use when the requester needs a plan, audit or decision involving CAC, LTV, ROAS, ROI, CTR, CPC, CPL, CPA, MRR, ARR, churn, attribution, cohorts, revenue forecasts, A/B tests, CRO and dashboards.

## Required context
Collect the offer, audience, market, objective, budget, baseline results, accountable owner and review period. Record missing data as assumptions.

## Prerequisites
Confirm access to approved evidence and clarify the decision that the result will support.

## Step-by-step execution
1. Define event owner, inclusion rules, data source and reporting period.
2. Reconcile spend, traffic and CRM conversions with attribution windows documented.
3. Compute CAC as spend divided by acquired customers and LTV using observed cohort gross margin.
4. Compute ROAS as attributed revenue divided by ad spend and ROI as net return divided by cost.
5. Use clicks divided by impressions for CTR and spend divided by clicks, leads or actions for CPC, CPL or CPA.
6. Normalize subscription value to MRR and annualize as ARR, with churn measured against period-start subscribers.
7. Forecast base, downside and upside and pre-register an A/B primary metric, sample and stop rule.

## Decision-making rules
Use dated observed evidence ahead of assumptions. When evidence is missing, compare downside and base estimates and recommend a bounded test. Escalate approvals before committing spend or contacting customers.

## Marketing frameworks
Apply the methods relevant to the decision: CAC, LTV, ROAS, ROI, CTR, CPC, CPL, CPA, MRR, ARR, churn, attribution, cohorts, revenue forecasts, A/B tests, CRO and dashboards. State why each selected method fits the market and data.

## Calculation formulas
CAC payback months = CAC ÷ average monthly gross profit per acquired account. Keep units and dates consistent. Mark division by zero or missing denominators as unavailable.

## Expected output
Provide a decision memo, evidence, prioritized actions, owners, cost estimates, metrics and review date.

## Structured output examples

```json
{
  "decision": "Marketing measurement",
  "worked_example": "₹3,000 CAC with ₹750 monthly gross profit yields four-month payback",
  "owner": "Confirm with requester",
  "assumptions": [],
  "next_review": "After the agreed measurement window"
}
```

## Quality validation checklist
- [ ] The decision answers the stated objective.
- [ ] Sources, time windows, assumptions and calculation inputs are traceable.
- [ ] Each action has an owner and measurable exit condition.
- [ ] The suggested spend fits the approved budget.

## Related skills
ascelstack-cmo-strategy

## Limitations
Historical outcomes and sample figures are illustrative. Small or biased samples require validation before rollout.

## Safety and privacy instructions
Use approved data with the minimum necessary identifiers. Avoid publishing or contacting people without authorization. Follow consent, platform and review requirements.
