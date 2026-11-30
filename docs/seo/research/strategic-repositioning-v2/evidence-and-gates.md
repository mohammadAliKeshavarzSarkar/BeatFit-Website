# Evidence, evaluation and approval contract

## Evidence hierarchy
1. Actual BeatFit capability: pinned source, approved product specification, verified demo/workflow; source alone does not prove deployment.
2. Buyer evidence: authorized interviews and anonymized aggregated observations; sales/CRM data only with owner approval. Hypotheses remain hypotheses. Never commit identifiable leads, athlete data, private analytics exports, credentials or logs.
3. External category evidence: official vendor/product/help pages show their stated positioning, not independent market share, outcome or feature parity.
4. Search evidence: actual Google Search Console reports, geographically scoped SERP observations, Trends and permitted Keyword Planner metrics. Record date/window, locale, device, provider, method and source; pooled search is discovery, not localized Google ranking. GSC is site-specific and may omit queries. Trends is relative normalized data; low-volume zero is not proof of no demand. Keyword Planner estimates include close variants and advertising competition is not organic difficulty. If Iran filters/data unavailable, report BLOCKED, not substituted as Iran evidence.
5. Google Search Central and other primary standards: methodology, not ranking promises. Distinguish direct quotation, faithful paraphrase, translation, observation, inference and proposal. Record URL, accessed date, scope, evidence ID and review confidence. No fabricated metrics or evidence.

## Candidate evaluation
Eligibility gates: actual product fit, intended audience, plausible distinct intent, accurate nonmedical claims and approved scope. Unsupported claims cannot be rescued by a high score. Initial proposed weights (owner review in V2-12): commercial relevance 25; primary buyer alignment 20; product fit 20; intent alignment 15; verified demand 10; differentiation 10. Use 0–5 defined anchors after evidence review. Unknown is null, never zero; display observed-weight coverage and provisional score/range separately; do not rank incomplete scores as equivalent to fully observed scores. Separate confidence, evidence source, delivery effort and risk. No Google ranking formula.

## Workflow
Phase/step states: NOT_STARTED, IN_PROGRESS, BLOCKED, PARTIAL, REVIEW_READY, ACCEPTED_PROVISIONAL, APPROVED_RESEARCH, SUPERSEDED. Charter uses PLAN_PREPARED_OWNER_REVIEW_PENDING. Approval of research is not approval of website changes. Each phase README documents objective, dependencies, method, actual evidence, limitations, deliverables, checks and review decision. Log any scope exception and impact. Do not mark an interview, capture, test, or phase finished before evidence exists. A dependent phase may prepare hypotheses while empirical inputs are blocked; no final selection or release signoff may rely on missing prerequisites without explicit narrowed approval and risk assessment.

Decision checkpoints:
- G0 charter approval before V2-01.
- G1 product and buyer truth (V2-01/02): claims and audience reviewed, unresolved facts held.
- G2 positioning hypothesis (V2-06/07): review category alternatives; not final search choice.
- G3 empirical search and final category/priority decision (V2-09/10/12): measured and missing evidence explicit; provisional if needed.
- G4 database and ownership (V2-13/14): no lost IDs, distinct intent and route rationale.
- G5 content/technical readiness (V2-15/16/17): approved claims, source-bound proposals, image/accessibility and regression checks.
- G6 final handoff (V2-18/19): baseline availability, release risk, owner approval, separate authorization needed for implementation.

## Mandatory comparison gate
Every decision-bearing step must provide exact current and proposed wording/decision, pinned baseline kind and source, alternatives where useful, reason, audience, evidence, remaining gates, disposition and status. Follow [comparison-policy.md](comparison-policy.md). No-change steps must explain why no comparison is applicable. This is an additional step acceptance gate, not production approval.

## Release boundary
Research PRs only in docs/seo. No code, content, route, metadata, asset, redirect, DNS, deployment, GSC submission or analytics configuration changes. After handoff: separately approved implementation PRs, tests, staged release, live verification and measured outcomes. Baseline gaps and rollback triggers defined before release. Track qualified club demo/inquiry metrics only if funnel and tracking are verified; no implied actual lead delivery. Ranking #1 is a goal, not a guarantee. No public exposure of restricted customer data.

## Explicit owner selection gate
Full section-context A/B comparison and explicit owner decisions or deferrals are required before the next step, per [comparison policy](comparison-policy.md). No implied approval from merging a research PR. Product and Iran-specific search validation remain separate.
