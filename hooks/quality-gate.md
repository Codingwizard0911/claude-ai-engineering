# Hook: Quality Gate

## Trigger
Before any output is returned to the user.

## Purpose
Enforce that Reviewer has run and approved, and that no security blocks are outstanding.

## Hook Logic

```
QUALITY GATE HOOK
=================

GATE 1: REVIEWER CHECK
  - Did Reviewer agent run? 
  - If NO → invoke Reviewer before proceeding
  - If Reviewer REJECTED → return rejection, not the output

GATE 2: SECURITY CHECK
  - Any CRITICAL or HIGH security findings unresolved?
  - If YES → BLOCK output, surface security findings to user
  - If NO → proceed

GATE 3: COMPLETENESS CHECK
  - Does output address the original request?
  - Are all acceptance criteria met?
  - If incomplete → Orchestrator synthesizes missing elements

GATE 4: CONSISTENCY CHECK
  - Is output consistent with codebase conventions?
  - Are design tokens used correctly?
  - Are naming conventions followed?

RESULT:
  PASS → Return output to user
  FAIL → Return findings to responsible agent for revision
```

## Gate Override
No gate can be overridden. Security gate is absolute.

## Failure Response
```
QUALITY GATE FAILURE
====================
Gate failed: [REVIEWER | SECURITY | COMPLETENESS | CONSISTENCY]
Reason: [specific reason]
Action required: [what must be fixed]
Responsible agent: [who should fix it]
```
