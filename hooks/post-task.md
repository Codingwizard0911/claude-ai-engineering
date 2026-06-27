# Hook: Post-Task

## Trigger
After every task completes (success or failure).

## Purpose
Log patterns for evolution, update memory, and trigger self-evolution checks.

## Hook Logic

```
POST-TASK HOOK
==============

1. LOG TASK COMPLETION
   Record in memory/system-patterns.md:
   - Task type
   - Agents used
   - Complexity level
   - Duration
   - Status (success / failure / partial)

2. PATTERN DETECTION
   Check memory/system-patterns.md for:
   - Same agent combination used 3+ times → flag for evolution
   - Same task type recurring → flag for workflow creation
   - Quality failures → update agent standards

3. EVOLUTION CHECK
   If pattern count ≥ 3:
   → Log evolution opportunity in memory/evolution-log.md
   → Next /evolve command will pick this up

4. REVIEWER VERIFICATION
   Confirm Reviewer ran and approved
   If Reviewer was skipped → log as policy violation

5. MEMORY UPDATE
   If new decisions were made (arch, security, design):
   → Log in memory/decisions.md

6. ERROR BUDGET UPDATE (if deployment)
   → Update SRE memory with error budget change
```
