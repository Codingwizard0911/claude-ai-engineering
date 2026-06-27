# Workflow: Security Review

## Trigger
- Any PR touching authentication or authorization code
- Any PR introducing new external API integration
- Any PR handling PII or sensitive data
- Any PR modifying cryptography, key management, or secrets handling
- Scheduled: quarterly security review of all services
- Security incident or vulnerability report

## Applicable Complexity
L2–L5 (security concerns can elevate any task)

---

## Workflow

### Phase 1: Scope Definition (Orchestrator + Security Engineer)
```
AGENTS: Security Engineer
TASKS:
  - Identify what is being reviewed
  - Classify sensitivity level (Low / Medium / High / Critical)
  - Define review scope (which files, which systems)
OUTPUT: Review scope document
```

### Phase 2: Threat Model (Security Engineer)
```
AGENTS: Security Engineer, Architect (for design questions)
TASKS:
  - STRIDE analysis on the change/system
  - Identify trust boundaries
  - Map data flows and identify sensitive data
  - Identify attack surface
OUTPUT: Threat model document with identified risks
```

### Phase 3: Code Review (Security Engineer)
```
AGENTS: Security Engineer
TASKS:
  - OWASP Top 10 checklist
  - Injection vulnerability check (SQL, command, LDAP, etc.)
  - Authentication/authorization implementation review
  - Cryptography implementation review
  - Secrets handling review
  - Dependency CVE scan
  - Input validation review
OUTPUT: Security findings list with severity ratings
```

### Phase 4: Fix Implementation (Domain Engineer under Security guidance)
```
TRIGGER: Any CRITICAL or HIGH findings
AGENTS: Security Engineer + responsible domain engineer
TASKS:
  - Engineer implements fixes per Security Engineer specification
  - Security Engineer reviews each fix
GATE: Security Engineer approves each fix
```

### Phase 5: Verification
```
AGENTS: Security Engineer, QA Engineer
TASKS:
  - Re-verify all findings are resolved
  - Run automated security tests
  - Verify no new issues introduced by fixes
OUTPUT: Final security review report
```

### Phase 6: Documentation
```
AGENTS: Documentation Engineer
TASKS:
  - Document security controls implemented
  - Update threat model documentation
  - Update security runbook if incident response changed
```

### Phase 7: Review Gate
```
AGENTS: Reviewer + Security Engineer (dual sign-off for Critical/High risk)
GATE: Both must approve before any security-sensitive work ships
```

---

## Security Severity Fast-Track

| Finding Severity | Resolution Requirement |
|---|---|
| CRITICAL | Fix before any deployment. Security Engineer veto until resolved. |
| HIGH | Fix before production deployment |
| MEDIUM | Fix before end of sprint |
| LOW | Tracked as tech debt with timeline |
| INFORMATIONAL | Documented, no required action |
