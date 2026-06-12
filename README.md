# 🚀 Leadership Decision Cockpit
### An AI-Powered Showcase — Acme Innovation Corp

> **Welcome!** This project shows you exactly how AI assistants can be taught, shaped, and specialized for your team — without writing a single line of code.

---

## What You Will Experience in 20 Minutes

You will walk through **4 building blocks** that make AI assistants smarter and more useful:

```
┌──────────────────────────────────────────────────────────────┐
│  🔰  RULES     │  Ground rules Claude always follows         │
│  🧠  RULES/    │  Topic knowledge Claude loads automatically  │
│  ⚡  SKILLS    │  /name slash commands for repeatable tasks   │
│  🤖  AGENTS    │  Specialized expert personas on demand       │
└──────────────────────────────────────────────────────────────┘
```

---

## The 4 Building Blocks — Plain English

| Icon | Building Block | Where it lives | Real-World Analogy |
|------|---------------|----------------|-------------------|
| 🔰 | **Rules** | `CLAUDE.md` + `.claude/rules/` | The employee handbook Claude always follows |
| 🧠 | **Topic Rules** | `.claude/rules/*.md` | Briefing notes Claude reads before every conversation |
| ⚡ | **Skills** | `.claude/skills/<name>/SKILL.md` | Standard operating procedures, run with `/name` |
| 🤖 | **Agents** | `.claude/agents/*.md` | Specialist consultants you call on for specific jobs |

---

## 📁 How This Project Is Organized

```
Agentic-Workflow/
│
├── 📖 README.md              ← You are here
├── 🗺️  START-HERE.md         ← Begin your tour here
├── 🔰 CLAUDE.md              ← RULES (Claude reads this automatically)
│
└── 🧠 .claude/
    ├── rules/                ← TOPIC RULES (auto-loaded every session)
    │   ├── company-values.md
    │   ├── competitor-landscape.md
    │   └── decision-criteria.md
    │
    ├── skills/               ← SKILLS (invoke with /skill-name)
    │   ├── stress-test-decision/
    │   │   └── SKILL.md      ← run with /stress-test-decision
    │   ├── draft-announcement/
    │   │   └── SKILL.md      ← run with /draft-announcement
    │   └── weekly-status-update/
    │       └── SKILL.md      ← run with /weekly-status-update
    │
    └── agents/               ← AGENTS (specialized subagent personas)
        ├── devils-advocate.md
        ├── communications-drafter.md
        └── risk-reviewer.md
│
├── 📄 content/               ← Sample business documents to work with
├── 📚 guides/                ← Deep-dive explanations of each concept
└── ✏️  try-it-yourself/      ← Your turn! Add something new
```

---

## 🏁 Where to Start

**Open the file [`START-HERE.md`](START-HERE.md) and follow the numbered steps.**

Each step takes 3–5 minutes. You can stop at any point and come back later.

---

## About This Showcase

This project is built entirely using **Claude Code** inside VS Code. Every concept demonstrated here works the same way in real projects. The "Acme Innovation Corp" scenario is fictional — the concepts and tools are real.

> **No coding experience required.** Everything is designed to be read, tried, and extended by anyone on the leadership team.
