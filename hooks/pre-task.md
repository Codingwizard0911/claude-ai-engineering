# Hook: Pre-Task

## Trigger

Before any task begins execution.

## Purpose

Ensure the Orchestrator runs first, model is selected, context is loaded, and the correct workflow is chosen.

## Hook Logic

```text
PRE-TASK HOOK
=============

0. MODEL SELECTION (runs first, every time)
   LOAD: routing/model-selection.md
   SCAN: prompt keywords -> map to complexity tier
   SELECT:
     Opus   -> architecture / security / AI / incident P0/P1 / code review
     Sonnet -> feature / bug / UI / database / deploy / performance [DEFAULT]
     Haiku  -> trivial / config / status / simple fix / changelog
   OUTPUT: "MODEL: [model-id] - [reason]"
   NOTIFY: if current model != selected model, show /model switch command

1. LOAD CLAUDE.md
   Confirm: agent system is active and operative

2. LOAD agents/orchestrator.md
   Confirm: Orchestrator will run before any other agent

3. IDENTIFY task type:
   - Feature    -> load workflows/feature-development.md
   - Bug        -> load workflows/bug-fix.md
   - Design     -> load workflows/design-change.md
   - Run / Test -> load workflows/localhost-testing.md
   - Arch       -> load workflows/architecture-change.md
   - Security   -> load workflows/security-review.md
   - Deployment -> load workflows/deployment.md
   - Performance-> load workflows/performance-optimization.md
   - Incident   -> load workflows/incident-response.md
   - Default    -> load workflows/default.md

4. LOAD routing/rules.md
   Select agents based on routing rules

5. VERIFY:
   - No unresolved security blocks
   - Error budget check (if production deployment)
   - Required context available

6. PROCEED to Orchestrator analysis
```

## Bypass Conditions

None. This hook runs for every task without exception.
