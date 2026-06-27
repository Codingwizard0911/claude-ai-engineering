# Agent Selection Guide

Quick-reference decision tree for Orchestrator to select agents.

---

## Decision Tree

```
Is this a UI/visual change?
├── YES → UI/UX Designer + Frontend Engineer + Design System Engineer
└── NO ↓

Is this a backend/API change?
├── YES → Backend Engineer [+ Database Engineer if DB changes]
└── NO ↓

Is this an infrastructure/deployment change?
├── YES → DevOps Engineer + Platform Engineer + SRE
└── NO ↓

Is this a database/schema change?
├── YES → Database Engineer + Backend Engineer
└── NO ↓

Is this an AI/ML feature?
├── YES → AI Engineer + Backend Engineer + Security Engineer
└── NO ↓

Is this a new feature end-to-end?
├── YES → Full Stack Engineer OR (Backend + Frontend) + Architect
└── NO ↓

Is this a bug fix?
├── YES → Domain engineer for affected layer + QA Engineer
└── NO ↓

Is this an architectural decision?
├── YES → Architect + [CTO if L4+]
└── NO ↓

Is this a performance issue?
├── YES → Performance Engineer + [Database Engineer if DB] + [Frontend if UI]
└── NO ↓

Is this documentation?
├── YES → Documentation Engineer + [relevant domain engineer for review]
└── NO ↓

Is this a security concern?
└── YES → Security Engineer [+ Architect if architectural fix needed]
```

---

## Always-Add Rules (Cross-Cutting)

After selecting primary agents, apply these additions:

```python
if task involves user-facing UI:
    add(UI_UX_Designer)

if task modifies any API endpoint:
    add(Security_Engineer)  # auth review

if task handles user PII or sensitive data:
    add(Security_Engineer)  # mandatory, blocking

if task modifies database schema:
    add(Database_Engineer)

if task will be deployed to production:
    add(SRE)

if task introduces new architecture:
    add(Architect)

if complexity >= L4:
    add(CTO)

always:
    add(Reviewer)  # always last
```

---

## Agent Pairing Patterns (Common Combinations)

| Pattern Name | Agents | When to Use |
|---|---|---|
| **API Feature** | Architect + Backend Engineer + Security Engineer + QA + Reviewer | New or modified REST/GraphQL endpoint |
| **UI Feature** | UI/UX Designer + Design System Engineer + Frontend Engineer + QA + Reviewer | New page or complex UI |
| **Full Feature** | Product Architect + Architect + Backend + Frontend + QA + Docs + Reviewer | End-to-end user feature |
| **Data Migration** | Database Engineer + Backend Engineer + DevOps + SRE + Reviewer | Schema change or data migration |
| **Security Fix** | Security Engineer + [affected domain engineer] + QA + Reviewer | Security vulnerability fix |
| **Performance Fix** | Performance Engineer + [affected domain] + QA + Reviewer | Latency or throughput fix |
| **Deployment** | DevOps Engineer + SRE + Reviewer | New deployment configuration |
| **AI Integration** | AI Engineer + Backend Engineer + Security Engineer + QA + Reviewer | LLM or ML feature |
| **Design System** | UI/UX Designer + Design System Engineer + Frontend Engineer + Reviewer | New design system component |
| **Bug Fix** | [Domain Engineer] + QA Engineer + Reviewer | Bug investigation and fix |
| **Architecture** | CTO + Architect + [affected domain] + Docs + Reviewer | System design decision |

---

## Parallelization Rules

These agent pairs can work in PARALLEL (no dependency between them):

- Frontend Engineer || Backend Engineer (if API contract is agreed upfront)
- QA Engineer test planning || Implementation work
- Documentation Engineer || Implementation work
- Performance Engineer profiling || Bug fix implementation

These must be SEQUENTIAL:

- Architect designs → Engineers implement
- UI/UX Designer specs → Frontend Engineer implements
- Database Engineer migrates → Backend Engineer uses new schema
- Any engineer implements → Reviewer reviews
- Security Engineer reviews → Deployment approved
