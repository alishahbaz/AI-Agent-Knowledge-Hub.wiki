# Agentic Harness Security

Security for agentic AI expands significantly when a model is connected to a harness that can read files, run code, and access networks.

**The Security Equation:**
```text
Secure Agent = Secure Model + Secure Harness + Secure Data + Secure Tools
```

## Core Principle
> **Model = Intelligence**
> **Harness = Authority**

The model proposes actions. The harness decides whether they are allowed.

```mermaid
flowchart TD
  Model[Model proposes action] --> Policy[Policy Engine]
  Policy -->|Allowed| Sandbox[Sandbox / Tool Runner]
  Policy -->|Blocked| Deny[Deny and Log]
  Sandbox --> Obs[Observability]
```

## End-to-End Threat Modeling
1.  **Define Scope:** What is the agent allowed to do?
2.  **Identify Assets:** Data, secrets, systems, reputation.
3.  **Map Flows:** Input → Context → Model → Harness → Tools → Output.
4.  **Identify Threats:** Use STRIDE + Agent-specific threats.

### Agent-Specific Threats
| Threat | Description |
|---|---|
| Prompt Injection | Untrusted content changes model behavior. |
| Tool Injection | Model is tricked into calling the wrong tool. |
| Context Pollution | Bad data is added to memory/context. |
| Runaway Loop | Agent keeps retrying/iterating, burning compute. |

## Security by Component

### 1. Model Input
*   Mark untrusted content (web, files, emails) clearly.
*   Separate system instructions from untrusted data.
*   Redact secrets before input.

### 2. Tools
Tools are the direct path to real-world impact.
*   **File System:** Path allowlists, read-only mode.
*   **Shell:** Command allowlists, no root.
*   **Network:** Egress allowlists, proxy.
*   **MCP:** Vendor review, scoped permissions.

### 3. Memory
Memory can become a persistent attack surface.
*   Encrypt at rest.
*   Scope by user/tenant.
*   Limit retention time.
*   Avoid storing raw secrets.

### 4. Agentic Loop
Prevent runaway damage.
*   Maximum iterations/time limits.
*   Token/cost budgets.
*   Kill switch.

## Human-in-the-Loop
Some actions should never be fully autonomous.

| Risk Level | Action |
|---|---|
| Low | Autonomous with logging. |
| Medium | Autonomous with alerts/limits. |
| High | Human approval required. |
| Critical | Dual approval or manual process. |

## Observability
Every action should be traceable.
*   Log: `session_id`, `user_id`, `model_version`, `tool_name`, `policy_decision`.

---
[Back to Home](Home.md) | [Next: LLM Security](Security-LLM.md)
