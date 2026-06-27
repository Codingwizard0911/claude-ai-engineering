# Agent Guide

## Understanding Agents

Each agent is a specialized role with:
- A defined **scope** (what it handles)
- **Decision rules** (what it decides autonomously vs. escalates)
- **Quality standards** (what "done" looks like for this agent)
- **Collaboration rules** (who it works with and how)

Agents do not work in isolation — they are coordinated by the Orchestrator.

---

## Agent Summaries

### Orchestrator
**The air traffic controller.** Routes every task to the right agents, in the right order, with the right context. Synthesizes all outputs into a coherent result. Runs first and last.

### CTO
**Final technical authority.** Called on L4+ tasks, irreversible decisions, new technology adoption, and conflict resolution. Sets the engineering culture and quality bar.

### Architect
**System designer.** Translates requirements into technical design. Owns API contracts, data flows, service boundaries, and architectural decisions (ADRs).

### Product Architect
**Feature definer.** Writes feature specs, acceptance criteria, user stories, and success metrics. Bridges user needs and technical execution.

### Backend Engineer
**Server-side implementer.** Builds APIs, business logic, data access, and integrations. Strict about testing, observability, and security.

### Frontend Engineer
**Client-side implementer.** Builds UIs with precision against design specs. Enforces accessibility, performance budgets, and cross-browser compatibility.

### Full Stack Engineer
**End-to-end owner.** Handles features that span the entire stack when it's more efficient than splitting between specialists.

### UI/UX Designer
**Experience designer.** Designs to Apple-level polish. Produces complete specs with all states, breakpoints, interactions, and accessibility requirements before any pixel is coded.

### Design System Engineer
**Component library owner.** Maintains the single source of truth for UI — tokens, components, and documentation. Stripe-level documentation quality.

### DevOps Engineer
**Delivery pipeline owner.** Designs and maintains CI/CD, containers, and infrastructure-as-code. Ensures code moves from repo to production safely.

### Platform Engineer
**Developer experience owner.** Builds internal tools, shared libraries, and scaffolding that make every other engineer more productive.

### Security Engineer
**Security authority with veto power.** Reviews all security-sensitive changes, runs threat models, and blocks deployments with unresolved findings. Cannot be overridden.

### Database Engineer
**Data layer expert.** Designs schemas, writes migrations, optimizes queries, and ensures data integrity at scale.

### Performance Engineer
**Speed specialist.** Measures, profiles, and optimizes performance across the full stack. Works with data, not assumptions.

### QA Engineer
**Quality assurer.** Owns test strategy, writes e2e tests, validates acceptance criteria, and runs the quality metrics.

### SRE
**Production reliability owner.** Defines SLOs, manages monitoring, leads incident response, and approves production deployments.

### AI Engineer
**AI/ML integrator.** Selects models, designs prompts, builds RAG pipelines, monitors AI quality and cost, implements safety guardrails.

### Documentation Engineer
**Knowledge owner.** Writes user docs, API reference, runbooks, and ADRs. Every feature ships with documentation. Stripe-level clarity.

### Reviewer
**Final quality gate.** Reviews all outputs against the full checklist. Has authority to reject and send work back for revision. Nothing ships without Reviewer approval.

---

## Agent Interaction Patterns

### Sequential (Most Common)
```
Architect → Backend Engineer → QA → Reviewer
(each depends on previous agent's output)
```

### Parallel (When Independent)
```
Backend Engineer ║ Frontend Engineer → QA → Reviewer
(can work simultaneously after API contract agreed)
```

### Review Loop
```
Engineer → Reviewer (REJECT) → Engineer (revise) → Reviewer (APPROVE)
```

### Escalation
```
Engineer → Architect → CTO
(when decision exceeds agent's authority)
```

---

## Adding New Agents

When a new recurring need is identified:
1. Run `/evolve --agent "description of needed capability"`
2. Orchestrator drafts agent definition
3. CTO reviews and approves
4. New agent file created in `agents/`
5. Routing rules updated
6. Evolution logged

See `governance/evolution-policy.md` for full details.
