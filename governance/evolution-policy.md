# Governance: Evolution Policy

> Governs how the agent system evolves over time. Self-evolution is automatic but governed.

---

## Evolution Principles

1. **Evidence-based**: New agents and workflows are created based on observed patterns, not speculation
2. **Additive first**: Add before removing; deprecate before deleting
3. **Documented**: Every evolution is logged in `memory/evolution-log.md`
4. **Reversible**: New additions can be removed; no evolution is irreversible
5. **CTO-governed**: All evolution proposals are reviewed by CTO agent before application

---

## Triggers for Evolution

### Automatic Triggers (Orchestrator detects)

| Trigger | Threshold | Action |
|---|---|---|
| Same agent combination used | 3+ times | Propose new workflow template |
| Recurring unhandled task type | 3+ occurrences | Propose new agent |
| New technology in project | First detection | Propose new specialized agent |
| Reviewer rejection pattern | Same type 3+ times | Update agent quality standards |
| Security finding pattern | Same type 2+ times | Update security checklist |
| Performance issue pattern | Same type 3+ times | Update performance standards |

### Manual Triggers (User or CTO initiates)

- User identifies gap in agent coverage
- User requests specialized capability
- Post-mortem action item requires new agent/workflow
- New product domain entered

---

## Evolution Process

### Step 1: Pattern Detection
```
Orchestrator detects trigger
→ Log in memory/system-patterns.md
→ Note: pattern type, count, first/last seen, description
```

### Step 2: Proposal
```
When threshold met:
→ Orchestrator drafts proposal
→ Proposal includes:
   - What: new agent / workflow / command / template / standard update
   - Why: evidence (pattern count, examples)
   - Content: draft of the new file
   - Impact: what changes in the routing rules
```

### Step 3: CTO Review
```
CTO agent reviews proposal:
→ APPROVE: proceed to creation
→ REVISE: modify proposal and resubmit
→ REJECT: log reason, close proposal
```

### Step 4: Creation
```
On CTO approval:
→ Create new file in appropriate directory
→ Update routing/rules.md if routing changes
→ Update routing/agent-selection.md if new agent
→ Update CLAUDE.md agent table if new agent
→ Log evolution in memory/evolution-log.md
```

### Step 5: Validation
```
After first use of new agent/workflow:
→ Reviewer evaluates effectiveness
→ If effective: mark as established
→ If ineffective: propose revision or deprecation
```

---

## Agent Lifecycle

```
PROPOSED → ACTIVE → ESTABLISHED → DEPRECATED → RETIRED

PROPOSED:    Draft filed, CTO review pending
ACTIVE:      Approved and in use, not yet proven
ESTABLISHED: Proven effective in 5+ tasks
DEPRECATED:  Marked for retirement, not used for new tasks
RETIRED:     File archived, routing rules updated
```

---

## Deprecation Policy

An agent or workflow can be deprecated when:
- It has not been used in 60 days (auto-trigger: Orchestrator detects)
- A more specialized agent covers its scope entirely
- The domain it covers is no longer relevant to the project

Deprecation process:
1. CTO approval required
2. Mark status as DEPRECATED in the file header
3. Update routing rules to route to replacement
4. Archive after 30 days with no usage

---

## Versioning

Agent files are versioned in their header:
```yaml
version: 1.0.0
status: ACTIVE
created: YYYY-MM-DD
last-updated: YYYY-MM-DD
```

Version bump rules:
- `PATCH`: Minor clarification, no behavior change
- `MINOR`: New capability added to existing agent
- `MAJOR`: Fundamental role, scope, or authority change

---

## Evolution Log Format
See `memory/evolution-log.md` for the running log.

Each entry:
```
## Evolution [NNN] — [YYYY-MM-DD]
Type: [New Agent | New Workflow | Updated Standards | New Command | Deprecated Agent]
Trigger: [pattern description and count]
Action: [what was created/changed/removed]
CTO Approval: [YES / N/A for auto-approved changes]
Impact: [what routing changed]
Result: [effectiveness after first use]
```
