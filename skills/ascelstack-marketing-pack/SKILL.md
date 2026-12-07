---
name: ascelstack-marketing-pack
description: Plan and review marketing campaigns, build acquisition and retention funnels, write conversion copy, and generate social media audit reports. Use for marketing strategy, channel selection, buyer research, campaign assets, SEO, paid media, SaaS growth, local businesses, KPI analysis, Instagram or LinkedIn audits, cross-channel social reports, or AscelStack workflow JSON.
license: MIT
metadata:
  author: AscelStack
  version: "1.1.0"
---

# AscelStack Marketing Pack

## Scope

Use the bundled playbooks to produce a plan, draft, audit, measurement model, or workflow file. The pack runs in the agent workspace with the context and files the requester provides. All playbooks are references within this skill.

## Select a playbook

| User need | Start here |
| --- | --- |
| Overall marketing or 90-day CMO plan | [CMO strategy](references/playbooks/ascelstack-cmo-strategy/guide.md) |
| Channel mix, budgets, and campaign tests | [Channel portfolio](references/playbooks/ascelstack-channel-portfolio/guide.md) and [Campaign operations](references/playbooks/ascelstack-campaign-operations/guide.md) |
| Customer evidence and market sizing | [Market diagnosis](references/playbooks/ascelstack-market-diagnosis/guide.md) |
| Copy, persuasion, or conversion assets | [Conversion content](references/playbooks/ascelstack-conversion-content/guide.md). Bring in [Copywriting](references/upstream/copywriting/guide.md) for landing pages or [Marketing psychology](references/upstream/marketing-psychology/guide.md) for buyer behavior. |
| Audit Instagram, LinkedIn, or other social channels | [Social media audit](references/playbooks/ascelstack-social-media-audit/guide.md), [report template](references/playbooks/ascelstack-social-media-audit/report-template.md), [Instagram](references/upstream/instagram-organic/guide.md), and [LinkedIn](references/upstream/linkedin-organic/guide.md) |
| Track performance or plan an experiment | [Marketing measurement](references/playbooks/ascelstack-marketing-measurement/guide.md) |
| Importable workflow JSON | [Visual funnel builder](references/playbooks/ascelstack-visual-funnel-builder/guide.md) and its [schema](references/playbooks/ascelstack-visual-funnel-builder/references/workflow-schema.json) |
| Other marketing or AscelStack tasks | [Complete playbook index](references/index.md) |

## Execute

1. Establish the decision, offer, audience, market, budget and timeframe. Use provided inputs first. If a missing value can change the decision, state the assumption and its impact or ask for that specific value.
2. Apply the selected playbook to the requested deliverable. When several playbooks overlap, use the more specific playbook for channel or format details and preserve the shared objective and budget. Resolve suggested handoffs by locating the relevant playbook in the index.
3. Tie each recommendation to its audience, evidence, stage, and next action. For a plan, include owners, timing, costs and measurable outcomes. For copy, give the requested asset and flag claims that need evidence. For analytics, distinguish observed inputs from forecast assumptions.
4. For workflow JSON, use the bundled schema and check unique IDs, node and edge relationships, and references before delivery. Use catalogue slugs in workflow skill nodes when the target importer expects them. These slugs identify playbooks for the workflow and require no additional installation.
5. Reconcile budgets and calculations. Clarify the report period and denominators. Give the requester a clear decision, any material assumptions, and a way to verify results.

Use supplied assets and authorized data. Obtain authorization before sending messages, publishing content, changing campaign settings, or spending money. Minimize personal data in examples and deliverables.
