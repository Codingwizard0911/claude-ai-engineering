# Workflow: Deployment

## Trigger
- Feature or fix is code-complete and approved by Reviewer
- Scheduled release
- Emergency hotfix (P0/P1 incident)

---

## Workflow

### Phase 1: Pre-Deployment Checklist (DevOps + SRE)
```
AGENTS: DevOps Engineer, SRE
TASKS:
  □ All tests passing in CI (build, unit, integration, e2e)
  □ Security scan clean (no critical/high CVEs)
  □ Docker image built, tagged with git SHA
  □ Rollback procedure documented and tested
  □ Deployment window defined (low-traffic preferred)
  □ On-call engineer aware of deployment
  □ Monitoring dashboard ready
  □ Canary/blue-green strategy defined
  □ Error budget check (SRE): sufficient budget remaining
OUTPUT: Pre-deployment sign-off
GATE: SRE must approve before deployment starts
```

### Phase 2: Staging Deployment (DevOps)
```
AGENTS: DevOps Engineer, QA Engineer
TASKS:
  - Deploy to staging environment
  - Run smoke tests
  - Run e2e tests against staging
  - Validate new monitoring signals work
  - Validate rollback procedure in staging
OUTPUT: Staging deployment success + test results
GATE: All smoke tests pass before production deployment
```

### Phase 3: Production Deployment (DevOps + SRE)
```
STRATEGY: Canary (default) | Blue-Green (high risk) | Rolling (low risk)

Canary Progression:
  1. Deploy to 5% of traffic
  2. Monitor for 10 minutes: error rate, latency, business metrics
  3. If stable: progress to 25%
  4. Monitor for 10 minutes
  5. If stable: progress to 100%

Auto-Rollback Triggers:
  - Error rate > 5x pre-deployment baseline
  - p99 latency > 2x pre-deployment baseline
  - Any P0 alert fires

GATE: SRE monitors throughout progression, approves each step
```

### Phase 4: Post-Deployment Validation (SRE + QA)
```
AGENTS: SRE, QA Engineer
TASKS (first 30 minutes post-deploy):
  - Monitor error rate
  - Monitor latency (p50/p95/p99)
  - Monitor business metrics (if applicable)
  - Verify new features working in production
  - Verify no regressions in existing features
OUTPUT: Deployment success confirmation
```

### Phase 5: Documentation (Documentation Engineer)
```
TASKS:
  - Update deployment log
  - Update runbook with any new operational notes
  - Note any changes to monitoring/alerting
```

---

## Emergency Deployment (P0/P1 Hotfix)

Compressed timeline, same gates:
1. Fix implemented + reviewed (Security if applicable)
2. Unit + regression tests only (skip full e2e)
3. Staging deploy + smoke test (5 min)
4. Production deploy with SRE on standby
5. Full validation async

---

## Rollback Procedure

When auto-rollback triggers OR SRE decides to rollback:
1. Trigger rollback (automated or manual)
2. Verify traffic serving from previous version
3. Confirm error rate returns to baseline
4. Declare incident (P1 minimum)
5. Investigate root cause before re-deploy
