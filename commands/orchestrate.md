# Command: /orchestrate

## Usage
```
/orchestrate [task description]
/orchestrate feature: Add dark mode toggle to settings
/orchestrate bug: Login fails for users with SSO on Safari
/orchestrate design: Redesign the onboarding flow
/orchestrate arch: Evaluate switching from REST to GraphQL
```

## Description
Explicitly invokes the Orchestrator agent on a task. Produces a full execution plan before any work begins. Useful for complex tasks where you want to see and approve the plan first.

## Behavior
1. Load `agents/orchestrator.md`
2. Load `routing/rules.md` + `routing/complexity-matrix.md`
3. Produce: complexity level, agent list, execution plan, estimated effort
4. Wait for user confirmation before executing (unless `--auto` flag used)
5. Execute the plan
6. Return output through Reviewer

## Flags
```
--auto          Execute plan without waiting for confirmation
--plan-only     Show plan only, do not execute
--agents        Show which agents will be involved
--complexity    Show only the complexity assessment
```

## Example Output
```
ORCHESTRATOR PLAN
=================
Task: Add dark mode toggle to settings page
Complexity: L3 (Moderate)

Agents:
  1. UI/UX Designer → Design dark mode toggle component + settings page layout
  2. Design System Engineer → Implement dark mode tokens in design system
  3. Frontend Engineer → Implement toggle UI + persist preference
  4. Backend Engineer → API endpoint to save user preference
  5. QA Engineer → Test toggle behavior, persistence, accessibility
  6. Reviewer → Final quality gate

Execution: Sequential (design → implementation → QA → review)
Estimated effort: ~4 hours

Proceed? [Y/N]
```
