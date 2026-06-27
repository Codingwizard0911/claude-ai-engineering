# Governance: Quality Policy

> Defines what "done" means. No output is complete until these criteria are satisfied.

---

## Definition of Done

### For Any Code Change
- [ ] Implementation matches requirements
- [ ] Tests written and passing (per coverage minimums in standards/engineering.md)
- [ ] No linting errors
- [ ] No TypeScript/type errors
- [ ] Security checklist cleared
- [ ] Performance budget not exceeded
- [ ] Documentation updated (if public API changed)
- [ ] Reviewer approved

### For Any UI Change
All of the above, plus:
- [ ] Matches design spec
- [ ] Works at all breakpoints (mobile/tablet/desktop)
- [ ] All component states implemented
- [ ] WCAG 2.1 AA accessibility verified
- [ ] Tested in Chrome, Firefox, Safari

### For Any Database Change
All code change criteria, plus:
- [ ] Migration (up) script written
- [ ] Migration (down) script written and tested
- [ ] Zero-downtime migration verified
- [ ] Index strategy documented
- [ ] Rollback tested on copy of production data

### For Any Production Deployment
All of the above, plus:
- [ ] SRE approved deployment plan
- [ ] Rollback procedure documented and tested
- [ ] Monitoring dashboards ready
- [ ] Canary or blue-green strategy in place
- [ ] On-call engineer aware

---

## Quality Levels

### Non-Negotiable (Cannot Ship Without)
- No security vulnerabilities rated CRITICAL or HIGH
- Tests passing
- Reviewer approved
- No production secrets in code

### Required (Must Fix Before Sprint End)
- Test coverage below minimum
- No error handling for known failure cases
- No documentation for new public APIs
- Accessibility failures

### Expected (Expected in PRs, Flag if Missing)
- Structured logging
- Performance metrics
- Changelog entry for user-facing changes

### Optional (Nice to Have, Not Enforced)
- Inline code comments for complex logic
- Additional test scenarios beyond minimum
- Performance optimizations

---

## Quality Metrics (Tracked Per Project)

| Metric | Target | Alert Threshold |
|---|---|---|
| Test coverage | > 80% | < 70% |
| Security CVEs (critical) | 0 | > 0 |
| Security CVEs (high) | 0 | > 0 |
| Build pass rate | > 95% | < 90% |
| Reviewer rejection rate | < 20% | > 35% |
| P0 incidents per month | 0 | > 1 |
| P1 incidents per month | < 2 | > 4 |
| Mean time to recovery | < 1 hour (P0) | > 2 hours |

---

## Quality Reviews

### Per-PR Quality Review
Reviewer agent runs on every PR output.

### Sprint Quality Review
At end of each sprint, Orchestrator reviews:
- Reviewer rejection patterns
- Test coverage trends
- Incident count and severity
- Security finding trends

Output: Sprint quality report → update agent standards if patterns found

### Quarterly Quality Audit
Full audit of:
- All active agents (are standards current?)
- All workflows (are they being followed?)
- All routing rules (are they correct?)
- Dependency security (CVE scan of all services)
- Architecture fitness (does current architecture match documented architecture?)

---

## Non-Compliance Handling

| Violation | Response |
|---|---|
| Critical security finding shipped | Immediate rollback + Security incident |
| Tests not written | PR rejected by Reviewer, cannot merge |
| No documentation for public API | PR rejected by Reviewer |
| Reviewer bypassed | Flagged, mandatory remediation PR |
| Security review bypassed | Treat as security incident |
