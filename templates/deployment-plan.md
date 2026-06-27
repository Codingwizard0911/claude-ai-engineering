# Template: Deployment Plan

## Deployment Plan: [Feature / Release Name]

**Date**: [YYYY-MM-DD]
**DevOps**: DevOps Engineer Agent
**SRE**: SRE Agent
**Environment**: [Staging | Production]
**Strategy**: [Rolling | Canary | Blue-Green]

---

## What Is Being Deployed

| Component | Current Version | New Version | Change Summary |
|---|---|---|---|
| [service A] | [v1.2.3] | [v1.3.0] | [summary] |

---

## Pre-Deployment Checklist

- [ ] All CI checks passing (build, test, lint, security)
- [ ] Docker images built and tagged with git SHA
- [ ] Staging deployment successful
- [ ] E2e tests passing in staging
- [ ] Rollback procedure documented and tested
- [ ] On-call engineer aware
- [ ] Deployment window confirmed (low-traffic period)
- [ ] Monitoring dashboards open
- [ ] Error budget check: [current budget remaining]

---

## Deployment Steps

### 1. Pre-deployment snapshot
- Record current error rate: [value]
- Record current p99 latency: [value]
- Record current active users: [value]

### 2. Deploy to [5% | staging | all]
- Command: [deployment command]
- Expected duration: [time]

### 3. Canary monitoring (if canary)
- Monitor for: [duration]
- Watch: error rate, latency, business metrics
- Auto-rollback threshold: error rate > [X]x baseline OR latency > [X]x baseline

### 4. Progression (if canary)
- 5% → 25%: after [N] minutes stable
- 25% → 100%: after [N] minutes stable

### 5. Post-deployment validation
- Smoke tests: [list key tests to run]
- Monitor for: [30 minutes | 1 hour]

---

## Rollback Plan

**Trigger**: Auto-rollback if error rate > 5x baseline OR manual trigger by SRE

**Rollback command**:
```
[exact rollback command]
```

**Expected rollback duration**: [time]
**Validation after rollback**: [how to confirm previous version is serving]

---

## Communication Plan

| Event | Notify | Channel |
|---|---|---|
| Deployment start | Team | [Slack channel] |
| Deployment complete | Team | [Slack channel] |
| Rollback triggered | Team + Management | [Slack + PagerDuty] |

---

## Post-Deployment

- [ ] Deployment log updated
- [ ] Runbook updated (if operational behavior changed)
- [ ] Monitoring stable for 30 minutes
- [ ] SRE declared deployment complete
