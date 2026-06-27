# Workflow: Default (All Tasks)

> This workflow governs every task that enters the system. It is the foundation all specialized workflows build upon.

---

## Entry Condition
Any user request.

## Workflow Steps

### Step 1 — Orchestrator Activation
```
SYSTEM: Load agents/orchestrator.md
ACTION: Orchestrator analyzes the request
OUTPUT: Complexity level (L1–L5) + Agent list + Execution plan
```

### Step 2 — Routing
```
SYSTEM: Load routing/rules.md, routing/agent-selection.md
ACTION: Orchestrator selects agents per routing rules
OUTPUT: Ordered agent execution plan
```

### Step 3 — Pre-flight Checks
```
ACTION: Orchestrator verifies:
  - No unresolved blockers
  - Required context is available
  - Complexity level is appropriate
  - Cross-cutting agents added (Security, SRE, etc.)
```

### Step 4 — Execution
```
FOR each agent in plan:
  LOAD: agents/{agent-name}.md
  PASS: task + context + prior outputs
  EXECUTE: Agent performs its work
  COLLECT: Output + status + handoff notes
  IF BLOCKED: Orchestrator resolves blocker before continuing
```

### Step 5 — Review Gate
```
LOAD: agents/reviewer.md
PASS: All agent outputs + original requirements
EXECUTE: Reviewer runs full checklist
IF REJECTED:
  Orchestrator routes feedback to responsible agents
  Agents revise
  Reviewer re-reviews
  Max 3 revision cycles before CTO escalation
IF APPROVED:
  Proceed to Step 6
```

### Step 6 — Synthesis
```
ACTION: Orchestrator synthesizes all outputs
OUTPUT: Single coherent response with:
  - What was done
  - What agents were involved
  - Any open questions or follow-ups
  - Recommendations for next steps
```

### Step 7 — Self-Evolution Check
```
ACTION: Orchestrator checks:
  - Was a new pattern identified? → Log in memory/system-patterns.md
  - Was a recurring pattern seen 3+ times? → Propose new agent/workflow
  - Was a quality failure seen? → Update relevant agent standards
```

---

## Success Criteria
- User request is fully addressed
- All quality gates passed
- Reviewer approved
- Output is coherent and complete

## Failure Handling
- Blocker from agent → Orchestrator resolves or escalates
- Reviewer rejection after 3 cycles → Escalate to CTO
- Security block → Halt all work, surface to user
- Missing context → Orchestrator asks user before proceeding
