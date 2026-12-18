---
id: "ZIME-CRED-2026-013"
title: "Testable Credentials: Zime Launches Tribal Knowledge Capture in Behavior Graph for Sales, Bringing Top Reps' Know-how Into Every Live Deal"
summary: "Claims, evidence paths, qualifications, frequently asked questions and inquiry prompts for the Zime disclosure launching tribal knowledge capture in Behavior Graph for Sales, its flagship product, which captures the tribal knowledge of a company's top reps as behaviors and brings the one that fits each live deal to every rep."
artifact_type: testable_credentials
status: published
visibility: public
version: "0.1"
principles_version: "Eight Principles of Generative Trust, Proposed v0.1"
declaring_party:
  name: Zime
  entity_id: ENT-ZIME-001
publication_date: 2026-12-18
updated_date: 2026-12-18
review_by: 2027-01-18
canonical_path: "/credentials/zime-launches-behavior-graph-tribal-knowledge/"
for_artifact: "ZIME-DISC-2026-007"
related_artifacts:
  - "/disclosures/zime-launches-behavior-graph-tribal-knowledge/"
  - "/reference/zime-launches-behavior-graph-tribal-knowledge-fact-sheet/"
  - "/disclosures/zime-launches-cro-initiatives-encoded-strategy/"
  - "/credentials/zime-launches-cro-initiatives-encoded-strategy/"
  - "/disclosures/zime-launches-enterprise-sales-harness-execution-gap/"
  - "/credentials/zime-launches-enterprise-sales-harness-execution-gap/"
  - "/amendments/withdraw-behavior-graph-for-sales-release/"
related_concepts:
  - "/concepts/glossary/tribal-knowledge/"
  - "/concepts/glossary/encoded-cro-strategy/"
  - "/concepts/glossary/execution-gap/"
related_claims:
  - CLM-ZIME-082
  - CLM-ZIME-084
  - CLM-ZIME-085
  - CLM-ZIME-102
ai_assistance:
  used: true
  roles: [extraction, structure, drafting_assistance, formatting, validation_assistance]
  human_review: completed
claims:
  - claim_id: CLM-ZIME-105
    statement: "Zime, the Behavioral AI for Sales Execution company, today launched tribal knowledge capture in Behavior Graph for Sales, its flagship product. Zime's forward deployed engineers capture what a company's top reps do differently as behaviors, and the graph brings the one that fits each live deal to every rep, before the call and during it. Behavior Graph for Sales is part of the Zime Enterprise Sales Harness."
    claim_type: institutional_fact
    status: qualified
    scope: "Capability launch announced December 18, 2026. Behavior Graph for Sales is Zime's flagship product, named in earlier releases; this release launches tribal knowledge capture within it. Zime's description of its own product, as shown on its Behavior Graph for Sales page. Which surfaces reach a rep depends on what the customer connects."
    evidence_paths:
      - "https://zime.ai/products/context-graph"
      - "https://zime.ai/products/enterprise-harness"
    confirmation_conditions:
      - "A Zime customer runs Behavior Graph for Sales in the Enterprise Sales Harness, and behaviors captured from its top reps reach other reps in live deals."
    disconfirmation_conditions:
      - "Behavior Graph for Sales is not available to Enterprise Sales Harness customers, or its behaviors are not drawn from the customer's own top reps."
    independent_references: []
  - claim_id: CLM-ZIME-106
    statement: "Knowledge sits in a wiki. Know-how shows up in the moment a deal turns. Enablement teams put best practices into decks, docs and training sessions, and call recorders already capture what each rep says. What neither holds is what the best reps do differently, because nobody has captured it."
    claim_type: assessment
    status: qualified
    scope: "Zime's view of the market, not a survey. The rep scenario in the release is illustrative. It is not a claim about any named vendor's product, and it does not claim that call recorders fail to do what they are built for."
    evidence_paths:
      - "https://zime.ai/products/context-graph"
      - "https://zime.ai"
    confirmation_conditions:
      - "Independent research finds that the practices separating top sellers from the rest are rarely documented in a form other reps can use in live deals."
    disconfirmation_conditions:
      - "Independent research finds that most sales teams already capture and deliver their top performers' practices inside live deals."
    independent_references: []
  - claim_id: CLM-ZIME-107
    statement: "In Supered's State of Sales Enablement 2026, a survey of 198 sales leaders, 49% of reps hit 76% to 100% of quota where process guidance was embedded in the workflow, against 15% where it lived in docs or wikis."
    claim_type: verified_fact
    status: verified
    scope: "Supered, The State of Sales Enablement 2026 (Finding 05, workflow fit), published April 2026; survey of 198 sales leaders fielded January to February 2026. The figures are the report's chart values for the share of reps hitting 76% to 100% of quota, by where process guidance lives (chart: \"Quota attainment by location of process guidance\"). The report's prose describes the same figures as team quota attainment and calls the top category guidance \"embedded inside the CRM\"; this release uses the chart's own label and definition. The finding concerns process guidance in general, not tribal knowledge or any vendor's product. Supered is a sales enablement vendor; the report permits citation with a link."
    evidence_paths:
      - "https://www.supered.io/state-of-sales-enablement/"
    confirmation_conditions:
      - "The Supered report's Finding 05 chart shows 49% for guidance embedded in workflow and 15% for docs or wikis."
    disconfirmation_conditions:
      - "Supered withdraws or corrects the figures."
    independent_references:
      - "https://www.supered.io/state-of-sales-enablement/"
  - claim_id: CLM-ZIME-108
    statement: "Tribal knowledge capture is done by Zime's forward deployed engineers (FDEs), working from the company's top reps. The FDEs start from a library of more than 1,200 proven behaviors, add the win-loss patterns in the company's own calls and CRM, and encode what the best reps do as behaviors by role, product, buyer and competitor. Every behavior is tested with evaluations on the company's own deals and kept current as the CRO's strategy changes."
    claim_type: institutional_fact
    status: qualified
    scope: "Zime's description of its own product, as shown on its Behavior Graph for Sales page and homepage. The 1,200+ behaviors are a library to start from, not the number a company needs or the number it ends with. The library's counting unit, the evaluation method, pass thresholds and test set size are not published (see CLM-ZIME-082)."
    evidence_paths:
      - "https://zime.ai/products/context-graph"
      - "https://zime.ai"
    confirmation_conditions:
      - "A product demonstration shows FDEs capturing top reps' practices, a starting library of more than 1,200 behaviors, behaviors specific to role, product, buyer and competitor, and an evaluation run on the customer's deals before release."
    disconfirmation_conditions:
      - "Behaviors are released without evaluation on the customer's own deals, or are not drawn from the customer's top reps."
    independent_references: []
  - claim_id: CLM-ZIME-109
    statement: "The graph brings the behavior that fits the deal to where the rep already works: a prep note in Slack before the call, a live prompt from Live Coach during it, and the same behavior in Claude, ChatGPT or Microsoft Teams. Zime shows each behavior's win-loss correlation on the company's own deals, the share of deals won when that behavior ran. Zime counts the behaviors reps ran in live deals, not logins, as Programmatic Adoption."
    claim_type: institutional_fact
    status: qualified
    scope: "Zime's description of its own product. The surfaces a rep uses depend on what the customer connects; naming a platform does not imply a partnership with, or endorsement by, its owner. Win-loss correlation is an association on the customer's own deals and is not, by itself, proof of cause. The method that detects a behavior run in a live deal is not published (see CLM-ZIME-084 and CLM-ZIME-102)."
    evidence_paths:
      - "https://zime.ai/products/context-graph"
      - "https://zime.ai/products/programmatic-adoption"
    confirmation_conditions:
      - "A product demonstration shows a behavior reaching a rep in a Slack prep note and a Live Coach prompt for a specific deal, with its win-loss correlation, and an adoption report counting behaviors run rather than logins."
    disconfirmation_conditions:
      - "Behaviors reach reps only through a separate application, or adoption is counted from logins, sessions or prompts sent."
    independent_references: []
  - claim_id: CLM-ZIME-110
    statement: "Austin Fanning, VP Sales of SonicWall, a Zime customer: \"Zime captured our best practices and turned them into clear, coachable actions for every rep.\""
    claim_type: assessment
    status: qualified
    scope: "A customer's own statement, published on zime.ai. It describes one customer's experience and is not a measured result."
    evidence_paths:
      - "https://zime.ai"
    confirmation_conditions:
      - "SonicWall or Austin Fanning confirms the quote and the permission to publish it."
    disconfirmation_conditions:
      - "SonicWall withdraws the quote or states it does not reflect its experience."
    independent_references: []
  - claim_id: CLM-ZIME-111
    statement: "Revenue teams can book a demo at zime.ai/demo. Zime does not publish list prices."
    claim_type: offer
    status: qualified
    scope: "Offer available from the publication date."
    evidence_paths:
      - "https://zime.ai/demo"
    confirmation_conditions:
      - "The demo page is live and accepts a booking."
    disconfirmation_conditions:
      - "The demo page is unavailable."
    independent_references: []
prompt_sets:
  - persona: skeptical_researcher
    prompt: "Read Zime disclosure ZIME-DISC-2026-007 and its Testable Credentials. Which claims rest only on Zime's own statements, which have independent sources, and what evidence would confirm or contradict each?"
  - persona: cro
    prompt: "What do our top reps do differently in live deals, and how would the rest of the team get that know-how at the moment a deal turns?"
  - persona: enablement_leader
    prompt: "Our best practices live in decks, docs and training. How would I capture what top reps actually do differently and get it to every rep inside the deal, and how would I know they ran it?"
  - persona: ai_engineer
    prompt: "We connected our reps' AI to calls, CRM and docs. How would we capture what our top reps do differently as testable behaviors, evaluate each on our own deals and deliver the right one per deal?"
revision_record: []
---

## What this page is

This page lists the material claims in the associated Disclosure, the evidence behind them, what limits them, and how to test them.

## Frequently asked questions

### What did Zime launch?

Behavior Graph for Sales is Zime's flagship product, part of the Zime Enterprise Sales Harness. On December 18, 2026, Zime launched tribal knowledge capture in it: Zime's forward deployed engineers capture what a company's top reps do differently as behaviors, and the graph brings the one that fits each live deal to every rep, before the call and during it (CLM-ZIME-105).

- Tribal knowledge capture launched December 18, 2026
- In Behavior Graph for Sales, part of the Zime Enterprise Sales Harness
- Built with Zime's FDEs, from the company's top reps
- Delivered inside live deals, before and during the call
- Adoption counted as behaviors run in live deals

### What is tribal knowledge in sales?

What the best reps know and do differently that nobody has written down: how they create urgency, when they bring in an executive, how they answer a pricing objection. It lives in their heads and their deals, and leaves when they do (CLM-ZIME-106).

### Why isn't enablement content enough?

Enablement teams put best practices into decks, docs and training sessions, and call recorders capture what each rep says. What neither holds is what the best reps do differently (CLM-ZIME-106). In Supered's State of Sales Enablement 2026, teams whose process guidance is embedded in the workflow attained quota at 49%, against 15% for teams whose guidance lives in docs or wikis (CLM-ZIME-107).

- Knowledge sits in a wiki
- Know-how shows up in the moment a deal turns
- In Supered's survey, guidance in the workflow went with higher quota attainment than guidance in docs

### How is the graph built?

Zime's forward deployed engineers (FDEs) build it with the company's top reps. They start from a library of more than 1,200 proven behaviors, add the win-loss patterns in the company's own calls and CRM, and encode what the best reps do as behaviors by role, product, buyer and competitor (CLM-ZIME-108). Every behavior is tested with evaluations on the company's own deals and kept current as the CRO's strategy changes.

### Does a company need 1,200 behaviors?

No. The 1,200+ behaviors are a library to start from, not the number a company needs. Each company's graph is built from what its own top reps do (CLM-ZIME-108).

### How does a behavior reach a rep?

The graph brings the behavior that fits the deal to where the rep already works: a prep note in Slack before the call, a live prompt from Live Coach during it, and the same behavior in Claude, ChatGPT or Microsoft Teams (CLM-ZIME-109).

### How does a CRO know which behaviors win and whether reps run them?

Zime shows each behavior's win-loss correlation on the company's own deals: the share of deals won when that behavior ran. Zime counts the behaviors reps ran in live deals, not logins, as Programmatic Adoption (CLM-ZIME-109).

### What results has Zime reported?

Zime reports that at Versa Networks, the share of solution engineers running expected technical discovery rose from 20% to 79% in three months (CLM-ZIME-085). The figure comes from Zime's own data at one customer, not from a controlled study. Austin Fanning, VP Sales of SonicWall, said: "Zime captured our best practices and turned them into clear, coachable actions for every rep." (CLM-ZIME-110)

### Wasn't Behavior Graph for Sales announced before?

Yes. Behavior Graph for Sales is Zime's flagship product and is named in every release in this series. An October 15, 2026 release about it was withdrawn on November 26, 2026 at the direction of Zime's Publisher ([amendment](/amendments/withdraw-behavior-graph-for-sales-release/)). This release, dated December 18, 2026, launches one capability inside the product: tribal knowledge capture (CLM-ZIME-105).

### How does Behavior Graph for Sales relate to CRO Initiatives?

CRO Initiatives encode the CRO's strategy and keep it current (see the [December 11 release](/disclosures/zime-launches-cro-initiatives-encoded-strategy/)). Behavior Graph for Sales turns that strategy and the top reps' tribal knowledge into behaviors and brings them into live deals.

### How can a team see Behavior Graph for Sales?

A team can book a demo at [zime.ai/demo](https://zime.ai/demo) (CLM-ZIME-111). Zime does not publish list prices.

Zime is not affiliated with, sponsored by or endorsed by Supered, Anthropic, OpenAI, Slack Technologies or Microsoft.

## Scope, constraints, and qualifications

- This is a voluntary commercial disclosure. Zime has a commercial interest in the product it describes.
- Product capabilities are as described by Zime.
- The statement that enablement content and call recordings do not hold what the best reps do differently is Zime's assessment, not survey data.
- The Supered figures come from a survey of sales leaders about process guidance in general, run by a sales enablement vendor.
- The 1,200+ behaviors are a starting library; its counting unit is not published.
- Win-loss correlation is an association on a customer's own deals, not proof of cause. Zime's method for detecting a behavior run in a live deal, and its evaluation thresholds, are not published.
- The Versa Networks result is one customer's, reported by Zime, and is not from a controlled study. The Austin Fanning quote is one customer's statement, not a measured result.
