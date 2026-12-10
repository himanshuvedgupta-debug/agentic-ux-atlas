# Patterns by sector

Each sector has a different worst mistake, so it needs a different starter set. For each one: what's at stake, the starter set, one worked flow, and sector-specific notes. Treat regulatory notes as prompts to check with the client's compliance team, not as legal advice.

## Healthcare and clinics

- **At stake**: patient safety, privacy, clinician trust and time.
- **Starter set**: human-in-the-loop gates (Approve), citations to the source (Ground), human verified vs AI generated (Ground), privacy filters (Remember), confidence indicators (Ground), explanation on demand (Show the work), human handoff (Recover).
- **Worked flow, visit notes**: the agent listens with consent, drafts the note and orders; each order links to the transcript sentence it came from; the clinician approves orders one by one; changed lines show as a diff; the record marks which parts the clinician verified.
- **Notes**: no autonomous clinical actions. Patient-facing assistants must disclose they're AI and escalate symptoms to people. Check local health-data rules (HIPAA in the US, DPDP in India, GDPR in Europe).

## Fintech, banking and insurance

- **At stake**: money, fraud, regulatory exposure, fairness.
- **Starter set**: agent spending limit and payment approval (Commerce), escalation thresholds (Delegate), time-delayed execution (Approve), activity log (Show the work), bias detection (Ground), caveat (Ground), disclosure (Identify).
- **Worked flow, invoice agent**: reads invoices automatically (Autopilot), schedules payments under a limit with a 30-second cancel window, asks for approval above the limit or for new payees, and logs every action with who approved it.
- **Notes**: advice-like outputs need caveats and human review. Decisions about people (credit, claims) need explanation on demand and a route to a person.

## Ecommerce and D2C

- **At stake**: conversion, returns, trust in recommendations, agent purchases.
- **Starter set**: semantic search and natural-language filter (Ask), smart comparison and recommendations with reasons (Commerce), review summary (Transform), AI customer support with human handoff (Commerce, Recover), payment approval and spending limits for shopping agents (Commerce).
- **Worked flow, shopping assistant**: "running shoes for flat feet under ₹6,000" becomes editable filter chips, a comparison of three options with review themes, and a one-tap buy only for saved addresses and cards, with the merchant and return terms shown.
- **Notes**: label sponsored items. Never pre-select upsells.

## SaaS and B2B tools

- **At stake**: user time, data accuracy, team trust, seat expansion.
- **Starter set**: capability discovery (Start), inline action (Ask), rendered preview and generative charts (Show), smart diff (Approve), progress steps (Show the work), checkpoints (Recover), workspace context profiles (Remember).
- **Worked flow, analytics co-pilot**: question, one-line answer, an editable chart, follow-up chips; "Apply to dashboard" shows a diff of the dashboard before saving.
- **Notes**: admins need org-level controls (permission tiers, data use). Show which workspace context the AI used.

## Edtech

- **At stake**: learning, not just answers; student safety; parent and teacher trust.
- **Starter set**: persona selector (explain simply or as an expert) (Tune), progressive disclosure (Show), memory inspector shared with parent or teacher (Remember), refine output (Transform), feedback loops (Remember), disclosure (Identify).
- **Worked flow, tutor**: the student asks; the tutor gives a hint first, the full answer only on request, remembers weak topics (visible and editable), and tells the teacher dashboard what was practised.
- **Notes**: minors need stricter memory and data defaults. Avoid open-ended chat for young children.

## Logistics and operations

- **At stake**: on-time delivery, cost, safety, customer communication.
- **Starter set**: delegation modes (Delegate), escalation thresholds (Delegate), blast radius (Approve), orchestration graph (Orchestrate), activity log (Show the work), safe failure states (Recover).
- **Worked flow, dispatch agent**: proposes reroutes around a road closure, shows affected trucks and deliveries, the dispatcher approves; customer delay notices under a threshold go automatically and are logged.
- **Notes**: offline and low-signal states matter for drivers. Voice patterns help hands-busy staff.

## Construction and property

- **At stake**: cost overruns, safety, contracts, tenant relations.
- **Starter set**: structured prompt for work orders (Ask), multimodal input with photos (Ask), plan then execute (Approve), citations to drawings and contracts (Ground), assignment board (Orchestrate), human handoff (Recover).
- **Worked flow, maintenance agent**: a tenant photo of a leak becomes a draft work order with urgency, the agent proposes a contractor and slot, the manager approves, and the tenant gets updates with a human contact.
- **Notes**: cite the exact drawing, clause or spec. Safety-related issues always go to a person.

## Legal

- **At stake**: accuracy, confidentiality, privilege, liability.
- **Starter set**: citations to clause text (Ground), counter-evidence (Ground), confidence in words (Ground), incognito mode (Remember), audit log (Show the work), human verified marks (Ground).
- **Worked flow, contract review**: risky clauses flagged with citation, confidence word, counter-reading and a next step; the lawyer accepts or dismisses each; the export marks what was reviewed by a person.
- **Notes**: client matters must never mix in memory. Disclose AI use where professional rules require.

## HR and recruiting

- **At stake**: fairness, candidate trust, legal exposure.
- **Starter set**: bias detection (Ground), explanation on demand (Show the work), human-in-the-loop gates on any decision about a person (Approve), disclosure to candidates (Identify), data ownership (Remember).
- **Worked flow, screening assistant**: summarises applications against stated criteria with citations to the CV, never ranks automatically, flags biased wording in job posts, and a recruiter makes every decision.
- **Notes**: many regions regulate automated hiring decisions (for example, New York City's AEDT law, and the EU AI Act's rules for high-risk systems). Keep people in charge of every decision.

## Media and creative

- **At stake**: brand quality, originality, rights, speed.
- **Starter set**: example gallery (Start), preset and saved styles (Tune), variations (Show), partial regeneration (Transform), draft mode and cost estimates (Approve, Cost), watermark and disclosure (Identify), consent for voice and likeness (Remember).
- **Worked flow, campaign generator**: brief, four variations in the brand's saved style, inpainting to fix one area, a cheap draft render before the final, and an exported asset with a watermark and disclosure label.
- **Notes**: never clone a voice or likeness without verified consent.
