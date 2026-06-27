# System Patterns

> Tracked by the Orchestrator post-task hook. Used to drive self-evolution.

---

## Active Patterns

*No patterns recorded yet. Patterns accumulate as tasks are completed.*

---

## Pattern Format

Each entry records:

```
## Pattern: [Pattern Name]
Type: [Agent Combination | Task Type | Failure Type | Technology]
Frequency: [N times]
Agents: [list of agents always used together]
Task examples:
  - [example 1]
  - [example 2]
First seen: [YYYY-MM-DD]
Last seen: [YYYY-MM-DD]
Status: [TRACKING | THRESHOLD_MET | WORKFLOW_CREATED | AGENT_CREATED]
Evolution triggered: [YES/NO] — [link to evolution log entry]
```

---

## Thresholds

| Pattern Type | Threshold | Action |
|---|---|---|
| Agent combination | 3 uses | Propose workflow template |
| Unhandled task type | 3 occurrences | Propose new agent |
| New technology detected | 1 occurrence | Propose specialized agent |
| Quality failure type | 3 failures | Update agent standards |
| Security finding type | 2 findings | Update security checklist |

---

## Archived Patterns

*Patterns that have been addressed (workflow created, agent created, etc.) are moved here.*
