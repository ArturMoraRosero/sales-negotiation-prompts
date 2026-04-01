# 🔍 Discovery Questions Generator

> AI-powered prompts to prepare high-impact discovery calls for B2B engagements. Refined through 15+ real consulting engagements at Origami Consulting Group.

---

## Overview

Discovery is the most critical phase of any B2B sales process. These prompts help you generate tailored, industry-specific questions that uncover real pain points — not surface-level needs.

**Impact:**
- Reduced discovery call prep from **2 hours to 30 minutes**
- Improved qualification accuracy by **24%**
- Increased deals closed per quarter: **12 → 15**

---

## Prompt 1: Comprehensive Discovery Question Set

### Use Case
Preparing for an initial discovery call with a new prospect.

### Prompt

```
You are a senior B2B sales strategist with 20 years of experience in [INDUSTRY] 
across Latin American markets.

I'm preparing for a discovery call with [DECISION_MAKER_ROLE] at a [COMPANY_SIZE] 
company in [COUNTRY/REGION]. They are evaluating [PRODUCT/SERVICE_CATEGORY].

Generate 15 discovery questions organized into these categories:

1. **Current Situation** (3 questions)
   - What they're doing today and why
   
2. **Pain Points & Challenges** (4 questions)
   - What's not working and the business impact
   
3. **Decision Process** (3 questions)
   - Who decides, how, and when
   
4. **Budget & Resources** (2 questions)
   - Financial context without being intrusive
   
5. **Competition & Alternatives** (3 questions)
   - What else they're considering and why

For each question, add:
- [INTENT]: What intelligence this question captures
- [FOLLOW-UP]: A natural follow-up question based on likely response
- [RED FLAG]: What answer would indicate this is not a qualified lead

Tone: Consultative, not interrogative. Relationship-first approach 
appropriate for LATAM business culture.
```

### Example Output (Healthcare B2B — Ecuador)

```markdown
## Current Situation

1. "¿Cómo gestionan actualmente la cadena de suministro de insumos médicos?"
   [INTENT]: Understand current process maturity and pain threshold
   [FOLLOW-UP]: "¿Cuántas personas están involucradas en ese proceso?"
   [RED FLAG]: "Everything works perfectly" — likely not ready to buy

2. "¿Qué sistema o herramienta usan para evaluar proveedores?"
   [INTENT]: Assess technology adoption level and potential integration needs
   [FOLLOW-UP]: "¿Hace cuánto implementaron ese sistema?"
   [RED FLAG]: Recently signed a 3-year contract with competitor

3. "¿Cómo ha cambiado su volumen de compras en los últimos 12 meses?"
   [INTENT]: Gauge growth trajectory and urgency
   [FOLLOW-UP]: "¿Eso ha generado presión en sus procesos actuales?"
   [RED FLAG]: Declining volume — may not have budget

## Pain Points & Challenges

4. "Si pudiera resolver UN problema en su operación de compras mañana, ¿cuál sería?"
   [INTENT]: Identify #1 priority — this drives the proposal narrative
   [FOLLOW-UP]: "¿Cuánto le cuesta ese problema mensualmente?"
   [RED FLAG]: Can't articulate a specific problem — not in buying mode
```

---

## Prompt 2: Industry-Specific Deep Dive

### Use Case
When you already know the industry and need hyper-specific questions.

### Prompt

```
I'm a commercial consultant specializing in [SPECIFIC_INDUSTRY] in [REGION].

My prospect is a [COMPANY_DESCRIPTION] with approximately [REVENUE_RANGE] 
in annual revenue. Key characteristics:
- [CHARACTERISTIC_1]: e.g., "family-owned, second generation"  
- [CHARACTERISTIC_2]: e.g., "expanding to export markets"
- [CHARACTERISTIC_3]: e.g., "recently hired a new CFO"

Generate 10 discovery questions that demonstrate deep industry expertise. 
Each question should:
- Reference a specific industry trend or challenge
- Be impossible to answer with a simple yes/no
- Naturally lead to discussing our [SERVICE/PRODUCT]
- Be appropriate for a [FORMAL/INFORMAL] meeting setting

Output format: 
Question | Why It Matters | Expected Answer Pattern | Next Step
```

### Example Variables (Agroindustry)

```
SPECIFIC_INDUSTRY: Flower export / floriculture
REGION: Andean region (Ecuador, Colombia)
COMPANY_DESCRIPTION: Mid-size flower farm with 25 hectares
REVENUE_RANGE: $3M-$8M
CHARACTERISTIC_1: Family-owned, transitioning to professional management
CHARACTERISTIC_2: 80% exports to US, exploring European markets
CHARACTERISTIC_3: Facing margin pressure from Colombian competitors
```

---

## Prompt 3: Qualification Scorecard Generator

### Use Case
After a discovery call, quickly qualify the opportunity.

### Prompt

```
Based on the following discovery call notes, generate a qualification 
scorecard using the BANT+ framework:

CALL NOTES:
[Paste your notes here]

Score each dimension (1-5) and provide justification:

1. **Budget**: Do they have funds allocated?
2. **Authority**: Is this the decision-maker or influencer?
3. **Need**: How urgent and significant is the problem?
4. **Timeline**: When do they need to decide/implement?
5. **Fit**: How well does our offering match their requirements?

Then provide:
- Overall score (/25) with Go/No-Go recommendation
- Top 3 risks to closing this deal
- Recommended next steps with specific actions
- Suggested proposal structure tailored to their priorities

Threshold: 
- 20-25: Strong opportunity — fast-track
- 15-19: Viable — needs nurturing
- 10-14: Weak — qualify further before investing time
- Below 10: Disqualify — refer to partner or archive
```

---

## Prompt 4: Pre-Call Research Brief

### Use Case
Generate a quick intelligence brief before any client meeting.

### Prompt

```
Create a 1-page pre-call research brief for a meeting with:

COMPANY: [COMPANY_NAME]
CONTACT: [CONTACT_NAME], [TITLE]
INDUSTRY: [INDUSTRY]
MEETING TYPE: [DISCOVERY / FOLLOW-UP / PROPOSAL / NEGOTIATION]

Include:
1. **Company Snapshot** (50 words)
   - Revenue estimate, headcount, key markets
   
2. **Recent News** (3 items)
   - Anything relevant from last 6 months
   
3. **Industry Context** (3 bullet points)
   - Market trends affecting their business
   
4. **Likely Pain Points** (3 predictions)
   - Based on company profile and industry trends
   
5. **Conversation Starters** (3 options)
   - Non-salesy openers that show you've done homework
   
6. **Our Angle** 
   - 2-3 sentences on why our [SERVICE] is relevant to them specifically

Format: Clean, scannable — I'll review this 10 minutes before the call.
```

---

## Prompt 5: Pipeline Risk Assessment

### Use Case
Weekly review of your sales pipeline to identify at-risk deals.

### Prompt

```
I'm reviewing my B2B sales pipeline. Here are my active opportunities:

[Paste pipeline data: Deal name, Stage, Value, Days in stage, Last contact, 
Next step planned]

For each deal, assess:

1. **Health Score** (🟢 Green / 🟡 Yellow / 🔴 Red)
2. **Risk Factors** — what could stall or kill this deal?
3. **Recommended Action** — specific next step with timeline
4. **Win Probability** — realistic % based on the data

Then provide:
- Pipeline summary: Total value, weighted value, expected close this month
- Top 3 deals to prioritize this week (and why)
- Deals to deprioritize or disqualify
- One creative "unstick" strategy for each Yellow/Red deal
```

---

## 💡 Pro Tips for Discovery

### LATAM-Specific Considerations

1. **Build rapport first** — In LATAM, jumping straight to questions feels aggressive. Start with 5-10 minutes of personal connection.

2. **Use "¿me cuenta...?" framing** — Instead of "What is your budget?", try "¿Me cuenta cómo manejan el tema presupuestario para este tipo de proyectos?" — softer, more natural.

3. **Family business dynamics** — In many LATAM companies, the real decision-maker may not be the person in the meeting. Always ask: "¿Quién más participaría en esta decisión?"

4. **Timing matters** — Government-related sales in Ecuador/Colombia often follow fiscal year cycles. Adjust timeline questions accordingly.

5. **WhatsApp follow-up** — In LATAM, a WhatsApp message after the call is often more effective than email. Keep it brief and personal.

---

## 📈 Results Tracking Template

```markdown
## Discovery Call Log

| Date | Company | Industry | Questions Used | Quality (1-5) | Outcome | Revenue |
|------|---------|----------|----------------|---------------|---------|---------|
|      |         |          |                |               |         |         |

### Monthly Summary
- Total calls: __
- Qualification rate: __% 
- Average question quality score: __
- Top performing prompt: __
- Prompt needing refinement: __
```

---

*Next: [Objection Handling →](objection-handling.md)*
