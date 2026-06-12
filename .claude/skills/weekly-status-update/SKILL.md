# Weekly Status Update

Transform rough weekly notes into a clean, structured leadership status report.

## How to invoke

Type `/weekly-status-update` followed by your rough notes:

```
/weekly-status-update Team: Product. This week: shipped the new dashboard builder 3 weeks ahead of schedule, hired 2 engineers, resolved the data sync bug affecting 12 customers. Blockers: AI feature v2 may slip — model training taking longer than estimated, need CTO decision on scope cut. Next week: beta launch for Insights AI, onboard new engineers, Q3 planning kickoff.
```

---

## What this skill does

Receives rough notes in `$ARGUMENTS` and formats them into a structured leadership status report.

---

Transform these weekly notes into a structured status report: $ARGUMENTS

Format the output as:

## Weekly Status Report

**Team:** [infer from notes or state "Not specified"]
**Status:** 🟢 On Track / 🟡 At Risk / 🔴 Needs Attention

---

**THIS WEEK — What We Did**
3-5 bullet points. Each starts with a strong action verb: Launched, Completed, Resolved, Signed, Hired, etc.

---

**BLOCKERS — What Needs Help**
2-3 bullet points. For each: what it is, why it matters, what decision or action is needed.
If no blockers, write: "No blockers to escalate this week."

---

**NEXT WEEK — What We're Focused On**
2-3 bullet points. Each: one clear priority with expected outcome.

---

**ONE NUMBER THIS WEEK**
The single most important metric or data point from this update. State it boldly in one line.

---

**Anything Else Leadership Should Know?**
Flag anything unusual, time-sensitive, or worth watching — or write "Nothing to flag this week."
