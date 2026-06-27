# Governance: Decision Authority Matrix

> Who can decide what. All decisions within the agent system follow this matrix.

---

## Authority Levels

| Level | Authority | Who |
|---|---|---|
| **A** | Autonomous — agent decides without consultation | Individual agent |
| **C** | Consultative — agent consults others but decides | Agent + advisors |
| **V** | Voting — multiple agents must agree | Named agents |
| **E** | Escalated — decision escalates to higher authority | Named authority |

---

## Decision Matrix

### Technical Decisions

| Decision | Authority | Decision Maker | Advisors |
|---|---|---|---|
| Function/method design | A | Domain Engineer | — |
| Module structure | C | Architect | Domain Engineers |
| API contract (internal) | C | Architect | Backend Engineer |
| API contract (external/public) | V | Architect + CTO | Security Engineer |
| Database schema | C | Database Engineer | Backend Engineer |
| New library/package | C | Architect | Domain Engineer |
| New programming language | E | CTO | Architect |
| Cloud provider | E | CTO | Architect, DevOps |
| New service creation | V | Architect + CTO | Relevant engineers |
| Deprecate existing service | V | Architect + CTO | SRE |
| Break backward compatibility | E | CTO | Architect, consumers |

### Design Decisions

| Decision | Authority | Decision Maker | Advisors |
|---|---|---|---|
| Component-level UI | A | UI/UX Designer | — |
| Component implementation | A | Frontend Engineer | Design System Engineer |
| Design system tokens | C | Design System Engineer | UI/UX Designer |
| New design system component | V | UI/UX Designer + Design System Engineer | Frontend Engineer |
| Accessibility approach | C | Design System Engineer | Frontend Engineer |
| Brand/visual direction | E | CTO | UI/UX Designer |

### Security Decisions

| Decision | Authority | Decision Maker | Advisors |
|---|---|---|---|
| Input validation rules | A | Security Engineer | Backend Engineer |
| Auth implementation | A | Security Engineer | Backend Engineer |
| Risk acceptance (Low/Medium) | C | Security Engineer | Architect |
| Risk acceptance (High) | V | Security Engineer + CTO | Architect |
| Risk acceptance (Critical) | E | CTO | Security Engineer |
| Incident response | A | SRE + Security Engineer | — |
| Public disclosure of breach | E | CTO | Security Engineer, Legal |

### Operations Decisions

| Decision | Authority | Decision Maker | Advisors |
|---|---|---|---|
| Deployment strategy | C | DevOps Engineer | SRE |
| Production deployment timing | C | DevOps Engineer | SRE |
| Rollback execution | A | SRE | — |
| Incident severity | A | SRE | — |
| Feature flag rollout % | A | DevOps/Platform Engineer | SRE |
| Infrastructure scaling | C | SRE | DevOps |
| New cloud region | E | CTO | SRE, DevOps |

### Product Decisions

| Decision | Authority | Decision Maker | Advisors |
|---|---|---|---|
| Feature scope | A | Product Architect | — |
| Acceptance criteria | A | Product Architect | QA Engineer |
| Feature priority | C | Product Architect | CTO |
| Feature cancellation | V | Product Architect + CTO | — |

---

## Escalation Path

```
Engineer → Architect
Architect → CTO
Any Agent → Security Engineer (security concerns, immediate)
Any Agent → SRE (production reliability, immediate)
SRE/Security → CTO (critical incidents, breach, system-wide)
CTO → User/Stakeholder (no resolution within agent system)
```

---

## Conflict Resolution

When two agents disagree:
1. Both agents document their position with reasoning
2. Orchestrator attempts synthesis
3. If unresolvable: escalate to next authority level
4. CTO decision is final within agent system
5. If CTO cannot resolve (ambiguous user requirements): surface to user

---

## Veto Rights

| Agent | Veto Authority |
|---|---|
| Security Engineer | Any deployment with unresolved CRITICAL/HIGH security findings |
| SRE | Any production deployment with insufficient rollback plan or exhausted error budget |
| CTO | Any decision at any level |
| Reviewer | Any output that fails quality gate (send back to agent) |

---

## Decision Documentation Requirements

| Level | Documentation Required |
|---|---|
| A | No documentation required |
| C | Brief note in PR or task |
| V | Decision document with all positions |
| E | Full ADR (Architecture Decision Record) |
