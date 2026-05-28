# GTM A/B Testing Tracker System Skill

A company-agnostic, open-source-ready **GTM A/B Testing Tracker** skill for go-to-market engineers, growth engineers, marketing engineers, RevOps teams, lifecycle teams, product marketers, and experimentation operators.

This repository contains a readable Markdown version of the skill plus reusable references and templates for designing, tracking, QAing, analyzing, and documenting GTM experiments across industries such as SaaS, fintech, healthcare, AI and agentic products, marketplaces, consumer subscriptions, enterprise platforms, and regulated environments.

## What This Skill Helps With

The skill helps an AI agent or human operator create a rigorous GTM experimentation system instead of a vanity dashboard. It connects every experiment to a **growth lever**, a **customer or buyer problem**, a **measurable behavior**, and a **decision that will change after the test**.

| Capability | Description |
| --- | --- |
| Experiment registry design | Define fields for experiment identity, owner, status, dates, risk tier, and decision history. |
| GTM experiment planning | Create hypothesis-led experiment cards for landing pages, lifecycle campaigns, pricing, checkout, onboarding, sales routing, and product-led growth. |
| Metrics and guardrails | Select primary metrics, secondary metrics, guardrails, diagnostics, sample-size assumptions, and health checks. |
| GTM engineering QA | Validate assignment, exposure logging, event schema, CRM sync, lifecycle automation, paid media attribution, SEO, privacy, and rollback readiness. |
| Result readouts | Interpret experiment outcomes, document caveats, identify invalid tests, and preserve reusable learning. |
| Industry adaptation | Adapt the tracker for SaaS, fintech, healthcare, AI/agentic, marketplaces, consumer, enterprise, and platform companies. |

## Repository Structure

```text
gtm-ab-testing-tracker-skill/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
└── skill/
    ├── SKILL.md
    ├── references/
    │   ├── experiment-taxonomy.md
    │   └── metric-library.md
    └── templates/
        ├── experiment-card.md
        ├── results-readout.md
        └── tracker-schema.csv
```

## Quick Start

To use the skill manually, open [`skill/SKILL.md`](skill/SKILL.md) and follow the workflow. To use the tracker assets directly, copy [`skill/templates/tracker-schema.csv`](skill/templates/tracker-schema.csv) into Google Sheets, Airtable, Notion, a warehouse table, or an internal experiment registry.

| File | Purpose |
| --- | --- |
| [`skill/SKILL.md`](skill/SKILL.md) | Main skill instructions and workflow. |
| [`skill/references/experiment-taxonomy.md`](skill/references/experiment-taxonomy.md) | GTM experiment types, risk tiers, randomization guidance, and status model. |
| [`skill/references/metric-library.md`](skill/references/metric-library.md) | Primary, secondary, guardrail, and diagnostic metrics by funnel and industry. |
| [`skill/templates/experiment-card.md`](skill/templates/experiment-card.md) | Pre-launch experiment planning template. |
| [`skill/templates/results-readout.md`](skill/templates/results-readout.md) | Post-test analysis and decision template. |
| [`skill/templates/tracker-schema.csv`](skill/templates/tracker-schema.csv) | Copy-ready tracker schema for spreadsheet or database setup. |

## Example Use Cases

This skill is designed to support GTM experimentation in many company contexts. A B2B SaaS team can use it to test demo conversion and lead quality. A fintech team can use it to test onboarding while protecting fraud and compliance guardrails. A healthcare team can use it to test appointment booking while preserving consent, accessibility, and patient trust. An AI or agentic product team can use it to test activation prompts while monitoring safety, latency, human override, and cost per task.

| Company Type | Example Experiment | Important Guardrails |
| --- | --- | --- |
| SaaS | Pricing-page proof module to improve demo requests. | Lead quality, sales acceptance, churn, support load. |
| Fintech | KYC onboarding copy to improve completion. | Fraud, complaints, regulatory review, chargebacks. |
| Healthcare | Appointment-booking flow to improve scheduling. | Consent, privacy, accessibility, clinical safety. |
| AI / agentic | Agent onboarding prompt to improve first successful task. | Unsafe output, hallucination reports, latency, cost. |
| Marketplace | Trust badge to improve buyer conversion. | Seller quality, disputes, marketplace balance. |
| Enterprise | Integration setup flow to improve activation. | Account contamination, support tickets, security review friction. |


## Suggested Repository Topics

Use these GitHub topics to make the repository discoverable: `gtm`, `ab-testing`, `experimentation`, `growth-engineering`, `marketing-engineering`, `revops`, `analytics`, `product-led-growth`, `go-to-market`, `experiment-tracker`.

## License

This repository is provided under the MIT License. See [`LICENSE`](LICENSE) for details.
