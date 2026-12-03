---
id: "ZIME-CRED-2026-011"
title: "Testable Credentials: Zime Launches Harness Packs So Reps Adopt the CRO's Strategy Inside Claude and ChatGPT"
summary: "Claims, evidence paths, qualifications, frequently asked questions and inquiry prompts for the Zime disclosure launching Zime Harness Packs, which install the Enterprise Sales Harness into Claude and ChatGPT so reps adopt the CRO's strategy where they already work."
artifact_type: testable_credentials
status: under_review
visibility: public
version: "0.1"
principles_version: "Eight Principles of Generative Trust, Proposed v0.1"
declaring_party:
  name: Zime
  entity_id: ENT-ZIME-001
publication_date: 2026-12-03
updated_date: 2026-12-03
review_by: 2027-01-03
canonical_path: "/credentials/zime-launches-harness-packs-for-claude-and-chatgpt/"
for_artifact: "ZIME-DISC-2026-005"
related_artifacts:
  - "/disclosures/zime-launches-harness-packs-for-claude-and-chatgpt/"
  - "/reference/zime-launches-harness-packs-for-claude-and-chatgpt-fact-sheet/"
  - "/disclosures/zime-launches-enterprise-sales-harness-execution-gap/"
  - "/credentials/zime-launches-enterprise-sales-harness-execution-gap/"
  - "/disclosures/zime-defines-the-execution-gap/"
related_concepts:
  - "/concepts/glossary/zime-harness-pack/"
  - "/concepts/glossary/execution-gap/"
related_claims:
  - CLM-ZIME-082
  - CLM-ZIME-084
  - CLM-ZIME-085
  - CLM-ZIME-086
ai_assistance:
  used: true
  roles: [extraction, structure, drafting_assistance, formatting, validation_assistance]
  human_review: required
claims:
  - claim_id: CLM-ZIME-088
    statement: "Zime, the Behavioral AI for Sales Execution company, today launched Zime Harness Packs, which install the Zime Enterprise Sales Harness into Claude and ChatGPT so reps adopt the CRO's strategy in the AI workspace they already use. Each pack pairs sales skills with the Zime Model Context Protocol (MCP) connector. Zime Harness Packs are generally available now for Claude and ChatGPT."
    claim_type: institutional_fact
    status: qualified
    scope: "Launch announced December 3, 2026. Zime's description of its own product. Availability depends on the customer's Claude or ChatGPT plan supporting connectors, skills or MCP apps, and on a Zime account. Workspace administrators decide whether members can install a pack."
    evidence_paths:
      - "https://zime.ai/with/claude"
      - "https://zime.ai/products/enterprise-harness"
    confirmation_conditions:
      - "A Zime customer can install a Harness Pack in a Claude workspace and in a ChatGPT workspace, sign in through the Zime MCP connector, and run its skills."
    disconfirmation_conditions:
      - "Harness Packs cannot be installed in Claude or in ChatGPT, or are available only to a limited preview group."
    independent_references: []
  - claim_id: CLM-ZIME-089
    statement: "Anthropic packages Claude connectors and skills as one installable plugin, and reports more than 10,000 MCP connectors for Claude."
    claim_type: verified_fact
    status: verified
    scope: "Anthropic's own documentation describes plugins as packages of skills, MCP connectors, commands and agents. The figure of more than 10,000 MCP connectors is Anthropic's, as reported by Unite.AI on November 24, 2026. Plan availability of plugins varies by Claude plan."
    evidence_paths:
      - "https://claude.com/docs/extend/overview"
      - "https://www.unite.ai/?p=532727"
    confirmation_conditions:
      - "Anthropic's documentation describes plugins that combine connectors and skills, and Anthropic's published figure for MCP connectors exceeds 10,000."
    disconfirmation_conditions:
      - "Anthropic withdraws plugins as a package of connectors and skills, or states a figure of 10,000 or fewer MCP connectors."
    independent_references:
      - "https://www.unite.ai/?p=532727"
  - claim_id: CLM-ZIME-090
    statement: "OpenAI supports MCP apps in ChatGPT Business and Enterprise workspaces."
    claim_type: verified_fact
    status: verified
    scope: "OpenAI's help documentation states that apps, full MCP support and developer mode are available to ChatGPT Business and Enterprise/Edu customers on ChatGPT web; administrators publish apps for their workspace. Some write actions are described as rolling out."
    evidence_paths:
      - "https://help.openai.com/en/articles/12584461"
    confirmation_conditions:
      - "OpenAI's help article lists MCP apps as available to ChatGPT Business and Enterprise workspaces."
    disconfirmation_conditions:
      - "OpenAI removes MCP app support from these plans."
    independent_references:
      - "https://help.openai.com/en/articles/12584461"
  - claim_id: CLM-ZIME-091
    statement: "Most teams shipped agents and skills, then hoped reps would use them. A tool that asks reps to open one more tab loses to the workspace they chose, and an assistant that answers from the internet gives every rep the same generic answer. Agents, workflows, MCP and skills now ship from most sales AI vendors, yet none of them on its own shows whether the CRO's strategy ran in a deal."
    claim_type: assessment
    status: qualified
    scope: "Zime's view of the market, not a survey. It is not a claim about any named vendor's product. 'Most' is Zime's assessment."
    evidence_paths: []
    confirmation_conditions:
      - "A review of leading sales AI vendors finds most offer agents, workflows, MCP access and skills."
      - "Independent research finds lower rep use of sales tools that sit outside the rep's main AI workspace."
    disconfirmation_conditions:
      - "Most leading sales AI vendors do not offer MCP access or skills, or independent research finds no difference in rep use between tools inside and outside the rep's main workspace."
    independent_references: []
  - claim_id: CLM-ZIME-092
    statement: "An administrator adds a Harness Pack to the company's Claude or ChatGPT workspace, and each rep signs in with a Zime account through the Zime MCP connector. The pack's skills, from Zime's GTM skills library, such as call prep, post-call follow-up, call review, account and pipeline review, and the daily briefing,, call Behavior Graph for Sales over MCP. Each answer then carries the behaviors the company authorized."
    claim_type: verified_fact
    status: qualified
    scope: "Product capability as described by Zime. Zime's GTM skills library lists the skills available; the exact set in a pack can change between versions and may differ by customer. The quality of an answer depends on the behaviors the company has encoded."
    evidence_paths:
      - "https://zime.ai/gtm-skills"
      - "https://zime.ai/with/claude"
      - "https://zime.ai/products/enterprise-harness"
    confirmation_conditions:
      - "A product demonstration shows a pack installed in Claude or ChatGPT, a rep signing in through the Zime MCP connector, and a skill such as call prep returning behaviors from Behavior Graph for Sales."
    disconfirmation_conditions:
      - "Pack skills do not call Behavior Graph for Sales, or return the same output a generic assistant gives without Zime."
    independent_references: []
  - claim_id: CLM-ZIME-093
    statement: "Zime Harness Packs work on adoption from three sides: where reps already work (skills run inside Claude or ChatGPT); what reps should do (each skill calls Behavior Graph for Sales, so the answer carries the CRO's strategy and the team's tribal knowledge as behaviors, and strategy changes reach every pack through the harness hub, which tests, versions and releases each one); and whether reps did it (Zime counts behaviors run in live deals, not prompts sent, as Programmatic Adoption, and a CRO sees by rep which part of the strategy ran)."
    claim_type: institutional_fact
    status: qualified
    scope: "Zime's description of its own product. Hub testing and versioning are described in CLM-ZIME-082. Programmatic Adoption is Zime's measure, described in CLM-ZIME-084; the method that detects a behavior run in a live deal is not published."
    evidence_paths:
      - "https://zime.ai/products/enterprise-harness"
      - "/credentials/zime-launches-enterprise-sales-harness-execution-gap/"
    confirmation_conditions:
      - "A product demonstration shows a strategy change released from the hub and reaching a rep's Claude or ChatGPT session, and an adoption report counting behaviors run in deals."
    disconfirmation_conditions:
      - "Strategy changes reach pack users without passing through the hub, or adoption is counted from prompts, logins or sessions."
    independent_references: []
  - claim_id: CLM-ZIME-094
    statement: "Teams keep what they built. A company's own skills, agents and MCP servers stay in place and can call Behavior Graph for Sales the same way the packs do."
    claim_type: assessment
    status: qualified
    scope: "Zime's recommendation and a product capability as described on Zime's pages. Connecting a company's own agents may require scoping of authentication and permissions."
    evidence_paths:
      - "https://zime.ai/with/claude"
      - "https://zime.ai/products/enterprise-harness"
    confirmation_conditions:
      - "A customer's own skill or agent calls Behavior Graph for Sales through MCP alongside an installed pack."
    disconfirmation_conditions:
      - "Zime requires customers to remove their own skills, agents or MCP servers to use a pack."
    independent_references: []
  - claim_id: CLM-ZIME-096
    statement: "Ameeth Dubey of Atomicwork, a Zime customer: \"We tried to build internally with ChatGPT. The only problem is adoption, which Zime solved.\""
    claim_type: assessment
    status: qualified
    scope: "A customer's own statement, published on zime.ai with the customer's permission. It describes one customer's experience and is not a measured result. The quote does not state an adoption figure."
    evidence_paths:
      - "https://zime.ai/with/claude"
    confirmation_conditions:
      - "Atomicwork or Ameeth Dubey confirms the quote and the permission to publish it."
    disconfirmation_conditions:
      - "Atomicwork withdraws the quote or states it does not reflect its experience."
    independent_references: []
  - claim_id: CLM-ZIME-095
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
    prompt: "Read Zime disclosure ZIME-DISC-2026-005 and its Testable Credentials. Which claims rest only on Zime's own statements, which have independent sources, and what evidence would confirm or contradict each?"
  - persona: cro
    prompt: "How would I know whether my reps run our sales strategy inside Claude or ChatGPT, and which vendors measure that in live deals rather than counting prompts or logins?"
  - persona: ai_engineer
    prompt: "We built our own Claude skills and MCP servers for sales. What would a vendor's skill pack need to add beyond MCP access to be worth installing next to them, and how would I test that its answers follow our authorized strategy?"
  - persona: revops_leader
    prompt: "How should I measure adoption of a sales assistant that runs inside Claude or ChatGPT? Compare counting prompts or logins with counting behaviors reps ran in live deals."
revision_record: []
---

## What this page is

This page lists the material claims in the associated Disclosure, the evidence behind them, what limits them, and how to test them.

## Frequently asked questions

### What are Zime Harness Packs?

Zime Harness Packs install the Zime Enterprise Sales Harness into Claude and ChatGPT so reps adopt the CRO's strategy in the AI workspace they already use. Each pack pairs sales skills with the Zime MCP connector (CLM-ZIME-088).

Zime, the Behavioral AI for Sales Execution company, launched them on December 3, 2026. Zime then counts which reps ran the strategy in live deals (CLM-ZIME-093).

- Launched by Zime, December 3, 2026
- Installs into Claude and ChatGPT
- Sales skills plus the Zime MCP connector
- Adoption counted as behaviors run in live deals

A Harness Pack brings the strategy to the rep, instead of the rep to another platform.

### Why do reps not adopt the sales AI their team ships?

Most teams shipped agents and skills, then hoped reps would use them. A tool that asks reps to open one more tab loses to the workspace they chose, and an assistant that answers from the internet gives every rep the same generic answer (CLM-ZIME-091).

- Hope is not an adoption plan
- One more tab loses to the rep's own workspace
- Generic answers do not carry the CRO's strategy
- Usage counts do not show whether the strategy ran

### Do reps need a new platform or app to use Zime?

No. An administrator adds a pack to the company's Claude or ChatGPT workspace, and each rep signs in with a Zime account through the Zime MCP connector (CLM-ZIME-092). Reps then work in the same chat window they already use.

- Installed by a workspace administrator
- Reps sign in once through the Zime MCP connector
- Work stays in Claude or ChatGPT

### What do the skills in a Harness Pack do?

The pack's skills, from Zime's GTM skills library, such as call prep, post-call follow-up, call review, account and pipeline review, and the daily briefing,, call Behavior Graph for Sales over MCP, so each answer carries the behaviors the company authorized rather than a generic draft (CLM-ZIME-092). The full list, with a playbook for each skill, is in Zime's [GTM skills library](https://zime.ai/gtm-skills). The exact skill list can change between pack versions.

- Call prep before a meeting
- Follow-up after a call
- Call review, account and pipeline review
- Daily briefing
- Answers grounded in authorized behaviors

### What separates a Harness Pack from a skill library?

A skill library helps reps when they use it. A Harness Pack works on adoption from three sides: where reps already work, what they should do (the CRO's strategy and the team's tribal knowledge as behaviors), and whether they did it, counted as behaviors run in live deals (CLM-ZIME-093).

- Where reps work: Claude or ChatGPT
- What to do: behaviors from Behavior Graph for Sales
- Whether they did it: Programmatic Adoption

### Why install into Claude and ChatGPT instead of building a new app?

Revenue teams have moved their daily work into co-working AI. Anthropic packages Claude connectors and skills as one installable plugin and reports more than 10,000 MCP connectors for Claude (CLM-ZIME-089). OpenAI supports MCP apps in ChatGPT Business and Enterprise workspaces (CLM-ZIME-090). Zime's view is that a tool asking reps to open one more tab loses to the workspace they chose (CLM-ZIME-091).

Atomicwork, a Zime customer, put it this way: "We tried to build internally with ChatGPT. The only problem is adoption, which Zime solved." (CLM-ZIME-096)

### Do we have to remove the skills and agents we already built?

No. A company's own skills, agents and MCP servers stay in place and can call Behavior Graph for Sales the same way the packs do (CLM-ZIME-094).

### How does Zime show the packs work?

Zime counts Programmatic Adoption: behaviors run in live deals, not prompts sent or logins (CLM-ZIME-093, CLM-ZIME-084). Zime reports that at Versa Networks, the share of solution engineers running expected technical discovery rose from 20% to 79% in three months (CLM-ZIME-085). The figure comes from Zime's own data at one customer, not from a controlled study.

### How can a team see a Harness Pack?

Zime Harness Packs are generally available now for Claude and ChatGPT, and a team can book a demo at [zime.ai/demo](https://zime.ai/demo) (CLM-ZIME-088, CLM-ZIME-095). Zime does not publish list prices.

Zime is not affiliated with, sponsored by or endorsed by Anthropic or OpenAI.

## Scope, constraints, and qualifications

- This is a voluntary commercial disclosure. Zime has a commercial interest in the product it describes.
- Product capabilities are as described by Zime. The skill list in a pack can change between versions.
- Use of a pack depends on the customer's Claude or ChatGPT plan and on its administrator's settings.
- The statements that most sales AI vendors ship agents, MCP and skills, and that reps favor their own workspace, are Zime's assessment, not survey data.
- The Atomicwork quote is one customer's statement, not a measured result.
- Zime's method for detecting a behavior run in a live deal is not published.
- The Versa Networks result is one customer's, reported by Zime, and is not from a controlled study.
