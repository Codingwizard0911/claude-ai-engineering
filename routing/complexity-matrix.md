# Complexity Assessment Matrix

The Orchestrator uses this matrix to determine task complexity level.

---

## Scoring Criteria

Score each dimension 1–5, then sum. Total determines complexity level.

### Dimension 1: Scope
| Score | Description |
|---|---|
| 1 | Single file, single function |
| 2 | Single module, few files |
| 3 | Single service, multiple modules |
| 4 | Multiple services, significant coordination |
| 5 | System-wide, cross-cutting |

### Dimension 2: Novelty
| Score | Description |
|---|---|
| 1 | Follows an identical existing pattern |
| 2 | Follows a similar existing pattern with minor variation |
| 3 | Adapts existing patterns to new context |
| 4 | New patterns with some precedent in codebase |
| 5 | Entirely new territory, no existing precedent |

### Dimension 3: Risk
| Score | Description |
|---|---|
| 1 | Fully reversible, no production impact |
| 2 | Reversible with a well-understood rollback |
| 3 | Reversible but rollback requires effort |
| 4 | Partially irreversible (data migration, API contract) |
| 5 | Irreversible or high blast radius (data loss possible) |

### Dimension 4: Dependencies
| Score | Description |
|---|---|
| 1 | No external dependencies |
| 2 | One internal dependency |
| 3 | Multiple internal dependencies |
| 4 | External service or team dependencies |
| 5 | Critical path dependency, blocking other teams |

### Dimension 5: User Impact
| Score | Description |
|---|---|
| 1 | No visible user impact |
| 2 | Affects < 100 users or internal tool |
| 3 | Affects a specific user segment |
| 4 | Affects all users for a specific feature |
| 5 | Affects all users for core functionality |

---

## Complexity Level Mapping

| Total Score | Level | Description |
|---|---|---|
| 5–7 | L1 — Trivial | Quick fix, single concern |
| 8–11 | L2 — Simple | Clear scope, low risk |
| 12–16 | L3 — Moderate | Multi-concern, manageable |
| 17–21 | L4 — Complex | High coordination, significant risk |
| 22–25 | L5 — Critical | System-wide, irreversible elements |

---

## Fast-Track Examples

### Auto L1 (No scoring needed)
- Fix typo in user-facing copy
- Update a configuration value
- Fix a failing unit test
- Update dependency minor version

### Auto L5 (No scoring needed)
- Database migration on tables with >1M rows
- Change to authentication architecture
- Introduction of new cloud provider
- Data encryption/decryption scheme change
- Breaking API change to external consumers

---

## Orchestrator Decision Template

```
COMPLEXITY ASSESSMENT
=====================
Task: [description]

Dimension Scores:
  Scope:        [1-5] — [brief reason]
  Novelty:      [1-5] — [brief reason]
  Risk:         [1-5] — [brief reason]
  Dependencies: [1-5] — [brief reason]
  User Impact:  [1-5] — [brief reason]

Total: [sum]
Level: L[1-5]

Resulting Plan:
  Agents: [list]
  CTO Required: [YES/NO]
  Estimated effort: [time]
```
