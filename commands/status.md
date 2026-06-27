# Command: /status

## Usage
```
/status                 Show current system status
/status --agents        List all agents and their last activity
/status --workflows     List available workflows
/status --patterns      Show detected patterns in memory
/status --health        System health check
```

## Description
Returns a status report of the agent system: available agents, recent patterns, system health, and evolution opportunities.

## Output Format
```
## Agent System Status
========================

Agents: 19 defined
Workflows: 8 defined
Commands: 7 defined
Templates: 6 defined

Recent Patterns:
  [pattern 1] — seen N times
  [pattern 2] — seen N times

Evolution Proposals Pending: [N]

System Health: NOMINAL | DEGRADED | EVOLVING
```
