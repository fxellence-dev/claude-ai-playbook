# ⚡ How Everything Works Together

> **In one sentence:** Rules, Rules (topic), Skills, and Agents are four different tools that stack on top of each other — each one handles a different layer of making Claude smarter and more useful.

---

## The Full Picture

Here is how all four building blocks work together in this project:

```
┌─────────────────────────────────────────────────────────┐
│  Layer 4: AGENTS (.claude/agents/)                      │
│  Specialist personas for specific types of thinking     │
│  devils-advocate · communications-drafter · risk-reviewer│
├─────────────────────────────────────────────────────────┤
│  Layer 3: SKILLS (.claude/skills/)                      │
│  Slash commands for structured, repeatable tasks        │
│  /stress-test-decision · /draft-announcement · etc.     │
├─────────────────────────────────────────────────────────┤
│  Layer 2: TOPIC RULES (.claude/rules/)                  │
│  Company knowledge loaded automatically every session   │
│  company-values · competitor-landscape · decisions      │
├─────────────────────────────────────────────────────────┤
│  Layer 1: CLAUDE.md (project root)                      │
│  Core behavior: tone, style, what to do/not do          │
└─────────────────────────────────────────────────────────┘
```

Layers 1 and 2 are always on. Layers 3 and 4 are activated when you need them.

---

## A Concrete Example: Stress-Testing a Decision

When you type:
```
/stress-test-decision We want to acquire a competitor
```

Here's what's actually happening:

1. **CLAUDE.md** shapes the tone — direct, no padding, honest even if it's uncomfortable
2. **`.claude/rules/company-values.md`** provides the 5 values to check alignment against
3. **`.claude/rules/decision-criteria.md`** provides the 3-question framework
4. **`.claude/skills/stress-test-decision/SKILL.md`** provides the output structure
5. You provided the specific decision — that's all you had to do

All four layers combined to produce one high-quality, company-specific analysis.

---

## When to Use Which Tool

| Situation | Use This |
|-----------|----------|
| Change Claude's default behavior or tone | Edit `CLAUDE.md` |
| Teach Claude new company knowledge | Add a file to `.claude/rules/` |
| Do a structured task (decision review, announcement, status report) | Run `/skill-name input` |
| Get a specific type of expert thinking | Reference an agent from `.claude/agents/` |
| Combine a specific task WITH expert thinking | Use a skill AND reference an agent |

---

## The Power of Combining Them

You can stack skills and agents:

```
Act as the risk-reviewer. Then apply /stress-test-decision to this proposal: We want to launch in the UK by September
```

Now you get:
- The Risk Reviewer's systematic risk analysis perspective
- Applied through the stress-test-decision framework
- Informed by Acme's decision criteria and company values

That's four layers working together in one message.

---

## Quick Reference: The .claude/ Folder

```
.claude/
├── rules/                    ← Auto-loaded every session
│   ├── company-values.md     ← Who we are
│   ├── competitor-landscape.md ← Our market
│   └── decision-criteria.md  ← How we decide
│
├── skills/                   ← Invoke with /skill-name
│   ├── stress-test-decision/
│   │   └── SKILL.md
│   ├── draft-announcement/
│   │   └── SKILL.md
│   └── weekly-status-update/
│       └── SKILL.md
│
└── agents/                   ← Reference by name in chat
    ├── devils-advocate.md
    ├── communications-drafter.md
    └── risk-reviewer.md
```

Plus `CLAUDE.md` at the project root — always loaded first.

---

## Adding More: The Try-It-Yourself Section

Want to extend what's here? Open [`try-it-yourself/INSTRUCTIONS.md`](../try-it-yourself/INSTRUCTIONS.md) for step-by-step instructions to:
- Add a new topic rule (teach Claude something new)
- Create a new skill (save a new reusable task)
- Build a new agent (create a new specialist persona)
