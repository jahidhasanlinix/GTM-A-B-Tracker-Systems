# GTM Experiment Metric Library

Use this reference when selecting primary, secondary, guardrail, and diagnostic metrics for a GTM A/B tracker. Choose one **primary decision metric** whenever possible, then add secondary metrics for interpretation and guardrails for safety.

## Metric Selection Principles

A metric must map to a decision. Do not include a metric merely because it is available. Prefer behavior-based metrics over vanity metrics, and prefer metrics that can be consistently joined to experiment exposure.

| Metric Role | Definition | Examples |
| --- | --- | --- |
| Primary metric | The main decision metric that determines whether to ship, scale, iterate, or stop. | Trial-to-paid conversion, qualified pipeline per visitor, checkout completion, activation rate. |
| Secondary metric | A supporting metric that explains where movement happened. | CTA click rate, form completion, demo booked rate, step-level drop-off, email reply rate. |
| Guardrail metric | A metric that should not degrade beyond a defined threshold. | Revenue, retention, unsubscribe rate, complaint rate, fraud, latency, support tickets, sales quality. |
| Diagnostic metric | A metric used to debug implementation and interpretation. | Exposure count, sample ratio, event volume, variant assignment rate, CRM sync success. |

## Funnel Metrics

| Funnel Stage | Candidate Metrics | Typical Use |
| --- | --- | --- |
| Acquisition | Impressions, click-through rate, cost per click, landing page visitors, traffic quality score. | Paid media, SEO, partner, referral, marketplace, and campaign tests. |
| Engagement | Scroll depth, content engagement, video completion, feature interaction, session depth. | Message-market fit, content, homepage, product education, and trust messaging tests. |
| Conversion | Signup rate, form completion, demo request, checkout completion, trial start, quote request. | Landing pages, pricing, CTAs, forms, checkout, and lead capture tests. |
| Activation | Time to value, onboarding completion, first key action, integration connected, workspace created. | PLG onboarding, developer activation, AI-agent setup, enterprise admin flows. |
| Monetization | Paid conversion, ARPU, attach rate, invoice paid, average contract value, expansion intent. | Pricing, packaging, upsell, checkout, sales assist, and lifecycle offer tests. |
| Retention | D7/D30 retention, repeat purchase, renewal intent, churn, cancellation save, usage frequency. | Lifecycle, subscription, renewal, habit, and win-back tests. |
| Sales velocity | MQL-to-SQL, sales accepted lead rate, opportunity creation, stage progression, cycle length. | Sales routing, qualification, enrichment, SDR playbook, and demo booking tests. |

## Guardrail Library by Domain

| Domain | Recommended Guardrails |
| --- | --- |
| B2B SaaS | Lead quality, sales acceptance, opportunity value, churn, support load, deliverability, unsubscribe rate. |
| Fintech | Fraud rate, chargeback rate, KYC failure, authorization rate, complaint rate, regulatory escalation. |
| Healthcare | Consent completion, appointment accuracy, patient privacy, clinical safety, accessibility, equity impact. |
| AI and agentic products | Task success, hallucination report rate, human override, unsafe output, latency, cost per task. |
| Marketplace | Buyer-seller balance, cancellation, dispute rate, liquidity, fulfillment quality, seller retention. |
| Consumer subscription | Refund rate, cancellation rate, retention, content engagement, app store complaint rate, support contact rate. |
| Enterprise platform | Account contamination, admin setup errors, security review friction, support tickets, SSO/integration failures. |

## Metric Definition Template

| Field | Required Standard |
| --- | --- |
| Metric name | Use a stable, human-readable name. |
| Metric type | Mark as count, proportion, continuous, ratio, revenue, ordinal, or composite. |
| Formula | Provide numerator, denominator, filters, and aggregation window. |
| Data source | Identify the event table, CRM object, billing table, ad platform, or BI model. |
| Join key | State the subject key used to join exposure to outcome. |
| Eligibility | Define who is included and excluded. |
| Measurement window | State when measurement starts and ends. |
| Direction | Mark whether increase or decrease is good. |
| Owner | Name the person or team accountable for metric correctness. |
