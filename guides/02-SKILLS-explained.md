# ⚡ Concept 2: Skills — Reusable Slash Commands

> **In one sentence:** Skills are saved, structured task templates that you invoke with a `/name` slash command — you provide the specific details, the skill provides the framework.

---

## The Plain English Explanation

Every leader has tasks they do repeatedly: stress-testing decisions, drafting announcements, writing status updates. Each time, they have to think through the same structure.

**Skills** save that structure as a reusable command.

When you type `/stress-test-decision We want to cut prices by 20%`, the skill already knows the framework — the 3 questions to ask, the values to check, the format to use. You just supply the topic.

---

## Where Skill Files Live in This Project

```
.claude/
└── skills/
    ├── stress-test-decision/
    │   └── SKILL.md        ← Run with: /stress-test-decision [your decision]
    ├── draft-announcement/
    │   └── SKILL.md        ← Run with: /draft-announcement [your notes]
    └── weekly-status-update/
        └── SKILL.md        ← Run with: /weekly-status-update [your rough notes]
```

Each skill lives in **its own folder** containing a `SKILL.md` file. The folder name becomes the slash command.

---

## The 3 Skills in This Showcase

### /stress-test-decision
**What it does:** Walks any decision through Acme's 3-question framework. Evaluates customer alignment, reversibility, and opportunity cost. Checks against all 5 company values. Ends with a clear recommendation.

**Example:**
```
/stress-test-decision We want to acquire a small competitor to accelerate our UK expansion
```

### /draft-announcement
**What it does:** Transforms rough notes into two polished draft versions (formal and conversational). Lists editorial choices, flags things to double-check, and suggests subject lines.

**Example:**
```
/draft-announcement audience: all staff, tone: celebratory, we just hit $30M ARR — a company milestone
```

### /weekly-status-update
**What it does:** Turns messy notes into a clean leadership report: wins, blockers, priorities, and one key number.

**Example:**
```
/weekly-status-update hired 3 engineers this week, shipped dashboard builder, AI feature may slip — model training slow, next week: beta launch
```

---

## How to Run a Skill

1. Open Claude Code in VS Code
2. In the chat input, type `/` — a list of available skills appears
3. Select the skill you want (or type its name)
4. Add your specific input after the skill name and press Enter

---

## How `$ARGUMENTS` Works

Inside every `SKILL.md` file, you'll see:

```
$ARGUMENTS
```

This is where your input goes. Whatever you type after `/skill-name` replaces `$ARGUMENTS`. The rest of the file is the framework Claude already knows.

Open any SKILL.md file and look for `$ARGUMENTS` to see exactly where your input lands.

---

## Skills vs. Rules — What's the Difference?

| | Always On? | How to Activate | What it Does |
|---|---|---|---|
| **Rules** (`.claude/rules/`) | ✅ Yes, automatic | None needed | Provides background knowledge |
| **Skills** (`.claude/skills/`) | ❌ No | Type `/skill-name input` | Runs a structured task |

Rules are always in the background. Skills are activated on demand.

---

## How to Create a New Skill

1. Open the folder `.claude/skills/`
2. Create a **new subfolder** named after your skill — e.g., `board-prep/`
3. Inside that folder, create a file called exactly `SKILL.md`
4. Start the file with a description of what the skill does
5. Add `$ARGUMENTS` where the user's input should go
6. Build out your structured output format below it
7. Save the file

**The skill is immediately available as `/board-prep`.**

> **See the template:** [`try-it-yourself/templates/my-new-skill-TEMPLATE/SKILL.md`](../try-it-yourself/templates/my-new-skill-TEMPLATE/SKILL.md)

---

## Why Skills Are Powerful for Teams

| Without Skills | With Skills |
|----------------|-------------|
| Everyone prompts differently | Everyone uses the same structure |
| Quality depends on who's asking | Quality is consistent |
| Frameworks are in people's heads | Frameworks are saved and shared |
| New team members start from zero | New team members inherit best practices |
