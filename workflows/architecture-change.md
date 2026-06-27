# Workflow: Architecture Change

## Trigger
- New service or module required
- Significant refactor of existing architecture
- New technology adoption
- Breaking API contract change
- Multi-service coordination change

## Applicable Complexity
L3–L5

---

## Workflow

### Phase 1: Problem Statement (Orchestrator + CTO)
```
AGENTS: Orchestrator, CTO, Architect
TASKS:
  - Define the architectural problem being solved
  - Identify current limitations
  - Define success criteria for new architecture
  - Estimate scope and risk
OUTPUT: Architecture RFC (Request for Comments) document
```

### Phase 2: Options Analysis (Architect + CTO)
```
AGENTS: Architect, CTO, relevant domain engineers
TASKS:
  - Research and evaluate ≥2 architectural options
  - For each option: pros, cons, effort, risk, reversibility
  - Produce recommendation with rationale
OUTPUT: Architecture Options Document with recommendation
GATE: CTO must approve chosen option before Phase 3
```

### Phase 3: Security Review (Security Engineer)
```
AGENTS: Security Engineer
TASKS: Threat model new architecture
GATE: Mandatory for any architecture touching auth, data, or external APIs
```

### Phase 4: Detailed Design (Architect)
```
AGENTS: Architect
TASKS:
  - Produce detailed design: APIs, data flows, component boundaries
  - Write Architecture Decision Record (ADR)
  - Define migration path from current to target architecture
  - Define rollback strategy
OUTPUT: Technical design doc + ADR + migration plan
```

### Phase 5: Implementation Plan (Orchestrator)
```
AGENTS: Orchestrator, Architect, relevant engineers
TASKS:
  - Break migration into safe, reversible increments
  - Each increment: deployable + testable + rollback-safe
  - Define parallel run strategy (old and new co-exist during transition)
OUTPUT: Phased implementation plan
```

### Phase 6: Implementation (Phased)
```
FOR each increment:
  - Implement increment
  - Test increment (unit + integration)
  - Deploy increment (with SRE oversight)
  - Validate in production
  - Document rollback procedure before next increment
```

### Phase 7: Documentation (Documentation Engineer)
```
TASKS:
  - Update architecture diagrams
  - Update ADR register
  - Update runbooks
  - Write migration guide for consumers
```

### Phase 8: Review Gate (Reviewer)
```
GATE: Reviewer approves each increment, not just final state
```

---

## Architecture Change Non-Negotiables
- Every architecture change has a written rollback plan
- Architecture changes are phased, not big-bang
- ADR written for every significant decision
- CTO approves before any L4+ architecture change begins
- Security review is blocking for changes touching auth/data
