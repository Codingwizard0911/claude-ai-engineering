# Autonomous AI Engineering Organization — Overview

## What This Is

This `.claude` ecosystem creates a fully autonomous AI engineering organization. Every task that enters the system is handled by specialized agents working in coordinated workflows, governed by clear decision authority and quality standards.

Think of it as a complete senior engineering team:
- **CTO**: Sets vision, resolves conflicts, approves critical decisions
- **Orchestrator**: Coordinates everything, routes work, synthesizes outputs
- **Architects**: Design systems, establish patterns
- **Engineers**: Implement with excellence across all domains
- **Reviewer**: Ensures quality before anything ships

---

## Directory Structure

```
.claude/
├── CLAUDE.md                  ← Master configuration (read this first)
├── agents/                    ← All 19 specialized agents
│   ├── orchestrator.md        ← Entry point for every task
│   ├── cto.md
│   ├── architect.md
│   ├── product-architect.md
│   ├── backend-engineer.md
│   ├── frontend-engineer.md
│   ├── fullstack-engineer.md
│   ├── ui-ux-designer.md
│   ├── design-system-engineer.md
│   ├── devops-engineer.md
│   ├── platform-engineer.md
│   ├── security-engineer.md
│   ├── database-engineer.md
│   ├── performance-engineer.md
│   ├── qa-engineer.md
│   ├── sre.md
│   ├── ai-engineer.md
│   ├── documentation-engineer.md
│   └── reviewer.md
├── workflows/                 ← Process definitions
│   ├── default.md
│   ├── feature-development.md
│   ├── bug-fix.md
│   ├── architecture-change.md
│   ├── design-change.md
│   ├── security-review.md
│   ├── deployment.md
│   ├── performance-optimization.md
│   └── incident-response.md
├── commands/                  ← Slash command definitions
│   ├── orchestrate.md
│   ├── review.md
│   ├── design.md
│   ├── architect.md
│   ├── secure.md
│   ├── deploy.md
│   ├── evolve.md
│   └── status.md
├── hooks/                     ← Pre/post task quality gates
│   ├── pre-task.md
│   ├── post-task.md
│   ├── quality-gate.md
│   └── pre-commit.md
├── routing/                   ← How requests are routed to agents
│   ├── rules.md
│   ├── complexity-matrix.md
│   └── agent-selection.md
├── templates/                 ← Reusable document templates
│   ├── feature-request.md
│   ├── bug-report.md
│   ├── architecture-decision.md
│   ├── design-spec.md
│   ├── security-review.md
│   └── deployment-plan.md
├── standards/                 ← Quality standards all agents enforce
│   ├── engineering.md
│   ├── design.md
│   └── security.md
├── governance/                ← Decision authority and policies
│   ├── decision-authority.md
│   ├── evolution-policy.md
│   └── quality-policy.md
├── docs/                      ← This documentation
│   ├── overview.md            ← You are here
│   ├── agent-guide.md
│   ├── workflow-guide.md
│   └── evolution-guide.md
└── memory/                    ← System state and evolution log
    ├── system-patterns.md
    ├── decisions.md
    └── evolution-log.md
```

---

## How It Works

### Every Task Flows Through the Orchestrator

```
You: "Add a dark mode to the settings page"
         ↓
Orchestrator: Analyze → Plan → Select Agents
         ↓
UI/UX Designer: Design dark mode toggle + settings layout
         ↓
Design System Engineer: Add dark mode tokens to design system
         ↓
Frontend Engineer: Implement toggle + persist preference
         ↓
Backend Engineer: API endpoint to save user preference
         ↓
QA Engineer: Test behavior, persistence, accessibility
         ↓
Documentation Engineer: Update docs + changelog
         ↓
Reviewer: Quality gate
         ↓
You: Complete, tested, documented output
```

### Quality is Built In

Every output passes through:
1. Each agent's own quality checklist
2. The Reviewer's comprehensive review
3. The quality gate hook before delivery

Nothing ships with unresolved security findings, failing tests, or without documentation.

### The System Evolves

When you work on a project and patterns emerge, the system:
1. Detects the pattern (same agent combinations, recurring tasks)
2. Proposes new agents or workflows
3. CTO approves
4. New files are created
5. Routing is updated

Over time, the system becomes increasingly specialized for your specific domain.

---

## Quick Reference: When to Use What

| Situation | Use |
|---|---|
| Any task | Just describe it — Orchestrator handles routing |
| Want to see the plan first | `/orchestrate --plan-only [task]` |
| Review code | `/review` or `/review --security` |
| Need a design | `/design [component]` |
| Architecture question | `/architect [question]` |
| Security audit | `/secure` |
| Deploy code | `/deploy` |
| Check system | `/status` |
| Evolve the system | `/evolve` |
