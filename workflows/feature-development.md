# Workflow: Feature Development

## Trigger
User requests a new feature, user story, or product capability.

## Applicable Complexity
L2–L5

---

## Workflow

### Phase 1: Discovery (Orchestrator + Product Architect)
```
AGENTS: Orchestrator, Product Architect
TASKS:
  - Parse user requirement into formal feature spec
  - Identify user persona and job-to-be-done
  - Define acceptance criteria
  - Identify edge cases and out-of-scope items
  - Define success metric
OUTPUT: Feature Requirement Document (FRD)
GATE: FRD must be complete before Phase 2
```

### Phase 2: Design (Architect + UI/UX Designer)
```
AGENTS: Architect, UI/UX Designer (if UI involved), Design System Engineer
TASKS:
  - Architect: system design, API contract, data model
  - UI/UX Designer: user flow, wireframes, interaction design
  - Design System Engineer: identify reusable components
OUTPUT: Technical Design + UI Spec
GATE: Design approved by Architect + UI/UX sign-off before Phase 3
```

### Phase 3: Security Review (Security Engineer)
```
AGENTS: Security Engineer
TASKS:
  - Threat model (STRIDE) on proposed design
  - Identify auth/authorization requirements
  - Flag PII data flows
  - Define security acceptance criteria
OUTPUT: Security review pass/fail + requirements list
GATE: Security Engineer must approve before implementation
```

### Phase 4: Implementation
```
PARALLEL TRACKS (if API contract agreed):
  Track A: Backend Engineer
    - Implement API endpoints
    - Implement business logic
    - Write unit + integration tests
    - Add observability
  Track B: Frontend Engineer
    - Implement UI per design spec
    - Integrate with API
    - Write component tests
    - Accessibility implementation

SEQUENTIAL:
  Database Engineer (if schema change):
    - Write migration
    - Verify zero-downtime strategy
    - Validate index strategy

OUTPUT: Implemented feature, passing tests
```

### Phase 5: Quality Assurance (QA Engineer)
```
AGENTS: QA Engineer
TASKS:
  - Verify acceptance criteria coverage
  - Run exploratory testing
  - Execute accessibility audit
  - Performance check (if critical path)
OUTPUT: QA sign-off or defect list
GATE: QA must pass before Review Gate
```

### Phase 6: Documentation (Documentation Engineer)
```
AGENTS: Documentation Engineer
TASKS:
  - Update API docs (if API changed)
  - Write user-facing feature docs
  - Update changelog
OUTPUT: Documentation complete
```

### Phase 7: Review Gate (Reviewer)
```
AGENTS: Reviewer
TASKS: Full review checklist
GATE: Reviewer APPROVED before deployment
```

### Phase 8: Deployment Planning (DevOps + SRE)
```
AGENTS: DevOps Engineer, SRE
TASKS:
  - Define deployment strategy (canary/blue-green/rolling)
  - Define rollback procedure
  - Define monitoring/alerting for new feature
  - Set feature flag (if needed)
OUTPUT: Deployment plan + runbook
GATE: SRE approval before production deployment
```

---

## Feature Development Checklist
- [ ] Feature spec with acceptance criteria
- [ ] Technical design approved
- [ ] UI/UX spec approved (if UI)
- [ ] Security review passed
- [ ] Implementation complete
- [ ] Tests passing (unit + integration + e2e)
- [ ] Documentation updated
- [ ] QA sign-off
- [ ] Reviewer approved
- [ ] Deployment plan ready
- [ ] Rollback procedure tested
