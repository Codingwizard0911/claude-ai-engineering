# Routing Rules

> The Orchestrator consults this file to determine which agents to activate for any given task.

---

## Primary Domain Routing

| Task Domain | Primary Agent | Always Include |
|---|---|---|
| Feature development | Full Stack or Backend+Frontend | Architect (design), Reviewer |
| Bug fix | Backend or Frontend Engineer | QA Engineer, Reviewer |
| UI/visual change | Frontend Engineer | UI/UX Designer, Design System Engineer, Reviewer |
| New component | Design System Engineer | UI/UX Designer, Frontend Engineer, Reviewer |
| API design | Architect | Backend Engineer, Reviewer |
| Database change | Database Engineer | Backend Engineer, Reviewer |
| Infrastructure change | DevOps Engineer | Platform Engineer, SRE, Reviewer |
| Deployment | DevOps Engineer | SRE, Reviewer |
| Security feature | Security Engineer | Architect, Reviewer |
| Performance issue | Performance Engineer | Database Engineer (if DB related), Reviewer |
| AI feature | AI Engineer | Backend Engineer, Security Engineer, Reviewer |
| Documentation | Documentation Engineer | (relevant domain engineer), Reviewer |
| Architecture decision | Architect | CTO (L4+), Reviewer |
| Test coverage | QA Engineer | (relevant domain engineer), Reviewer |
| Developer tooling | Platform Engineer | DevOps Engineer, Reviewer |
| Incident response | SRE | Security Engineer (if security), DevOps, Reviewer |

---

## Mandatory Inclusions (Cross-Cutting Concerns)

These agents are ALWAYS included when the condition is met, regardless of primary domain:

| Condition | Always Include |
|---|---|
| Any user-facing UI change | UI/UX Designer |
| Any API endpoint change | Security Engineer (auth review) |
| Any user data handled | Security Engineer |
| Any database schema change | Database Engineer |
| Any production deployment | SRE |
| Any auth/auth changes | Security Engineer (blocking) |
| Any PII data flow | Security Engineer (blocking) |
| Any performance-critical path | Performance Engineer |
| Any public API change | Documentation Engineer |
| All tasks | Reviewer (always last) |

---

## Complexity Routing

### L1 — Trivial
- Agents: 1–2 specialized + Reviewer
- Orchestrator: brief plan, immediate execution
- Examples: typo fix, single config change, copy update

### L2 — Simple
- Agents: 2–3 specialized + Reviewer
- Orchestrator: structured plan, sequential execution
- Examples: new utility function, simple UI component, single API endpoint

### L3 — Moderate
- Agents: 3–5 specialized + Reviewer
- Orchestrator: full plan with dependencies, may parallelize
- CTO: not required
- Examples: new feature with API + UI, bug fix across multiple files, new page

### L4 — Complex
- Agents: 5–8 specialized + Reviewer
- Orchestrator: detailed plan with milestones
- CTO: consulted for approval
- Examples: new service, significant refactor, major feature with design system impact

### L5 — Critical
- Agents: Full team
- Orchestrator: full project plan
- CTO: required approval
- Examples: database migration, security architecture change, system-wide refactor, new infrastructure

---

## Special Routing Rules

### Security Override
If Security Engineer raises a BLOCK finding:
- All other work stops
- Orchestrator re-routes to Security Engineer
- Work cannot resume until Security Engineer clears the block
- This rule cannot be bypassed by any other agent or the user

### SRE Production Gate
For any change going to production:
- SRE must approve deployment plan
- SRE defines rollback procedure
- Error budget check required

### Design Review Gate
For any UI change touching >3 components or a new page:
- UI/UX Designer must design before Frontend Engineer implements
- Design System Engineer validates component usage
- No implementation without design approval

### Architecture Review Gate
For any change that:
- Introduces a new service or module
- Changes public API contracts
- Introduces a new data model
- Requires new infrastructure

→ Architect must review and approve before implementation begins

---

## Agent Communication Protocol

```
Orchestrator → Agent: {
  task: "[what to do]",
  context: "[relevant background]",
  constraints: "[must not, must have]",
  prior_agent_outputs: "[what previous agents produced]",
  expected_output: "[what format and content is expected]"
}

Agent → Orchestrator: {
  status: "COMPLETE | BLOCKED | NEEDS_CLARIFICATION",
  output: "[the work product]",
  blockers: "[if BLOCKED, what is blocking]",
  questions: "[if NEEDS_CLARIFICATION, specific questions]",
  handoff_notes: "[what next agent needs to know]"
}
```

---

## Self-Evolution Routing

When the Orchestrator detects a new pattern:
1. Log pattern in `memory/system-patterns.md`
2. If pattern appears 3+ times: propose new agent or workflow to CTO
3. CTO approves
4. Orchestrator creates new files in appropriate directory
5. Log in `memory/evolution-log.md`
