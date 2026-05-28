---
name: gtm-ab-testing-tracker
description: "Company-agnostic GTM A/B Testing Tracker for go-to-market engineers, growth engineers, marketing engineers, RevOps engineers, product marketers, lifecycle teams, and experimentation operators. Use for: designing GTM experiments, building experiment registries, creating tracker schemas, defining metrics and guardrails, QAing event instrumentation, interpreting A/B test results, documenting learnings, and adapting experimentation workflows across SaaS, fintech, healthcare, AI/agentic, marketplace, consumer, enterprise, and platform companies."
---

# GTM A/B Testing Tracker

Use this skill to create, audit, or operate an **open-source-ready GTM experimentation tracker** that helps teams run trustworthy A/B, A/B/N, holdout, quasi-experimental, funnel, campaign, lifecycle, pricing, activation, conversion, and retention tests. Treat **GTM** as **go-to-market** by default. If the user clearly means **Google Tag Manager**, use the instrumentation and QA sections while asking for the container, `dataLayer`, consent mode, and analytics destination details.

## Core Workflow

Follow this workflow whenever the user asks for a GTM A/B tracker, experiment plan, tracking sheet, launch checklist, or readout.

| Step | Action | Output |
| --- | --- | --- |
| 1 | Clarify the business lever, customer problem, and experiment type. | A short experiment brief with scope and owner. |
| 2 | Classify the experiment using `references/experiment-taxonomy.md`. | Experiment category, randomization unit, channel, and risk tier. |
| 3 | Select metrics using `references/metric-library.md`. | Primary metric, secondary metrics, guardrails, and diagnostic metrics. |
| 4 | Create or update the tracker using `templates/tracker-schema.csv`. | A structured tracker schema that can be copied into Sheets, Airtable, Notion, Linear, Jira, or a warehouse table. |
| 5 | Draft the experiment card using `templates/experiment-card.md`. | A pre-launch document with hypothesis, exposure, telemetry, QA, and decision rule. |
| 6 | Evaluate implementation readiness. | A launch checklist covering targeting, logging, consent, analytics, SEO, compliance, rollback, and monitoring. |
| 7 | Produce a results readout using `templates/results-readout.md`. | Decision, evidence, caveats, and reusable learning. |

Do not let the tracker become a vanity dashboard. Always connect each experiment to a **growth lever**, a **customer or buyer problem**, a **measurable behavior**, and a **decision that will change after the test**.

## Tracker Design Rules

Create trackers that are vendor-neutral and company-agnostic. Avoid assuming a specific stack such as Segment, Amplitude, GA4, Mixpanel, Snowflake, HubSpot, Salesforce, Marketo, Optimizely, LaunchDarkly, Statsig, Eppo, VWO, Google Ads, Meta Ads, or Google Tag Manager unless the user provides one. Instead, name abstract system roles such as **experiment platform**, **event pipeline**, **warehouse**, **CRM**, **marketing automation**, **ad platform**, **billing system**, and **BI layer**.

Every tracker must include these sections.

| Section | Required Content |
| --- | --- |
| Experiment identity | Experiment ID, name, owner, pod, status, risk tier, dates, decision date, and links to implementation tickets. |
| Strategy | Business lever, audience, customer problem, hypothesis, expected belief update, and decision to be made. |
| Design | Control, treatment variants, randomization unit, targeting, eligibility, exposure trigger, allocation, holdout logic, and overlap policy. |
| Measurement | Primary metric, secondary metrics, guardrails, diagnostics, data sources, event names, metric definitions, MDE, sample size, and power assumptions. |
| Implementation | Channel, surface, feature flag or campaign ID, tracking spec, QA owner, consent/privacy checks, SEO checks, rollback owner, and alert thresholds. |
| Results | Lift, confidence interval, p-value or posterior probability if used, sample size, power status, segment notes, health checks, decision, and follow-up experiments. |
| Learning library | What changed in team belief, where the learning applies, where it does not apply, and whether to reuse, scale, retest, or archive. |

## Experiment Intake Standard

Require complete intake before recommending launch. If inputs are missing, generate a draft with assumptions and mark each assumption as **needs confirmation**.

| Field | Standard |
| --- | --- |
| Hypothesis | Write as: “If we change X for audience Y, then behavior Z will improve because reason R.” |
| Growth lever | Use acquisition, activation, conversion, monetization, retention, expansion, referral, sales velocity, pipeline quality, cost efficiency, onboarding, or trust/safety. |
| Customer problem | State the user, buyer, seller, developer, patient, member, merchant, advertiser, analyst, or operator pain being solved. |
| Decision | State exactly what will be shipped, stopped, scaled, rolled back, or investigated based on results. |
| Randomization unit | Prefer the unit that receives the experience: visitor, account, workspace, user, lead, opportunity, merchant, clinician, device, geography, or session. |
| Exposure trigger | Log exposure only when the subject could actually perceive or be affected by the treatment. |
| Primary metric | Choose one main decision metric. Use additional metrics as secondary or guardrail metrics. |
| Guardrails | Protect revenue, trust, compliance, retention, latency, deliverability, unsubscribe rate, complaint rate, error rate, CAC, sales quality, and user experience as applicable. |

## GTM Engineer Implementation Checks

For each experiment, check the engineering implementation before analysis. GTM engineers often own the connective tissue between campaign surfaces, product surfaces, analytics, CRM, enrichment, billing, and routing systems; the tracker must capture those dependencies explicitly.

| Area | Checks |
| --- | --- |
| Assignment | Confirm deterministic assignment, stable bucketing, correct allocation, no accidental re-randomization, and no cross-device contamination when identity resolution matters. |
| Exposure logging | Confirm exposure events fire once per meaningful exposure, include experiment ID and variant, and are joined to downstream events. |
| Event schema | Confirm names, properties, timestamps, IDs, consent state, channel, campaign, audience, and variant fields are documented. |
| Funnel integrity | Confirm all funnel steps are captured from impression to conversion, revenue, sales qualification, retention, or expansion outcome. |
| CRM and RevOps | Confirm lead routing, lifecycle stage, campaign membership, attribution fields, sales notifications, and opportunity creation do not bias one variant. |
| Marketing automation | Confirm email, push, SMS, webhook, frequency cap, suppression, unsubscribe, deliverability, and consent rules are variant-safe. |
| Paid media | Confirm budget pacing, learning-phase effects, audience overlap, attribution windows, and creative IDs are trackable. |
| SEO and web | For URL tests, use temporary redirects and canonical handling; avoid cloaking; remove test artifacts after conclusion. |
| Compliance | For healthcare, fintech, children, employment, lending, insurance, public sector, or regulated AI, require privacy, consent, fairness, and audit notes. |
| Rollback | Define the person, trigger, rollback mechanism, and monitoring window before launch. |

## Analysis Guardrails

Do not overclaim from weak evidence. Report whether the experiment was randomized, quasi-experimental, sequential, observational, or directional. If randomization is not feasible, label the result as **causal-limited** and suggest alternatives such as geo holdout, synthetic control, matched cohort, difference-in-differences, interrupted time series, or phased rollout.

Always check for experiment health issues before interpreting lift.

| Health Check | Why It Matters |
| --- | --- |
| Sample ratio mismatch | Indicates assignment, eligibility, bot, consent, or logging problems. |
| Flicker or contamination | Occurs when subjects switch variants or receive multiple experiences. |
| Underpowered result | Prevents confident detection of meaningful effects. |
| Novelty or fatigue | Can inflate or suppress early results. |
| Concurrent experiments | Can distort results through interaction effects. |
| Seasonality or campaign shocks | Can bias before/after comparisons and low-traffic tests. |
| Metric instrumentation bug | Can create false wins or false losses. |
| Multiple comparisons | Increases the chance of false positives when many variants, metrics, or segments are tested. |

## Industry Adaptation

Keep the tracker company-agnostic, but adapt language, guardrails, and risks to the user’s domain.

| Domain | Typical GTM Experiments | Extra Guardrails |
| --- | --- | --- |
| B2B SaaS | Landing pages, trials, demos, pricing pages, onboarding, lifecycle emails, PLG prompts, sales routing. | Lead quality, sales acceptance, churn, expansion, support load, deliverability. |
| Fintech | KYC flows, checkout, card onboarding, pricing, trust messaging, risk prompts. | Fraud, regulatory compliance, adverse action, complaints, chargebacks, authorization rate. |
| Healthcare | Patient acquisition, appointment booking, portal onboarding, care navigation, payer messaging. | HIPAA/privacy, clinical safety, accessibility, consent, patient trust, equity. |
| AI and agentic products | Agent onboarding, prompt templates, usage nudges, model routing, automation approvals. | Safety, hallucination risk, human review, cost per task, latency, escalation rate. |
| Marketplace | Buyer/seller activation, pricing, incentives, search ranking, trust badges. | Marketplace balance, liquidity, cancellations, fraud, seller quality, buyer retention. |
| Consumer subscription | Paywalls, bundles, recommendations, cancellation save flows, lifecycle offers. | Retention, refund rate, content engagement, complaint rate, platform policy. |
| Enterprise platform | Admin onboarding, integration setup, seat expansion, procurement flows, security messaging. | Account-level contamination, sales cycle length, security review friction, support tickets. |

## Output Style

When creating tracker content for a user, prefer concise Markdown tables with implementation-ready fields. Avoid long theory unless the user asks for education. When producing an open-source artifact, include clear assumptions, vendor-neutral terms, and examples that work across startups, mid-market companies, and large enterprises.

## References

Use these sources as background for the skill’s assumptions when needed:

| Source | Why It Matters |
| --- | --- |
| Netflix TechBlog, “What is an A/B Test?” | Random assignment, causal inference, control/treatment design, and metric interpretation. |
| Airbnb Engineering, “Designing Experimentation Guardrails” | Guardrail metrics, escalation thresholds, and launch governance. |
| Google Search Central, “Minimize A/B testing impact in Google Search” | SEO-safe web experiment implementation. |
| Amplitude, “Change the Way You Approach Experiments with This 7-Step Framework” | Growth-lever alignment and learning-oriented experimentation. |
| Optimizely, “A/B Testing” | General A/B workflow and GTM use cases. |
| Microsoft Research ExP | Trusted, low-friction experimentation embedded into engineering workflows. |
| LinkedIn Engineering XLNT | Scalable experiment registry, reporting, segmentation, and metric ownership. |
| Uber Engineering XP | Experiment health checks, metric types, statistical engine, and power considerations. |
