# 🎯 Negotiation Frameworks & Strategy Prompts

> Structured AI prompts for building negotiation strategies, analyzing counterparty positions, and preparing for high-stakes B2B negotiations. Based on 20+ years of commercial negotiation experience across LATAM markets.

---

## Overview

These frameworks go beyond basic negotiation tactics. They help you:
- **Build a complete negotiation strategy** before entering any room
- **Analyze the other party's position** using AI-powered intelligence
- **Simulate negotiation scenarios** to practice responses
- **Optimize deal structure** for mutual value creation
- **Conduct post-negotiation reviews** to continuously improve

---

## Prompt 1: Negotiation Strategy Canvas

### Use Case
Comprehensive preparation for any significant negotiation.

### Prompt

```
Create a Negotiation Strategy Canvas for the following deal:

DEAL CONTEXT:
- What we're negotiating: [DESCRIPTION]
- Counterparty: [COMPANY], [NEGOTIATOR_NAME & ROLE]
- Deal value: [AMOUNT]
- Importance level: [CRITICAL / HIGH / MEDIUM]
- Relationship history: [NEW / EXISTING / STRAINED]
- Cultural context: [COUNTRY, FORMAL/INFORMAL]

Build the canvas with these sections:

┌─────────────────────────────────────────────────────┐
│ 1. OBJECTIVES                                        │
│    Primary goal:                                     │
│    Secondary goals:                                  │
│    Stretch goal:                                     │
│    Walk-away point:                                  │
├─────────────────────────────────────────────────────┤
│ 2. INTERESTS (not positions)                         │
│    Our interests:                                    │
│    Their interests:                                  │
│    Shared interests:                                 │
│    Conflicting interests:                           │
├─────────────────────────────────────────────────────┤
│ 3. POWER DYNAMICS                                    │
│    Our leverage:                                     │
│    Their leverage:                                   │
│    Power balance: [WE'RE STRONGER / BALANCED / WEAKER]│
│    How to shift power:                               │
├─────────────────────────────────────────────────────┤
│ 4. OPTIONS & ALTERNATIVES                            │
│    Our BATNA:                                        │
│    Their BATNA:                                      │
│    Creative options:                                 │
│    ZOPA (Zone of Possible Agreement):                │
├─────────────────────────────────────────────────────┤
│ 5. LEGITIMACY                                        │
│    Market benchmarks:                                │
│    Precedents:                                       │
│    Industry standards:                               │
│    Objective criteria:                               │
├─────────────────────────────────────────────────────┤
│ 6. COMMUNICATION PLAN                                │
│    Opening statement:                                │
│    Key messages (3):                                 │
│    Questions to ask:                                 │
│    Information to withhold:                          │
│    Body language / tone:                             │
├─────────────────────────────────────────────────────┤
│ 7. CONTINGENCY PLANS                                 │
│    If they escalate:                                 │
│    If they stall:                                    │
│    If they introduce new parties:                    │
│    If they threaten to walk:                         │
└─────────────────────────────────────────────────────┘

Provide actionable content for each section based on the context provided.
```

---

## Prompt 2: Counterparty Analysis

### Use Case
Understanding who you're negotiating with and predicting their moves.

### Prompt

```
I'm negotiating with [PERSON_NAME], [TITLE] at [COMPANY].

Available information:
- Their company's situation: [GROWTH / STABLE / STRUGGLING]
- Their role in the decision: [FINAL DECISION-MAKER / INFLUENCER / GATEKEEPER]
- Previous interactions: [SUMMARY]
- Their communication style: [ANALYTICAL / EXPRESSIVE / DRIVER / AMIABLE]
- Cultural background: [COUNTRY/REGION]
- Known pressures: [INTERNAL DEADLINES, BOARD PRESSURE, COMPETITION, etc.]

Generate a Counterparty Profile:

1. **Personality Assessment**
   - Likely negotiation style (competitive / collaborative / accommodating)
   - Decision-making pattern (data-driven / intuitive / consensus)
   - Risk tolerance (conservative / moderate / aggressive)

2. **Motivation Map**
   - Professional motivations: What does success look like for THEM?
   - Personal motivations: What are they personally trying to achieve?
   - Organizational pressures: What forces are they navigating?
   - Hidden agenda possibilities: What aren't they saying?

3. **Predicted Behavior**
   - Opening move prediction
   - Likely anchoring strategy
   - Probable concession pattern
   - Red lines prediction (what they won't give up)

4. **Influence Strategy**
   - Best approach to persuade this person
   - Information they'll find most compelling
   - Social dynamics to leverage
   - Potential allies within their organization

5. **Risk Assessment**
   - Probability they're negotiating in good faith: [%]
   - Probability they have a better alternative: [%]  
   - Probability of deal closure: [%]
   - Biggest risk to this negotiation:
```

---

## Prompt 3: Win-Win Deal Structuring

### Use Case
Creating deal structures that maximize value for both parties.

### Prompt

```
I need to structure a deal that works for both parties:

OUR PRIORITIES (ranked):
1. [PRIORITY_1] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
2. [PRIORITY_2] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
3. [PRIORITY_3] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
4. [PRIORITY_4] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
5. [PRIORITY_5] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]

THEIR PRIORITIES (our best assessment):
1. [PRIORITY_1] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
2. [PRIORITY_2] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
3. [PRIORITY_3] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
4. [PRIORITY_4] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]
5. [PRIORITY_5] — Importance: [CRITICAL/HIGH/MEDIUM/LOW]

CONSTRAINTS:
- Our budget: [RANGE]
- Their budget: [ESTIMATED RANGE]
- Timeline: [DEADLINE]
- Non-negotiables: [LIST]

Generate 3 deal structure options:

**Option 1: Balanced**
- Fair split on all major terms
- Mathematical logic for the division
- Why both parties can accept this

**Option 2: Creative**
- Unconventional terms that create more total value
- Trade-offs that cost little to one party but mean a lot to the other
- Innovative payment, timing, or scope structures

**Option 3: Phased**
- Start small, grow together approach
- Milestone-based expansion
- Risk-sharing mechanism that builds trust

For each option provide:
- Term sheet summary (1 page)
- Value to us: [QUANTIFIED]
- Value to them: [QUANTIFIED]  
- Total value created: [QUANTIFIED]
- Probability of acceptance: [%]
- Implementation complexity: [LOW/MEDIUM/HIGH]
```

---

## Prompt 4: Negotiation Role-Play Simulator

### Use Case
Practice negotiations before the actual meeting.

### Prompt

```
I want to simulate a negotiation. You will play the role of my counterparty.

SETUP:
- You are: [COUNTERPARTY_NAME], [TITLE] at [COMPANY]
- You want: [THEIR KNOWN OBJECTIVES]
- Your style: [AGGRESSIVE / COLLABORATIVE / ANALYTICAL / EVASIVE]
- Your constraints: [BUDGET LIMIT / TIMELINE PRESSURE / BOARD APPROVAL NEEDED]
- Your BATNA: [THEIR ALTERNATIVE IF THIS DEAL FAILS]

I am: [MY_NAME], [TITLE] at [MY_COMPANY]
I'm selling: [SERVICE/PRODUCT]
My price: [AMOUNT]

SIMULATION RULES:
1. Stay in character throughout the simulation
2. Push back realistically — don't concede easily
3. Introduce unexpected objections or demands periodically
4. After each exchange (3-4 turns), pause and provide coaching:
   - Rate my response (1-10)
   - What I did well
   - What I could improve
   - Suggested alternative response
5. Track concessions made by both sides

START: You open the negotiation with your first statement.

[Begin the simulation]
```

---

## Prompt 5: Post-Negotiation Review

### Use Case
After a negotiation round, analyze performance and plan next steps.

### Prompt

```
I just completed a negotiation session. Here's what happened:

MEETING SUMMARY:
[Describe what happened — key moments, what was discussed, 
any agreements or disagreements, emotional dynamics]

OUTCOMES:
- What we agreed on: [LIST]
- What's still open: [LIST]
- What we conceded: [LIST]
- What they conceded: [LIST]
- Next steps discussed: [LIST]

Generate a Post-Negotiation Analysis:

1. **Performance Scorecard**
   | Dimension | Score (1-10) | Notes |
   |-----------|-------------|-------|
   | Preparation | | |
   | Opening position | | |
   | Active listening | | |
   | Concession management | | |
   | Emotional control | | |
   | Value creation | | |
   | Closing technique | | |
   | Relationship maintenance | | |

2. **Deal Assessment**
   - Are we getting a fair deal? (compare to market standards)
   - Value captured vs. value left on the table
   - Risk assessment of current terms

3. **Pattern Recognition**
   - What tactics did they use?
   - What information did they reveal (intentionally or accidentally)?
   - Power dynamics shift from beginning to end

4. **Next Session Preparation**
   - What to lead with
   - Concessions to hold in reserve
   - New information to introduce
   - Potential package deals to propose

5. **Lessons Learned**
   - What worked and should be repeated
   - What didn't work and should be adjusted
   - Skills to develop for future negotiations
```

---

## 🧠 Negotiation Frameworks Reference

### The Harvard Method (Principled Negotiation)

```
1. Separate PEOPLE from PROBLEMS
2. Focus on INTERESTS, not positions
3. Generate OPTIONS for mutual gain
4. Use OBJECTIVE CRITERIA
```

### BATNA Analysis Template

```
MY BATNA:
- What I do if this deal fails: _____
- Cost of my BATNA: _____
- How attractive is my BATNA? (1-10): _____

THEIR BATNA:
- What they do if this deal fails: _____
- How attractive is their BATNA? (1-10): _____
- Can I make their BATNA less attractive? How? _____

ZOPA:
- My reservation price: _____
- Their reservation price (estimate): _____
- Zone of Possible Agreement: _____ to _____
```

### The Anchoring Framework

```
Rule: First offer sets the psychological anchor.

When to anchor first:
✅ You have strong market data to justify your number
✅ You know their range better than they know yours
✅ You want to control the negotiation frame

When to let them anchor first:
✅ You're uncertain about fair market value
✅ They might anchor higher than your target
✅ You want to gauge their expectations
```

---

## 🌎 LATAM Negotiation Cultural Guide

### Country-Specific Insights

| Country | Style | Tip |
|---------|-------|-----|
| **Ecuador** | Relationship-first, hierarchical | Build personal trust before business talk |
| **Colombia** | Warm but shrewd negotiators | They'll be friendly but negotiate hard on price |
| **Chile** | Most formal in LATAM | Prepare detailed documentation and data |
| **Mexico** | Hierarchy-conscious, indirect | "Ahorita" doesn't mean "right now" |
| **Brazil** | Flexible, creative deal-makers | Open to unconventional structures |
| **Peru** | Conservative, consensus-driven | Multiple stakeholders will be involved |
| **Argentina** | Direct, passionate | Expect animated discussions — it's normal |

### Universal LATAM Tips

1. **Time perception is different** — Meetings start late, decisions take longer. Build extra time into your timeline.
2. **The "real" meeting happens socially** — Lunch, dinner, or coffee is where trust is built and deals close.
3. **Written vs. verbal** — A verbal "sí" isn't always binding. Always follow up with written confirmation.
4. **Respect hierarchy** — Know who the real decision-maker is. It may not be the person in the room.
5. **Long-term wins** — LATAM favors long-term relationships over one-time transactions. Negotiate accordingly.

---

*Previous: [← Contract Review](contract-review.md) · Back to [README](../README.md)*
