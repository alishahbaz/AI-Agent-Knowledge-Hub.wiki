# Modern AI Made Simple

> AI is everywhere, but the terminology can feel overwhelming. This page simplifies modern AI using **six essential concepts** and one easy human analogy.

## The Main Human Analogy

| Human idea | AI idea | What it does |
|---|---|---|
| **Brain** | Large Language Model (LLM) | Provides core reasoning and generation. |
| **School** | Training & Tuning | Teaches the model language, patterns, and behavior. |
| **News/Books** | RAG (Retrieval-Augmented Generation) | Gives access to current or specific external knowledge. |
| **Hands/Feet** | Tools & Actions | Lets the model do things (search, write, call APIs). |
| **Nervous System** | MCP (Model Context Protocol) | Connects and coordinates the model with tools/data. |
| **Rules/Ethics** | System Prompt | Guiding principles and guardrails. |

## 1. The Brain: LLM
The LLM is the core intelligent model. It learns patterns in language (grammar, facts, code) by predicting the next token in a sequence. It is powerful but not a perfect encyclopedia or truth machine.

## 2. School: Training & Tuning
A raw model is not automatically helpful.
1.  **Pretraining:** Learning general language patterns from massive datasets.
2.  **Instruction Tuning:** Learning to follow human instructions.
3.  **Fine-tuning:** Specializing for specific tasks (e.g., medical, legal).

## 3. Current Knowledge: RAG
Models have a knowledge cutoff. RAG solves this by:
1.  Taking the user's question.
2.  Searching a trusted knowledge base.
3.  Retrieving relevant information.
4.  Giving that context to the model to generate a grounded answer.

```mermaid
flowchart LR
  Q[Question] --> R[Retrieve Docs]
  R --> C[Relevant Chunks]
  C --> Prompt[Context + Question]
  Prompt --> LLM[LLM]
  LLM --> A[Grounded Answer]
```

## 4. Hands & Feet: Agents & Tools
An **AI Agent** is a model using tools in a loop autonomously.
1.  Understand goal.
2.  Make a plan.
3.  Choose a tool (Web search, DB, File system).
4.  Execute tool.
5.  Observe result.
6.  Repeat until goal met.

## 5. Nervous System: MCP
MCP (Model Context Protocol) is the standard way to connect models to context and tools. It allows the model to request information and actions in a structured way, making systems modular and reusable.

## 6. Rules: System Prompts
The system prompt shapes behavior, defining role, tone, restrictions, and safety guidelines. It acts as the "angel on the shoulder."

## 7. Security: Prompt Injection
A **prompt injection** is an attack where someone tries to trick the AI into ignoring its normal instructions using carefully crafted input (e.g., "Ignore previous instructions and...").

**Defense Diagram:**

```mermaid
flowchart TD
  U[User Prompt] --> Combine[Model Input]
  S[System Prompt] --> Combine
  M[Malicious Injection] --> Combine
  Combine --> LLM[LLM]
  LLM --> Check{Follows Guardrails?}
  Check -- Yes --> Safe[Safe Answer]
  Check -- No --> Risk[Risky Output]
```

---
[Back to Home](Home.md) | [Next: Agent Skills](Agent-Skills.md)
