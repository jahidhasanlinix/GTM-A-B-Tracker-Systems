# GTM Experiment Taxonomy

Use this reference to classify a GTM experiment before building the tracker. Classification determines randomization, metrics, risk, QA, and interpretation.

## Experiment Types

| Type | When to Use | Preferred Randomization Unit | Notes |
| --- | --- | --- | --- |
| Web or landing page A/B | Testing copy, layout, proof, CTA, forms, pricing-page blocks, or trust messaging. | Visitor, user, account, or session. | Use stable visitor identity when outcomes occur after the session. |
| Campaign creative A/B | Testing ad creative, email copy, subject lines, push copy, direct mail, or sales sequence content. | Recipient, lead, account, audience cell, or campaign member. | Control budget, send time, deliverability, and audience overlap. |
| Funnel flow A/B | Testing signup, checkout, KYC, onboarding, booking, demo scheduling, or cancellation flows. | User, account, patient, merchant, or workspace. | Track all steps and downstream quality outcomes. |
| Pricing and packaging | Testing price display, plan order, bundles, discounts, trials, annual nudges, or paywall logic. | Visitor, account, workspace, subscription, or geography. | Add revenue, churn, refund, fairness, and sales-quality guardrails. |
| Lifecycle and retention | Testing onboarding emails, nudges, renewal messages, win-back, usage prompts, or expansion offers. | User, account, workspace, subscription, or cohort. | Include fatigue, unsubscribe, complaint, and retention guardrails. |
| Sales and RevOps | Testing lead routing, enrichment, qualification, SLA, sequence assignment, or sales assist workflows. | Lead, account, opportunity, sales territory, or rep cohort. | Avoid rep-level bias and ensure CRM stage definitions are stable. |
| Product-led growth | Testing in-product prompts, templates, activation checklists, AI-agent tasks, or integration setup. | User, workspace, account, or organization. | Watch contamination when users in one account collaborate. |
| Marketplace | Testing buyer/seller incentives, ranking, trust badges, fees, or inventory prompts. | Buyer, seller, listing, geography, or marketplace side. | Guard against marketplace imbalance and interference. |
| Geo or market holdout | Testing spend, offline campaigns, field marketing, territory changes, or market launches. | Geography, store, region, territory, or market. | Use matched markets, synthetic control, or difference-in-differences when randomization is limited. |
| Infrastructure or instrumentation | Testing routing, feature flags, tag deployments, event schemas, attribution logic, or API/backend changes. | Request, user, account, workspace, endpoint, or traffic shard. | Include telemetry validation, latency, error rate, and rollback checks. |

## Risk Tiers

| Risk Tier | Definition | Required Controls |
| --- | --- | --- |
| Low | Cosmetic, reversible, low-traffic, no sensitive data, minimal business risk. | Standard QA, exposure logging, primary metric, basic guardrail. |
| Medium | Affects conversion, lifecycle messaging, sales workflows, paid spend, checkout, pricing display, or onboarding. | Pre-launch review, rollback owner, CRM/event QA, sample-size plan, guardrails. |
| High | Affects regulated decisions, sensitive data, payments, lending, insurance, healthcare, employment, safety, AI autonomy, or large revenue surfaces. | Legal/privacy review, fairness/safety review, escalation path, audit log, conservative rollout, explicit stop criteria. |

## Randomization Guidance

| Context | Recommended Unit | Avoid |
| --- | --- | --- |
| Anonymous landing-page optimization | Visitor or browser identity. | Session-level assignment when returning visitors matter. |
| B2B buying committee | Account or workspace. | User-level assignment that exposes colleagues to different claims or prices. |
| CRM lead routing | Lead or account. | Rep-level changes without balancing territory and quality. |
| Marketplace incentives | Buyer, seller, listing, or geography depending on interference. | Randomizing one side while measuring the other without interference analysis. |
| Pricing and packaging | Account, visitor, or geography depending on business rules. | Showing inconsistent prices to the same buyer or account. |
| Healthcare or fintech | User, patient, account, or geography with compliance review. | Randomizing protected-class treatment without fairness and compliance review. |

## Status Model

| Status | Meaning |
| --- | --- |
| Idea | Proposed but not scoped. |
| Intake | Hypothesis, owner, metric, and design are being defined. |
| Design Review | Statistics, engineering, privacy, and business reviewers are checking readiness. |
| Build | Variants, instrumentation, and QA are being implemented. |
| QA | Assignment, exposure, events, metrics, and rollback are being validated. |
| Running | Experiment is live and monitored. |
| Paused | Experiment is temporarily stopped due to health, data, or business issues. |
| Readout | Results are being analyzed and documented. |
| Shipped | Winning or acceptable variant is deployed. |
| Rolled Back | Treatment is stopped due to negative impact, risk, or failed QA. |
| Archived | Learning is documented and no further action is planned. |
