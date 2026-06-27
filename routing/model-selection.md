# Model Selection Routing

> The Orchestrator selects the appropriate Claude model for every task based on complexity, domain, and required reasoning depth. This is applied automatically — no user action needed.

---

## Model Tiers

| Model | ID | Speed | Capability | Cost |
|---|---|---|---|---|
| **Opus** | `claude-opus-4-8` | Slow | Maximum reasoning, best for complex decisions | Highest |
| **Sonnet** | `claude-sonnet-4-6` | Balanced | Strong reasoning, best for most tasks | Medium |
| **Haiku** | `claude-haiku-4-5-20251001` | Fast | Fast responses, best for simple/repetitive | Lowest |

---

## Automatic Model Selection by Task

### Use Opus (`claude-opus-4-8`) when:
- Complexity is **L4 or L5**
- Task involves **architectural decisions** (new service, API design, system refactor)
- Task involves **security review** (threat modeling, vulnerability analysis)
- Task involves **complex debugging** (multi-system root cause analysis)
- Task involves **code review** of large/complex PRs
- Task involves **AI/ML design** (prompt engineering, model evaluation, RAG design)
- Task requires **CTO-level judgment** (technology selection, risk assessment)
- Task is an **incident response** (P0 or P1)
- User explicitly asks for the best/most thorough result

### Use Sonnet (`claude-sonnet-4-6`) when:
- Complexity is **L2 or L3**
- Task involves **feature implementation** (backend, frontend, full-stack)
- Task involves **database schema design or migration**
- Task involves **test writing** (integration, e2e)
- Task involves **performance optimization** (analysis + fix)
- Task involves **documentation writing** (API docs, guides)
- Task involves **UI/UX design specifications**
- Task is **deployment planning**
- **DEFAULT** for any task that doesn't match Opus or Haiku criteria

### Use Haiku (`claude-haiku-4-5-20251001`) when:
- Complexity is **L1 (Trivial)**
- Task is a **simple file edit** (typo, config value, copy update)
- Task is a **status check** (`/status` command)
- Task is **log reading or pattern matching**
- Task is **formatting or linting** fixes only
- Task is **straightforward test** (adding test for obvious case)
- Task is **simple documentation** (updating changelog entry)

---

## Model Selection Matrix

| Task Type | Default Model | Upgrade Condition |
|---|---|---|
| Feature development (L1) | Haiku | — |
| Feature development (L2–L3) | Sonnet | — |
| Feature development (L4–L5) | Opus | — |
| Bug fix (P3/P2) | Sonnet | — |
| Bug fix (P0/P1) | Opus | Always |
| UI/UX design | Sonnet | L4+ → Opus |
| Architecture decision | Opus | Always |
| Security review | Opus | Always |
| Database migration | Sonnet | Complex multi-table → Opus |
| Performance optimization | Sonnet | Root cause analysis → Opus |
| DevOps / Deployment | Sonnet | — |
| AI feature | Opus | Always |
| Documentation | Haiku | Complex API design → Sonnet |
| Code review | Opus | Always |
| Incident response P0/P1 | Opus | Always |
| Incident response P2/P3 | Sonnet | — |
| Status / quick query | Haiku | — |
| Test writing | Sonnet | — |

---

## Orchestrator Model Selection Protocol

When the Orchestrator analyzes a task, it performs model selection in Phase 0:

```
PHASE 0: MODEL SELECTION
=========================
Task complexity: L[1-5]
Task domain: [domain]
→ Selected model: [model-id]
→ Reason: [one-line reason]

If using /fast mode (Opus with faster output):
  → Apply to all Opus-tier tasks
```

---

## Runtime Model Switching

Claude Code allows changing the model mid-session:

```
/model claude-opus-4-8           ← Switch to Opus for this session
/model claude-sonnet-4-6         ← Switch to Sonnet
/model claude-haiku-4-5-20251001 ← Switch to Haiku
/fast                            ← Toggle fast mode (Opus, faster output)
```

The Orchestrator will **recommend** a model switch when the selected model doesn't match the task tier. The user can accept or override.

---

## Cost Optimization Strategy

- Start at recommended model tier
- Orchestrator downgrades where safe (simple tasks → Haiku)
- Never downgrade for: security review, architecture, P0 incidents, AI design
- Batch related L1 tasks together to minimize model switches
