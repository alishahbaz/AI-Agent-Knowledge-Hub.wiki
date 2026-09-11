# Security Checklists

Use these checklists before launching or expanding an AI system.

## 🚀 Pre-Launch: Agentic Harness
**Scope & Threat Model**
- [ ] Agent purpose clearly defined.
- [ ] Allowed/Prohibited tools listed.
- [ ] Threat model completed.
- [ ] High-risk actions identified.

**Harness & Tools**
- [ ] Least privilege enforced.
- [ ] File access scoped.
- [ ] Shell commands allowlisted/restricted.
- [ ] Network egress controlled.
- [ ] Sandboxing exists for code execution.
- [ ] Kill switch exists and is tested.

**Memory & Data**
- [ ] Memory encrypted at rest.
- [ ] Memory scoped by user/tenant.
- [ ] Retention limits defined.
- [ ] Secrets NOT stored in memory.

## 🔐 Pre-Launch: LLM & Data
**Identity & Access**
- [ ] User authentication/authorization enforced.
- [ ] Tenants isolated.
- [ ] Service accounts use scoped permissions.

**Prompt Security**
- [ ] System, user, and content roles separated.
- [ ] Untrusted content marked as data.
- [ ] Prompt injection tests performed.

**Data Privacy**
- [ ] Data classification defined.
- [ ] PII detection/redaction implemented.
- [ ] Secrets never placed in prompts.
- [ ] Retrieval respects user permissions.

**Output Safety**
- [ ] Output validated before release.
- [ ] PII/Secret detection enabled.
- [ ] Grounding checks used for factual answers.

## 📋 Operational (Ongoing)
- [ ] Review agent action logs (Weekly).
- [ ] Review high-risk tool usage (Weekly).
- [ ] Check for permission drift (Monthly).
- [ ] Re-run red team scenarios (Quarterly).
- [ ] Update threat model after major changes.

## ⚠️ Minimum Launch Gate
**Do not launch if:**
1.  There is no kill switch.
2.  There is no audit logging.
3.  There is no least privilege model.
4.  There is no sandbox for code execution.
5.  There is no incident response plan.

---
[Back to Home](Home.md)
