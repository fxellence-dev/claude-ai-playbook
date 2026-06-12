# 🗺️ Start Here — Your Guided Tour

> Follow these 5 steps in order. Each one takes about 3–5 minutes.
> You do **not** need to type any code. Just open files, chat with Claude, and observe.

---

## Before You Begin — Open Claude Code

1. In VS Code, look at the left sidebar for the **Claude Code icon**
2. If you don't see it, press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows), type **Claude** and select **"Claude: Open Chat"**
3. The Claude Code chat panel opens

You are ready. Let's go!

---

## STEP 1 of 5 — See the Rules 🔰

**What are Rules?** Rules are instructions that apply to every single Claude conversation in this project — like an employee handbook Claude always follows. There are two places rules live:
- `CLAUDE.md` — the main rules file (behavior, tone, what to do/not do)
- `.claude/rules/` — topic-specific knowledge Claude loads automatically

**What to do:**

1. Open [`CLAUDE.md`](CLAUDE.md) at the root — read it. This is the main rules file.
2. Then open [`.claude/rules/`](.claude/rules/) — you'll see 3 topic rule files
3. Notice: all of these load automatically. You never have to mention them.

**Then try this in Claude Code:**
> "What are Acme's core principles I should know about?"

Claude will answer using the rules you just read — without you having to explain anything first.

**💡 What just happened?** Claude read `CLAUDE.md` and all files in `.claude/rules/` automatically when the session started. Every answer respects those rules.

---

## STEP 2 of 5 — See the Topic Rules (Company Knowledge) 🧠

**Topic Rules** are the knowledge files in `.claude/rules/`. They teach Claude specific facts about your company — values, competitors, how decisions are made.

**What to do:**

1. Open [`.claude/rules/company-values.md`](.claude/rules/company-values.md) and read it
2. Open [`.claude/rules/competitor-landscape.md`](.claude/rules/competitor-landscape.md) and read it

**Then try this in Claude Code:**
> "A customer just told us they're evaluating DataBridge Pro. What's our best response and does pursuing this deal align with our values?"

**💡 What just happened?** Claude combined knowledge from *two different rule files* to give you a company-specific answer. It knew about DataBridge's weaknesses AND Acme's values — automatically.

---

## STEP 3 of 5 — Run a Skill ⚡

**What are Skills?** Skills are reusable structured tasks you invoke with a `/` slash command. Each skill lives in its own folder inside `.claude/skills/` with a `SKILL.md` file.

**What to do:**

1. Open [`.claude/skills/stress-test-decision/SKILL.md`](.claude/skills/stress-test-decision/SKILL.md) — read the first few lines to understand what it does
2. Now run it in Claude Code:
   ```
   /stress-test-decision We want to move our entire engineering team to a 4-day work week
   ```

**💡 What just happened?** A complete decision-analysis framework was applied to your specific scenario. The skill provides the structure — you just supply the content. Run it again with any other decision and it works the same way.

> **See all 3 skills:**
> - [`/stress-test-decision`](.claude/skills/stress-test-decision/SKILL.md) — evaluate any decision
> - [`/draft-announcement`](.claude/skills/draft-announcement/SKILL.md) — turn bullet points into polished messages
> - [`/weekly-status-update`](.claude/skills/weekly-status-update/SKILL.md) — create structured status reports

---

## STEP 4 of 5 — Use an Agent 🤖

**What are Agents?** Agents are specialized Claude personas — each with a different job, personality, and thinking style. They live in `.claude/agents/`. Unlike skills (which are task templates), agents are expert identities that change *how* Claude thinks about a problem.

**What to do:**

1. Open [`.claude/agents/devils-advocate.md`](.claude/agents/devils-advocate.md) — read the agent's personality and approach
2. Use it by tagging the agent name in your message:
   ```
   use devils-advocate: We want to give all employees unlimited vacation time starting next quarter
   ```
   Or start a new conversation prefixed with the agent's context.

3. Now try the Communications Drafter — same topic, different lens:
   ```
   use communications-drafter: Write an announcement for our new unlimited vacation policy for all staff
   ```

**💡 What just happened?** The same topic produced completely different output because a different specialist was applied. Agents change the *perspective and framework*, not just the format.

> **See all 3 agents:** [`.claude/agents/`](.claude/agents/)

---

## STEP 5 of 5 — Add Something Yourself ✏️

**You've seen all 4 building blocks. Now add one of your own — it takes less than 5 minutes.**

Open [`try-it-yourself/INSTRUCTIONS.md`](try-it-yourself/INSTRUCTIONS.md) for step-by-step guidance.

**You will:**
1. Pick a template (Rule, Skill, or Agent)
2. Copy it and rename it to the right folder
3. Change a few words to make it yours
4. See your change work immediately in Claude Code

---

## 🎉 Tour Complete!

You now understand how Claude can be:
- **Governed** with rules (`CLAUDE.md`)
- **Taught** with topic rules (`.claude/rules/`)
- **Automated** with skills (`.claude/skills/` → `/skill-name`)
- **Specialized** with agents (`.claude/agents/`)

And how anyone on your team can extend them without writing code.

---

> **Want to go deeper?** Open the [`guides/`](guides/) folder for a detailed explanation of each concept with real examples.
