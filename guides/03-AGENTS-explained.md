# 🤖 Concept 3: Agents — Your Specialized Expert Personas

> **In one sentence:** Agents are specialized Claude personas — each with a distinct job, expertise, and thinking style — that you call on when you need a specific type of analysis or output.

---

## The Plain English Explanation

Think about the difference between asking a generalist for advice versus calling in a specialist.

- Need someone to challenge your thinking? Call the **Devil's Advocate**.
- Need a beautifully written announcement? Call the **Communications Drafter**.
- Need a systematic risk analysis? Call the **Risk Reviewer**.

Each **Agent** is a specialist persona. They have different personalities, use different frameworks, and produce different types of output — even if you give them the exact same input.

---

## Where Agent Files Live in This Project

```
.claude/
└── agents/
    ├── devils-advocate.md        ← Challenges every idea rigorously
    ├── communications-drafter.md ← Writes polished communications
    └── risk-reviewer.md          ← Identifies risks systematically
```

Each agent is a single `.md` file that defines the persona's identity, approach, and response format.

---

## The 3 Agents in This Showcase

### 😈 devils-advocate
**When to use:** Before committing to a major decision. When you want to find weaknesses before critics do.

**What it does:** Identifies hidden assumptions, worst-case scenarios, the stakeholder who loses, and sends you away with questions you must answer.

**Tone:** Direct, rigorous, intellectually challenging — never personal.

---

### ✍️ communications-drafter
**When to use:** You have a message in your head but it's not coming out right. You have bullet points but need a polished announcement.

**What it does:** Transforms rough input into polished communication. Always produces 2 versions. Flags anything that might be misinterpreted.

**Tone:** Warm, professional, editorial.

---

### ⚠️ risk-reviewer
**When to use:** Before a significant investment, launch, or organizational change.

**What it does:** Categorizes and rates risks across 7 categories. Recommends Accept / Mitigate / Transfer / Avoid for each.

**Tone:** Systematic, calm, evidence-based.

---

## How to Use an Agent

Reference the agent in your message. There are two natural ways:

**Option 1 — Name them directly:**
```
Act as the devils-advocate: We want to give all employees unlimited vacation time
```

**Option 2 — Paste the agent file content as a system prompt:**
Open `.claude/agents/devils-advocate.md`, copy the ## Prompt section, and paste it at the start of a new conversation before your question.

> **Note:** Claude Code agent invocation behavior may vary by version. The agent `.md` files define the persona — use them as context for the conversation.

---

## See the Difference — A Live Comparison

Same topic, two agents — notice the completely different output:

**With devils-advocate:**
```
Act as the devils-advocate: We want to give all employees unlimited vacation
```
→ Challenges the idea, finds risks, asks hard questions.

**With communications-drafter:**
```
Act as the communications-drafter: Announce our new unlimited vacation policy to all staff
```
→ Same topic, polished and positive. Completely different lens.

---

## How to Create a New Agent

1. Open the folder `.claude/agents/`
2. Create a new `.md` file — name it after the persona:
   - `board-communicator.md`
   - `customer-empathy-advisor.md`
3. Write the agent definition:
   - What is this persona's job?
   - What is their personality and tone?
   - What do they always do? What do they never do?
   - What format does their response follow?
4. Save the file

> **See the template:** [`try-it-yourself/templates/my-new-agent-TEMPLATE.md`](../try-it-yourself/templates/my-new-agent-TEMPLATE.md)

---

## Skills vs. Agents — What's the Difference?

| | What it is | How to activate | What changes |
|---|---|---|---|
| **Skill** (`.claude/skills/`) | A structured task template | `/skill-name input` | The *format and structure* of the output |
| **Agent** (`.claude/agents/`) | A specialist persona | Reference by name in chat | The *perspective and thinking style* |

Use a skill when you need a specific task done consistently.
Use an agent when you need a specific type of thinking applied to any topic.
