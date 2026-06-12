# Stress-Test a Decision

Evaluate any significant decision through Acme's 3-question decision framework before committing to it.

## How to invoke

Type `/stress-test-decision` followed by your decision:

```
/stress-test-decision We want to move our entire engineering team to a 4-day work week
```

---

## What this skill does

Receives a decision in `$ARGUMENTS` and evaluates it fully using the framework below.

---

Evaluate this decision: $ARGUMENTS

Structure the response exactly as follows:

## Restate the Decision
Summarize the decision in your own words. Flag anything ambiguous.

## The Three Core Questions

**1. Does this serve our customers?**
- Direct customer benefit: [explain]
- Indirect customer benefit: [explain]
- Risk of customer harm: [explain]
- Verdict: Strong alignment / Weak alignment / No clear connection

**2. Is this reversible?**
- Can we undo this within 30 days if it goes wrong? Yes / Partially / No
- What would reversal cost? (time, money, morale)
- Recommendation: Decide quickly / Proceed carefully / Requires full due diligence

**3. What are we giving up?**
- Top 2 opportunity costs — what else could we do with the same resources?
- What does doing nothing cost us?

## Alignment with Acme's Values
- Customer First: ✅ / ⚠️ / ❌
- Bold Innovation: ✅ / ⚠️ / ❌
- Radical Transparency: ✅ / ⚠️ / ❌
- One Team: ✅ / ⚠️ / ❌
- Sustainable Growth: ✅ / ⚠️ / ❌

## Overall Recommendation
Choose one and explain in 2-3 sentences:
- **Proceed** — The decision is sound. Move forward.
- **Proceed with conditions** — Good, but address [specific concern] first.
- **Revisit** — Significant concerns need resolution before proceeding.
- **Stop** — Risks outweigh the benefits.

## Suggested Next Steps
Three concrete actions to take in the next 7 days.
