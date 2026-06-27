# Workflow: Incident Response

## Trigger
- Automated alert fires at P0 or P1 severity
- User-reported complete service outage
- Security breach or data exposure detected
- SLO burn rate exceeds 2x for critical service

---

## Workflow

### Phase 1: Declare & Mobilize (SRE — <5 min)
```
AGENTS: SRE
TASKS:
  - Confirm incident is real (not false alarm)
  - Declare incident severity (P0/P1)
  - Assign Incident Commander (IC)
  - Open war room / incident channel
  - Notify stakeholders
OUTPUT: Incident declared, team assembled
```

### Phase 2: Mitigation First (IC + Domain Engineer — <30 min for P0)
```
RULE: Reduce user impact FIRST. Root cause is secondary.

MITIGATION OPTIONS (try in order):
  1. Rollback to last known good deployment
  2. Disable feature flag for affected feature
  3. Scale up infrastructure
  4. Activate circuit breaker / failover
  5. Rate limit or shed load

AGENTS: SRE, DevOps, Domain Engineer
OUTPUT: User impact reduced or eliminated
```

### Phase 3: Stabilize & Investigate (Domain Engineer + SRE)
```
AGENTS: Domain Engineer, SRE, Performance Engineer (if needed)
TASKS:
  - Once mitigated: investigate root cause
  - Use structured debugging: What changed? When did it start? What's the scope?
  - Check: recent deployments, config changes, dependency changes, traffic patterns
OUTPUT: Root cause identified
```

### Phase 4: Fix & Verify
```
AGENTS: Domain Engineer + Security Engineer (if security incident)
TASKS:
  - Implement proper fix (not just workaround if possible)
  - Verify fix resolves root cause
  - Test fix in staging (compressed timeline for P0)
  - Deploy with SRE monitoring
OUTPUT: Fix deployed, system stable
```

### Phase 5: All-Clear
```
AGENTS: SRE, IC
TASKS:
  - Confirm all SLOs recovered
  - Communicate all-clear to stakeholders
  - Close incident channel
  - Calculate total impact: users affected, duration, error budget consumed
OUTPUT: Incident closed
```

### Phase 6: Post-Mortem (All P0/P1 — within 5 business days)
```
AGENTS: SRE, Documentation Engineer, all responders
FORMAT: Blameless post-mortem
REQUIRED CONTENT:
  - Incident timeline (minute-by-minute)
  - User impact (duration, affected users, revenue impact)
  - Root cause (deep 5 Whys analysis)
  - Contributing factors (not the same as root cause)
  - What went well
  - What went poorly
  - Action items (owner + deadline)
  - SLO impact
OUTPUT: Post-mortem doc published, action items tracked
```

---

## Security Incident Fast-Track

If incident involves data breach, unauthorized access, or PII exposure:
1. Immediately loop in Security Engineer
2. Preserve logs (do not rotate)
3. Isolate affected systems before investigation
4. Legal/compliance notification may be required — escalate to CTO
5. Separate post-mortem with restricted access

---

## Communication Templates

### Incident Declared
```
INCIDENT [P0/P1]: [brief description]
Status: Investigating
Impact: [users/services affected]
IC: [name]
Updates every 15 min.
```

### All-Clear
```
INCIDENT RESOLVED: [brief description]
Duration: [start → end]
Impact: [users affected, features affected]
RCA: [1 sentence root cause]
Post-mortem: [link, due date]
```
