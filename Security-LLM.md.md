# LLM & Data Security

Security for LLMs is not just about blocking bad words. It is about protecting data, system prompts, internal tools, and model behavior.

## Core Security Objectives
1.  **Confidentiality:** Prevent unauthorized data disclosure.
2.  **Integrity:** Prevent unauthorized modification of data/behavior.
3.  **Safety:** Prevent harmful/unsafe outputs.
4.  **Accountability:** Log and trace important decisions.

## Defense in Depth

```mermaid
flowchart LR
    A[User] --> B[Identity & Access]
    B --> C[Input Validation]
    C --> D[Prompt Construction]
    D --> E[Retrieval / Context]
    E --> F[LLM Runtime]
    F --> G[Output Validation]
    G --> H[Tool Access Control]
    H --> I[Logging & Monitoring]
```

## 1. Prompt Injection Defense
Prompt injection tries to override instructions (e.g., "Ignore previous rules").

**Key Controls:**
*   **Role Separation:** Clearly separate System (Trusted) vs User (Semi-Trusted) vs Retrieved Content (Untrusted Data).
*   **Untrusted Delimiters:** Wrap untrusted content in tags (e.g., `<untrusted_data>`).
*   **Least Privilege:** If the model is manipulated, the system controls should still block harmful actions.

## 2. Data Privacy & Secrets
*   **PII Redaction:** Mask names/emails before sending to model.
*   **Secrets:** Never put API keys/tokens in prompts. Use secrets managers and inject at execution time.
*   **Access-Controlled Retrieval:** RAG must respect user permissions to prevent cross-tenant leakage.

## 3. Output Guardrails
Validate output before it reaches the user.
*   **PII/Secret Detection:** Scan for leaked keys/personal data.
*   **Grounding Checks:** Ensure factual answers are supported by retrieved evidence.
*   **Toxicity/Safety:** Block harmful content.

## 4. Agentic Tool Security
If the agent uses tools:
*   Allowlist tools.
*   Validate tool parameters.
*   Require approval for sensitive actions (e.g., sending email, deleting data).
*   Sandbox code execution.

## 5. Logging & Monitoring
*   Log request ID, user, model version, tool calls, and guardrail decisions.
*   **Alert on:** Sudden spikes in blocked requests, unexpected tool failures, or secret patterns in output.

## 6. Incident Response
1.  **Detect:** Alerts or user reports.
2.  **Contain:** Pause agent, disable tools, revoke tokens.
3.  **Analyze:** What data was accessed? What policy failed?
4.  **Eradicate:** Rotate secrets, patch policy.
5.  **Recover:** Validate fix, re-enable capabilities.

---
[Back to Home](Home.md) | [Next: Security Checklists](Security-Checklists.md)
