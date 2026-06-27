# Evolution Guide

## How the System Evolves

The agent system is designed to become more specialized over time. As patterns emerge from actual work, the system grows new capabilities.

---

## Automatic Evolution

The Orchestrator continuously monitors for patterns:

### Pattern: Same Agent Combination (3+ uses)
```
Detected: [AI Engineer + Backend Engineer + Security Engineer] used 4 times
→ Proposal: Create "AI Feature" workflow template
→ CTO approval
→ New file: workflows/ai-feature.md
→ Routing updated
```

### Pattern: Unhandled Task Type (3+ occurrences)
```
Detected: "data pipeline" tasks routed to Backend Engineer 3 times with no specialized support
→ Proposal: Create "Data Engineer" agent
→ CTO approval
→ New file: agents/data-engineer.md
→ Routing updated
```

### Pattern: New Technology
```
Detected: Rust appearing in project files for the first time
→ Proposal: Create "Rust Engineer" specialized agent
→ CTO approval
→ New file: agents/rust-engineer.md
```

### Pattern: Quality Failures
```
Detected: Reviewer rejecting [missing accessibility tests] 3 times
→ Proposal: Update QA Engineer standards to include accessibility test requirement
→ Auto-approved (standards update, not new agent)
→ agents/qa-engineer.md updated
```

---

## Manual Evolution

### Create a New Agent
```
/evolve --agent "Mobile Engineer: handles iOS/Android development with React Native and Swift/Kotlin"
```

The Orchestrator will:
1. Draft a full agent definition based on your description
2. Present it for CTO review
3. Create the file on approval

### Create a New Workflow
```
/evolve --workflow "api-versioning: workflow for safely versioning and deprecating API endpoints"
```

### Create a New Template
```
/evolve --template "post-mortem: incident post-mortem document"
```

### Update Standards
```
/evolve --standards "Add WebSocket security to security standards"
```

---

## Evolution Log

Every evolution is recorded in `memory/evolution-log.md`:

```
## Evolution 001 — 2024-01-15
Type: New Workflow
Trigger: Feature development workflow used 8 times with same agent pattern
Action: Created workflows/feature-development.md
CTO Approval: YES
Impact: Routing rules updated to auto-select this workflow for feature tasks
Result: Effective — reduced Orchestrator planning time by ~30%
```

---

## Pattern Detection

The Orchestrator tracks patterns in `memory/system-patterns.md`:

```
## Pattern: Full-Stack Feature
Frequency: 12 times
Agents: Orchestrator, Product Architect, Architect, Backend, Frontend, QA, Docs, Reviewer
First seen: 2024-01-10
Last seen: 2024-01-20
Status: WORKFLOW CREATED (workflows/feature-development.md)
```

---

## What Gets Evolved vs. What Stays Stable

### Evolves
- New specialized agents for new domains
- New workflow templates for recurring patterns
- New command shortcuts for common operations
- Routing rules (as new agents and patterns emerge)
- Agent quality standards (refined from Reviewer feedback)

### Stays Stable (Core Governance)
- The Orchestrator-first mandate
- The Reviewer-last mandate
- Security Engineer veto authority
- SRE production gate
- The escalation hierarchy

---

## Checking Evolution Status

```
/evolve --pattern    — show current pattern analysis
/status --patterns   — show recent patterns in memory
```

Check `memory/evolution-log.md` for history of all evolutions.
