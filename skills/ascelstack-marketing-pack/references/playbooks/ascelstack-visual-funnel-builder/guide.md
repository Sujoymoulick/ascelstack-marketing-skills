
# Visual Funnel Builder

## Objective
Produce a versioned, importable funnel and a concise decision memo covering audience, channel, budget, KPIs, assumptions, owners and rollout.

## Activation conditions
Use when a request asks for an acquisition, sales or retention workflow or AscelStack Studio JSON.

## Required context
Identify offer, region, audience, budget and currency, timeframe, sales capacity and desired conversion. Label assumptions when a baseline is missing.

## Prerequisites
Read [workflow-schema.json](references/workflow-schema.json) and [sample workflow](examples/restaurant-qr.json). Select skill slugs from the AscelStack registry.

## Step-by-step execution
1. Set one measurable objective and specify audience, marketing channel, budget and rollout dates in metadata.
2. Declare conversion assumptions and determine volume targets for each stage.
3. Create typed nodes with owners and positions. Use campaign notes for budget allocations and actions.
4. Connect unique ordered pairs of existing nodes. Use edge conditions after a Decision. List every agent skill node slug in skillDependencies.
5. Validate the final document against the bundled schema. Check IDs, parent relationships and dependencies using the rules below.

## Decision-making rules
Choose lower-cost tests when reach or baseline is uncertain. Compare competing channels on qualified results using the same attribution window. Ask for a decision when approval or resources are missing.

## Marketing frameworks
Use STP to define who enters the funnel, AIDA or TOFU/MOFU/BOFU to map the journey and a feedback loop for retention and referral.

## Calculation formulas
Expected conversions = reachable visits × product of conditional stage rates. Expected acquisition cost = assigned acquisition budget ÷ expected conversions.

## Expected output
Return one JSON object in a fenced JSON block and give its filename. Keep any explanatory memo outside the code block.

## Structured output examples
See [Kolkata QR ordering acquisition](examples/restaurant-qr.json) for an illustrative ₹10,000 campaign.

## Quality validation checklist
- [ ] Unique node and edge IDs, with edge endpoints referring to different existing nodes.
- [ ] All Agent skill nodes link to catalogue slugs also present in skillDependencies.
- [ ] Group children reference a Group ID, with child positions relative to that group.
- [ ] Stage assumptions reconcile with totals and the budget currency is explicit.
- [ ] Each implementation task has an owner and timeline.

## Related skills
ascelstack-cmo-strategy, ascelstack-marketing-measurement, ascelstack-qr-ordering-marketing

## Limitations
The workflow records a plan. Its targets are estimates and it requires operators to run campaigns.

## Safety and privacy instructions
Avoid exporting individual contact records, secrets or private company data. Ask for authorization before publishing a company workflow or executing a campaign.
