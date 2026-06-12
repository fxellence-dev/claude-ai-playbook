# 🔰 Concept 1: Rules — The AI's Employee Handbook

> **In one sentence:** Rules are instructions that govern how Claude behaves in every conversation in this project — automatically, without you ever having to repeat yourself.

---

## The Plain English Explanation

Imagine you hired a new consultant. Before their first day, you hand them a document: "Here's how we work at Acme. We are direct. We always surface trade-offs. We use plain language."

That document is a **Rules file**.

Claude reads it when the project opens and applies it to everything — every answer, every draft, every analysis. You never have to re-explain your culture or preferences.

---

## Where Rules Live in This Project

Rules exist in **two places**:

### 1. `CLAUDE.md` — the main rules file
```
CLAUDE.md     ← Loaded first, every session
```
This is where core behavior rules live: tone, what to do, what not to do, who Claude is working with.

Open it: [`CLAUDE.md`](../CLAUDE.md)

### 2. `.claude/rules/` — topic-specific knowledge
```
.claude/
└── rules/
    ├── company-values.md        ← Acme's values and culture
    ├── competitor-landscape.md  ← Competitors and market position
    └── decision-criteria.md     ← How we make decisions
```
These files load automatically every session. Think of them as briefing notes: specific knowledge Claude always has available.

Open them: [`.claude/rules/`](../.claude/rules/)

---

## What Rules Can Control

| You can use Rules to... | Example |
|------------------------|---------|
| Set tone and style | "Always be direct. No corporate fluff." |
| Define who Claude is working with | "You are assisting Acme's leadership team." |
| Restrict behavior | "Never share financial figures unless given." |
| Enforce company standards | "Always mention trade-offs in recommendations." |
| Teach company knowledge | "Our NPS is 47. Our main competitor is DataBridge Pro." |

---

## Try It: See the Rules in Action

1. Open Claude Code
2. Ask: *"Should I give everyone a 20% raise this year?"*
3. Notice: Claude will be honest about trade-offs rather than just saying "great idea!"

That honesty is enforced by `CLAUDE.md` — specifically: *"Do not agree with a decision just to be agreeable."*

Now try **removing** that line from `CLAUDE.md`, saving it, and asking the same question. The behavior will change.

---

## How to Add a New Rule

**To `CLAUDE.md` (behavioral rules):**
1. Open `CLAUDE.md` at the project root
2. Add a bullet point or new section
3. Save — takes effect immediately in the next conversation

**To `.claude/rules/` (knowledge rules):**
1. Open the folder `.claude/rules/`
2. Create a new `.md` file — name it clearly: `sales-playbook.md`, `product-roadmap.md`
3. Write what you want Claude to know, in plain English
4. Save — Claude will use it in the very next conversation

**That's it. No coding. No deployment. Just edit and save.**

---

## Common Mistakes to Avoid

- ❌ Don't make rules too vague ("be helpful") — be specific
- ❌ Don't put passwords or confidential credentials in rule files
- ✅ Keep rules short — one clear instruction beats a long paragraph
- ✅ Review rules periodically — what was useful 6 months ago may no longer apply
