# ✏️ Try It Yourself — Add Something New

> **This is the hands-on section.** You've seen how everything works. Now you'll add something yourself — in less than 5 minutes, no coding required.

---

## Choose Your Adventure

| Option | What You'll Create | Where it lives | Difficulty |
|--------|------------------|----------------|------------|
| [Option A](#option-a-add-a-new-rule) | A new Rule (teach Claude new company knowledge) | `.claude/rules/` | ⭐ Easiest |
| [Option B](#option-b-add-a-new-skill) | A new Skill (a reusable slash command) | `.claude/skills/` | ⭐⭐ Easy |
| [Option C](#option-c-add-a-new-agent) | A new Agent (a new specialist persona) | `.claude/agents/` | ⭐⭐ Easy |

---

## Option A: Add a New Rule

**What you'll do:** Add a new file to `.claude/rules/` to teach Claude something new about Acme that it doesn't know yet.

**Ideas for your rule:**
- Acme's sales process and deal stages
- Your team's working norms and communication preferences
- Key customer success stories
- The product roadmap for the next 6 months
- Common objections customers raise and the best responses

**Steps:**

1. Open the folder `.claude/rules/` in the VS Code file explorer

2. Open the template: [`templates/my-new-rule-TEMPLATE.md`](templates/my-new-rule-TEMPLATE.md) — read it briefly

3. Right-click the template file → **"Copy"**, then paste it into `.claude/rules/`

4. Rename it descriptively:
   - Example: `sales-process.md`
   - Example: `product-roadmap.md`

5. Replace the placeholder content with your real knowledge. Plain English — no special format needed.

6. Delete the instruction lines at the bottom of the file

7. Save the file

8. **Test it:** Open Claude Code and start a new conversation. Ask something that requires your new knowledge. Claude should use it automatically.

---

## Option B: Add a New Skill

**What you'll do:** Create a new `/command` that saves a repeatable task you do often.

**Ideas for your skill:**
- `/board-prep` — Create talking points for a board presentation
- `/one-on-one-prep` — Prepare for a 1:1 conversation
- `/project-kickoff` — Write a project kickoff brief
- `/interview-prep` — Generate interview questions for a role
- `/customer-escalation` — Structure a response to an unhappy customer

**Steps:**

1. Open the folder `try-it-yourself/templates/my-new-skill-TEMPLATE/` — this contains a `SKILL.md` file

2. **Copy the entire folder** (right-click `my-new-skill-TEMPLATE` → "Copy")

3. Navigate to `.claude/skills/` and paste the folder there

4. **Rename the folder** to your skill name (use hyphens, no spaces):
   - `board-prep` → becomes `/board-prep`
   - `one-on-one-prep` → becomes `/one-on-one-prep`

5. Open `SKILL.md` inside your new folder and customize it:
   - Update the title (first line)
   - Update the "How to invoke" example
   - Keep `$ARGUMENTS` where the user's input goes
   - Replace the `[Section X]` headings with your actual structure

6. Delete the instruction lines at the bottom

7. Save the file

8. **Test it:** In Claude Code, type `/` and look for your new command.

---

## Option C: Add a New Agent

**What you'll do:** Create a new specialist persona that brings a unique perspective to any topic.

**Ideas for a new agent:**
- A **board-communicator** — translates strategy into board-ready language
- A **customer-voice** — always responds from the customer's perspective
- A **budget-challenger** — questions every spending decision rigorously
- A **team-morale-coach** — focuses every answer on people and culture impact

**Steps:**

1. Open the template: [`templates/my-new-agent-TEMPLATE.md`](templates/my-new-agent-TEMPLATE.md) — read it briefly

2. **Copy the file** (right-click → "Copy")

3. Navigate to `.claude/agents/` and paste it there

4. **Rename it** with a hyphenated name:
   - `board-communicator.md`
   - `customer-voice.md`

5. Open your new file and customize:
   - Title: the agent's name
   - Description: who they are and what they do
   - Prompt: their personality, approach, and response format
   - Replace every `[BRACKETED SECTION]` with real content

6. Delete the instruction lines at the bottom

7. Save the file

8. **Test it:** In Claude Code, reference the agent by name:
   ```
   Act as the board-communicator: We want to present our Q3 results to the board next week
   ```

---

## You Did It! 🎉

**What you just did — without writing a single line of code:**
- Extended Claude's built-in knowledge (Rule)
- Created a reusable command the whole team can use (Skill)
- Built a new specialist consultant that brings a unique perspective (Agent)

**Share it with your team:** Since everything is in files, your additions are immediately available to anyone who has access to this project.

---

## Troubleshooting

**My new rule isn't being used by Claude:**
→ Make sure the file is in `.claude/rules/` (not elsewhere)
→ Try starting a new conversation — rules load at the start of each session

**My new skill doesn't appear when I type `/`:**
→ Make sure you created a *folder* in `.claude/skills/` with a `SKILL.md` file inside it
→ The folder name (not the file name) becomes the slash command
→ Folder names with spaces won't work — use hyphens

**My new agent isn't responding as expected:**
→ Be explicit when referencing it: "Act as the [agent-name]: [your topic]"
→ Check that the agent's Prompt section is detailed enough
→ Make sure the file is in `.claude/agents/`

**I made a mistake and want to start over:**
→ Just delete the file or folder you created and try again — nothing is permanent
