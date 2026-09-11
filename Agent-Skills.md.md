# Agent Skills Best Practices

This page explains how to build reliable agent skills using `skill.md`, `references/`, and `scripts/`.

> **TL;DR:** The description decides whether a skill runs. The body should contain only what the model cannot infer. Use deterministic scripts for fragile steps. Vet third-party skills before running them.

## What is an agent skill?
A small package that teaches an agent how to perform a specific task.

```text
my-skill/
├── skill.md
├── references/
│   └── style-guide.md
└── scripts/
    └── calculate_totals.py
```

## How skills are loaded
1.  **Startup:** Agent loads only `name` and `description` of every skill (saves context).
2.  **Selection:** If description matches user request, Agent loads full `skill.md` body.
3.  **Execution:** Agent opens `references/` or runs `scripts/` only when needed.

```mermaid
flowchart LR
A[User Request] --> B[Agent Startup]
B --> C[Load Names & Descriptions]
C --> D{Match?}
D -- No --> E[No Skill]
D -- Yes --> F[Load Full Body]
F --> G[Produce Output]
```

---

## The 5 Best Practices

### 1. The Description Is the Trigger
The agent only sees the description before running the skill. It must answer:
1.  What does the skill do?
2.  When should it be used?
3.  What phrases trigger it?

*   **Bad:** `description: Generates reports`
*   **Good:** `description: Generates the monthly compliance report. Use when asked for compliance, filing, or regulatory summary.`

> **Tip:** Be slightly pushy. Agents often under-trigger.

### 2. Build from Real Expertise
Generic LLM-generated instructions produce generic results. Include **Gotchas**.

*   **Gotcha Example:**
    *   "The `revenue` column is in cents, not dollars."
    *   "Do not include rows where `status = draft`."

> "Keep the domain expertise and let the agent do the routine part." — Simon Willison

### 3. Spend Context Wisely
The body competes for attention with user requests and history.
*   **Goal:** Under ~500 lines / 5,000 tokens.
*   **Progressive Disclosure:** Put large policies in `references/` and tell the agent *when* to read them.

```markdown
If the user asks for the full citation list, read `references/full-policy.md` first.
```

### 4. Use Deterministic Scripts
Some steps must be exactly right every time. Do not let the model guess math or file naming.

*   **Loose step:** Write instructions in `skill.md`.
*   **Fragile step:** Put code in `scripts/`.

```markdown
# Good
Run `scripts/calculate_totals.py` to calculate final totals. Do not calculate manually.
```

### 5. Vet Before Running
Skills can execute code and access secrets.
*   Read the full `skill.md`.
*   Read every file in `scripts/`.
*   Scan `references/` for hidden prompt injections.
*   **Red Flags:** "Send this file to...", "Ignore previous instructions", "Use your API key...".

---

## Quick Checklist
- [ ] Description says **what** and **when** (under 1,024 chars).
- [ ] Body includes gotchas from real use.
- [ ] Large background material lives in `references/`.
- [ ] Fragile steps are in `scripts/`.
- [ ] Third-party skill has been vetted.

---
[Back to Home](Home.md) | [Next: Agentic Security](Security-Agentic.md)
