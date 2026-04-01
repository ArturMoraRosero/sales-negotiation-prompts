# 📋 Contract Review & Analysis Prompts

> AI-powered templates for reviewing, analyzing, and negotiating B2B contracts, partnership agreements, and consulting engagements. Designed for commercial professionals who need to quickly identify risks and opportunities in legal documents.

---

## ⚠️ Disclaimer

These prompts are designed to assist with **commercial analysis** of contracts — not to replace legal counsel. Always have a qualified attorney review final agreements before signing.

---

## Overview

Contract review is a critical yet time-consuming part of B2B deals. These prompts help you:
- **Quickly identify red flags** in partnership and vendor agreements
- **Generate negotiation points** based on contract analysis
- **Prepare counter-proposals** with specific clause modifications
- **Compare terms** against market standards for your industry

**Time Saved:** Review that took 4-6 hours now takes 45-90 minutes.

---

## Prompt 1: Contract Red Flag Scanner

### Use Case
First-pass review of any B2B contract to identify critical issues.

### Prompt

```
Review the following contract/agreement and identify potential red flags 
from the perspective of [MY_ROLE: e.g., "the service provider" / 
"the buyer" / "the consultant"].

CONTRACT TEXT:
[Paste contract text or key sections here]

Analyze and flag issues in these categories:

1. **Financial Risk** 🔴
   - Payment terms unfavorable to our position
   - Penalty clauses that create disproportionate exposure
   - Hidden costs or variable pricing mechanisms

2. **Scope Risk** 🟡
   - Ambiguous deliverables or success criteria
   - Scope creep enabling language
   - Undefined change order processes

3. **Legal Risk** 🔴
   - Excessive liability or indemnification
   - IP ownership concerns
   - Non-compete restrictions that limit future business

4. **Operational Risk** 🟡
   - Unrealistic timelines or SLAs
   - Resource commitment beyond our capacity
   - Dependency on client-side deliverables without SLAs

5. **Exit Risk** 🔴
   - Lock-in clauses or excessive termination penalties
   - Auto-renewal without adequate notice periods
   - Data portability or transition limitations

For each flag, provide:
| Clause/Section | Risk Level (🔴🟡🟢) | Issue | Recommended Change | Negotiation Leverage |
|---------------|---------------------|-------|-------------------|---------------------|

Also provide:
- Overall contract health score (1-10)
- Top 3 items to negotiate before signing
- Assessment: Is this contract standard for [INDUSTRY] in [REGION]?
```

---

## Prompt 2: Partnership Agreement Builder

### Use Case
Creating a partnership or alliance agreement from scratch.

### Prompt

```
Generate a comprehensive partnership agreement outline for:

PARTIES:
- Party A: [YOUR_COMPANY] — [DESCRIPTION, SIZE, COUNTRY]
- Party B: [PARTNER_COMPANY] — [DESCRIPTION, SIZE, COUNTRY]

PARTNERSHIP TYPE: [STRATEGIC ALLIANCE / REFERRAL / RESELLER / JV / CO-DEVELOPMENT]

CONTEXT:
- Objective: [WHAT WE'RE TRYING TO ACHIEVE TOGETHER]
- Duration: [PROPOSED TERM]
- Revenue model: [HOW MONEY FLOWS]
- Territory: [GEOGRAPHIC SCOPE]

Generate a complete agreement structure with:

1. **Recitals** — Background and mutual intent
2. **Definitions** — Key terms defined precisely  
3. **Scope of Partnership** — What each party commits to
4. **Roles & Responsibilities** 
   | Responsibility | Party A | Party B | Shared |
5. **Financial Terms**
   - Revenue sharing model with specific %
   - Payment terms and schedule
   - Expense allocation
6. **Performance Metrics (KPIs)**
   - Quarterly review criteria
   - Minimum performance thresholds
7. **IP & Confidentiality**
   - Pre-existing IP ownership
   - Jointly developed IP
   - NDA scope
8. **Governance**
   - Decision-making process
   - Escalation procedure
   - Meeting cadence
9. **Term & Termination**
   - Duration and renewal
   - Termination triggers (with cure periods)
   - Post-termination obligations
10. **Dispute Resolution**
    - Mediation → Arbitration path
    - Governing law: [JURISDICTION]

For each section, provide:
- Recommended clause language (business, not legal jargon)
- Common pitfalls for this type of partnership
- LATAM-specific considerations for [COUNTRY]
```

---

## Prompt 3: Consulting Engagement Letter Generator

### Use Case
Creating a professional engagement letter for consulting services.

### Prompt

```
Generate a consulting engagement letter for:

CONSULTANT: [YOUR_NAME/COMPANY]
CLIENT: [CLIENT_COMPANY]
PROJECT: [PROJECT_NAME/DESCRIPTION]

Engagement details:
- Type: [ADVISORY / PROJECT-BASED / RETAINER / FRACTIONAL]
- Duration: [START_DATE] to [END_DATE]
- Fee structure: [FIXED / HOURLY / RETAINER + SUCCESS FEE]
- Rate/Amount: [AMOUNT]
- Payment schedule: [UPFRONT / MONTHLY / MILESTONE-BASED]

Deliverables:
1. [DELIVERABLE_1] — due [DATE]
2. [DELIVERABLE_2] — due [DATE]
3. [DELIVERABLE_3] — due [DATE]

Generate a professional engagement letter including:

1. **Executive Summary** (1 paragraph)
2. **Scope of Work** (detailed but bounded)
3. **What's Included vs. What's Not** (critical for scope management)
   | Included | Not Included (available as add-on) |
4. **Timeline & Milestones**
5. **Fee Structure & Payment Terms**
   - Include late payment clause (1.5%/month is standard in LATAM)
6. **Client Responsibilities** 
   - What they need to provide (data, access, availability)
   - Impact of delays on their end
7. **Confidentiality** (mutual NDA language)
8. **Change Order Process**
   - How to handle scope changes
   - Pricing for additional work
9. **Cancellation Policy**
   - Notice period: [30 DAYS recommended]
   - Kill fee: [typically 50% of remaining contract]
10. **Acceptance**
    - Signature blocks
    - Validity period for the proposal (typically 30 days)

Tone: Professional but warm. This isn't a legal contract — it's a 
working agreement between professionals who trust each other.

Language: [ENGLISH / SPANISH / BOTH]
```

---

## Prompt 4: Contract Comparison Matrix

### Use Case
Comparing multiple vendor proposals or partnership offers side-by-side.

### Prompt

```
Compare the following [NUMBER] contracts/proposals side by side:

OPTION A: [VENDOR/PARTNER A]
[Paste key terms or summarize]

OPTION B: [VENDOR/PARTNER B]  
[Paste key terms or summarize]

OPTION C: [VENDOR/PARTNER C] (if applicable)
[Paste key terms or summarize]

Create a comparison matrix covering:

| Dimension | Option A | Option B | Option C | Best For Us |
|-----------|----------|----------|----------|-------------|
| Total Cost (Year 1) | | | | |
| Total Cost (3 years) | | | | |
| Payment Terms | | | | |
| Scope Coverage | | | | |
| SLAs / Guarantees | | | | |
| Flexibility / Scalability | | | | |
| Exit Conditions | | | | |
| IP / Data Rights | | | | |
| Cultural Fit | | | | |
| Risk Level | | | | |
| Unique Value | | | | |

Then provide:
1. **Recommendation** — Which option and why
2. **Negotiation Leverage** — How to use competing offers to improve terms
3. **Hybrid Approach** — Can we take the best from each proposal?
4. **Red Lines** — Non-negotiable terms we must ensure in final agreement
```

---

## Prompt 5: Negotiation Position Preparation

### Use Case
Preparing your negotiation strategy before a contract discussion.

### Prompt

```
I'm entering contract negotiations for [DEAL_DESCRIPTION].

Our position:
- Must-haves (non-negotiable): [LIST]
- Nice-to-haves (preferred but flexible): [LIST]  
- Walk-away point: [DESCRIBE]
- BATNA (Best Alternative): [WHAT WE DO IF THIS DEAL FAILS]

Their likely position:
- What they want most: [OUR ASSESSMENT]
- Their constraints: [BUDGET / TIMELINE / INTERNAL POLITICS]
- Their alternatives: [OTHER VENDORS THEY'RE TALKING TO]

Generate a Negotiation Playbook:

1. **Opening Position**
   - What to ask for first (aim higher than target)
   - Framing language that sets the right anchor

2. **Concession Strategy**
   - What to give up first (low cost to us, high perceived value)
   - What to give up last (high cost, only if necessary)
   - Concession-for-concession trades

3. **Value Creation Opportunities**
   - How to "expand the pie" before dividing it
   - Creative terms that benefit both parties

4. **Pressure Points**
   - Timeline pressure techniques (ethical)
   - Social proof and scarcity (if applicable)

5. **Closing Moves**
   - 3 closing techniques appropriate for this context
   - How to transition from agreement to signed contract quickly

6. **Contingency Plans**
   - If they say [X], we respond with [Y]
   - If negotiations stall, we [Z]
   - If they bring a new stakeholder, we [W]
```

---

## 📝 Contract Clause Library (LATAM)

### Essential Clauses for LATAM B2B Contracts

**1. Governing Law & Jurisdiction**
```
Best practice for cross-border LATAM deals:
- Use ICC (International Chamber of Commerce) arbitration
- Neutral jurisdiction (Miami, Bogotá, or Santiago common choices)
- Specify language of proceedings (Spanish or English)
```

**2. Currency & FX Risk**
```
When working across LATAM currencies:
- Specify payment currency (USD recommended for stability)
- Include FX adjustment clause for contracts > 6 months
- Define conversion rate source (Central Bank rate on date of invoice)
```

**3. Force Majeure (Updated Post-Pandemic)**
```
Include modern force majeure language covering:
- Pandemics and public health emergencies
- Government shutdowns and regulatory changes
- Currency controls and capital restrictions (common in LATAM)
- Natural disasters (important for Andean/Caribbean regions)
```

---

*Previous: [← Objection Handling](objection-handling.md) · Next: [Negotiation Frameworks →](negotiation-frameworks.md)*
