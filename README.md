<p align="center">
  <img src="./assets/ascelstack-marketing.svg" width="670" alt="AscelStack Marketing Skills">
</p>

# AscelStack Marketing Skills

Give your AI coding agent **37 marketing playbooks in one installable Agent Skill**. Use the pack to turn a product, customer segment, and budget into a campaign, acquisition funnel, or revenue plan. It works inside the agent you already use, with no AscelStack account, app server, or database.

## Install

Open a terminal in the project where you want the skill. You need Node.js 22.20 or later and npm to run the installer.

```bash
npx --yes skills@1.10.1 add Sujoymoulick/ascelstack-marketing-skills --skill ascelstack-marketing-pack --yes
```

The Skills CLI can detect supported agents on your machine. Specify an agent to choose the destination explicitly.

**Google Antigravity**

```bash
npx --yes skills@1.10.1 add Sujoymoulick/ascelstack-marketing-skills --skill ascelstack-marketing-pack --agent antigravity --yes
```

**OpenAI Codex**

```bash
npx --yes skills@1.10.1 add Sujoymoulick/ascelstack-marketing-skills --skill ascelstack-marketing-pack --agent codex --yes
```

For Claude Code, Cursor, Gemini CLI, or another supported agent, use its [Skills CLI agent ID](https://github.com/vercel-labs/skills#supported-agents). Add `--global` for a user-level install where your agent supports it. For manual installation, copy the entire [skill folder](./skills/ascelstack-marketing-pack/) into your agent’s skill directory.

## Use it

Open the project in your coding agent and ask it to use **ascelstack-marketing-pack**. The agent reads the shared instructions, then loads the playbook that fits the task. If the skill does not appear immediately, reopen the workspace.

| Goal | Example prompt |
| --- | --- |
| Plan a launch | “Use ascelstack-marketing-pack to plan a 90-day launch for our invoicing SaaS. Compare two target segments and include owners, costs, and KPIs.” |
| Build an acquisition funnel | “Create a customer acquisition funnel for selling QR ordering software to restaurants in Kolkata with a ₹10,000 budget. Include channel allocations, conversion assumptions, and stage KPIs.” |
| Write conversion copy | “Draft landing-page copy, three ad hooks, and a follow-up email for this offer. Use only the proof points in my brief.” |
| Analyze performance | “Review this campaign export and explain where conversion drops. Reconcile CAC, ROAS, and payback using the supplied data, then propose a test.” |

For a visual workflow handoff, ask for workflow JSON using the [bundled schema](./skills/ascelstack-marketing-pack/references/playbooks/ascelstack-visual-funnel-builder/references/workflow-schema.json). The [Kolkata restaurant example](./skills/ascelstack-marketing-pack/references/playbooks/ascelstack-visual-funnel-builder/examples/restaurant-qr.json) shows the expected structure.

## What’s included

- **Strategy and research** — GTM and CMO planning, segmentation, positioning, market sizing, buyer research, and competitive analysis.
- **Audience and channels** — brand, SEO and AI search, social media, paid campaigns, conversion copy, retention, and referrals.
- **Sales and revenue** — lead qualification, sales enablement, agency pricing and proposals, SaaS acquisition, onboarding, and local marketing.
- **Measurement and operations** — experiments, dashboards and KPI definitions, executive reporting, marketing governance, and visual workflow JSON.

Start with the [skill instructions](./skills/ascelstack-marketing-pack/SKILL.md) or browse the [complete index of 37 playbooks](./skills/ascelstack-marketing-pack/references/index.md). The pack includes 32 AscelStack originals and five attributed upstream playbooks.

## Update or remove

```bash
npx --yes skills@1.10.1 update ascelstack-marketing-pack --project --yes
npx --yes skills@1.10.1 remove ascelstack-marketing-pack --yes
```

Use `--global` in place of `--project` when updating a global installation. Add `--global` when removing it.

## License and contributions

The original pack is [MIT licensed](./LICENSE). Imported materials retain their original licenses and source attribution. See [third-party notices](./THIRD_PARTY_NOTICES.md).

Open an issue for a broken link, a missing playbook, or an example that needs correction. For a new playbook, include the decision it supports, required inputs, verification steps, and a practical example.

### Review and merge

Contribute from a fork or a feature branch and open a pull request against `main`. Repository-wide ownership is assigned to [@Sujoymoulick](https://github.com/Sujoymoulick). The owner reviews and merges changes. Pushing new commits after approval requires a fresh review.

Maintainer-authored changes still go through pull requests. The owner can use GitHub’s pull-request-only bypass for their own changes because GitHub does not allow authors to approve their own pull requests. Review changes to skill instructions, reference files, dependencies, and installation commands before merging.
