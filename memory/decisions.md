# Decisions Log

> Records significant decisions made during tasks. Architecture decisions, security choices, product decisions. Used by agents for context in future tasks.

---

## Purpose

When agents make decisions that:
- Will affect future tasks
- Establish patterns others should follow
- Resolve significant trade-offs

...they log them here so future agent invocations have context.

---

## Decision Format

```
## Decision: [Short Title]
Date: [YYYY-MM-DD]
Agent: [which agent made the decision]
Context: [why this decision was needed]
Decision: [what was decided]
Rationale: [why this choice over alternatives]
Consequences:
  + [positive consequence]
  - [negative consequence / trade-off accepted]
ADR: [link to full ADR if exists]
Status: [ACTIVE | SUPERSEDED by Decision: [title]]
```

---

## Active Decisions

*No decisions recorded yet. Decisions accumulate as agents work on tasks.*

---

## Superseded Decisions

*Decisions that are no longer active are archived here with links to their replacements.*

---

## Decision Types by Agent

| Agent | Decision Types |
|---|---|
| CTO | Technology adoption, compliance approach, team structure |
| Architect | System design, API contracts, module boundaries |
| Security Engineer | Security control approach, risk acceptance |
| Database Engineer | Schema design choices, migration strategy |
| AI Engineer | Model selection, prompt architecture |
| SRE | SLO targets, incident response approach |
| Product Architect | Feature scope, priority, acceptance criteria |
