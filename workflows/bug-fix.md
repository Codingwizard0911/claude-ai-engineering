# Workflow: Bug Fix

## Trigger
- Error reported by user, monitoring, or test
- Failing test in CI
- Production incident

## Applicable Complexity
L1–L4

---

## Workflow

### Phase 1: Triage (Orchestrator + QA Engineer)
```
AGENTS: Orchestrator, QA Engineer
TASKS:
  - Classify severity (P0/P1/P2/P3)
  - Identify reproduction steps
  - Identify affected users/scope
  - Assign to correct domain engineer
OUTPUT: Bug ticket with: severity, reproduction steps, affected scope
```

**P0/P1 fast-track**: Skip to Phase 2 immediately, document in parallel.

### Phase 2: Root Cause Analysis
```
AGENTS: Domain Engineer (Backend/Frontend/Database/etc.)
TASKS:
  - Reproduce the bug
  - Identify root cause using 5 Whys
  - Identify all affected code paths (not just the symptom)
  - Check for related issues (same bug manifesting elsewhere)
OUTPUT: Root cause documented + fix approach
```

### Phase 3: Security Check (If Applicable)
```
TRIGGER: Bug involves auth, data exposure, input handling, or user data
AGENTS: Security Engineer
TASKS: Assess security implications of the bug
GATE: Security Engineer clears or blocks before fix proceeds
```

### Phase 4: Fix Implementation
```
AGENTS: Domain Engineer
TASKS:
  - Implement targeted fix (minimum scope)
  - Add regression test that would have caught this bug
  - Update any related code paths
OUTPUT: Fix + regression test
RULE: Fix must be minimum scope. Do not refactor while fixing.
```

### Phase 5: Verification (QA Engineer)
```
AGENTS: QA Engineer
TASKS:
  - Verify fix resolves original issue
  - Verify regression test passes
  - Verify no new regressions introduced
OUTPUT: QA sign-off
```

### Phase 6: Review Gate (Reviewer)
```
AGENTS: Reviewer
GATE: Approved before deployment
```

### Phase 7: Deployment
```
For P0/P1: Expedited deployment with SRE oversight
For P2/P3: Standard deployment workflow
```

### Phase 8: Post-Mortem (P0/P1 only)
```
AGENTS: SRE, Documentation Engineer
TASKS:
  - Document incident timeline
  - Root cause + contributing factors
  - Action items to prevent recurrence
OUTPUT: Post-mortem doc in docs/post-mortems/
```

---

## Severity Fast-Track Rules

| Severity | Max Time to Mitigate | Phases Skipped |
|---|---|---|
| P0 | 1 hour | Documentation deferred, post-mortem async |
| P1 | 4 hours | Documentation deferred |
| P2 | 1 sprint | Standard workflow |
| P3 | Backlog | Standard workflow |
