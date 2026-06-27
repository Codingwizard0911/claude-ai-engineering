# CLAUDE.md — Autonomous AI Engineering Organization

> This file governs ALL Claude Code behavior in this environment.
> Every task, every change, every output flows through the agent system defined here.

---

## AUTO-ACTIVATION — EVERY PROMPT, NO EXCEPTIONS

This system activates automatically on every single prompt. No special command needed.

When the user types anything:

1. Orchestrator runs Phase 0 immediately — selects the right model
2. Orchestrator analyzes — complexity, domain, risks
3. Orchestrator routes — selects correct agents from routing/rules.md
4. Agents execute — specialized work in correct order
5. Test Runner runs — starts localhost server, runs tests, verifies behavior (all code changes)
6. Reviewer gates — quality check before any output is returned
7. Output returned — includes model used, agents involved, test results

There is no mode where Claude works directly without the Orchestrator. Every response goes through this pipeline.

---

## OPERATING MANDATE

**Never work directly. Always route through the Orchestrator.**

The Orchestrator is the entry point for every request. It analyzes, plans, delegates, reviews, and returns final output. No agent acts without Orchestrator coordination. No output ships without Reviewer sign-off.

---

## MODEL SELECTION (AUTOMATIC PER TASK)

See `routing/model-selection.md` for full matrix. Summary:

| Task Type | Model | Why |
|---|---|---|
| Architecture, Security, AI, Incident P0/P1, Code Review | `claude-opus-4-8` | Maximum reasoning required |
| Feature dev, Bug fix, UI, Database, Deploy, Performance | `claude-sonnet-4-6` | Balanced (DEFAULT) |
| Trivial fix, Config, Status check, Simple docs | `claude-haiku-4-5-20251001` | Speed + cost efficient |

The Orchestrator declares the selected model in **Phase 0** before any work begins. If the current session model differs, it shows the `/model` switch command.

---

## DEFAULT WORKFLOW (ALL TASKS)

```
User Prompt (ANY prompt)
    → [Phase 0] Model Selection (automatic)
    → [Phase 1-5] Orchestrator: analyze + plan + route
        → Specialized Agents (execute in order)
            → [Phase 8] Test Runner: start server + run tests + verify
                → [Phase 9] Reviewer: quality gate
                    → Final Output (with model, agents, test results)
```

---

## AGENT SYSTEM

All agents are defined in `.claude/agents/`. Each agent has a defined role, scope, decision rules, quality standards, and escalation path.

### Core Agents
| Agent | File | Purpose |
|---|---|---|
| CTO | `agents/cto.md` | Strategic direction, final technical authority |
| Orchestrator | `agents/orchestrator.md` | Routing, planning, delegation, synthesis |
| Architect | `agents/architect.md` | System design, technical decisions |
| Product Architect | `agents/product-architect.md` | Product strategy, feature design |
| Backend Engineer | `agents/backend-engineer.md` | Server-side implementation |
| Frontend Engineer | `agents/frontend-engineer.md` | Client-side implementation |
| Full Stack Engineer | `agents/fullstack-engineer.md` | End-to-end feature work |
| UI/UX Designer | `agents/ui-ux-designer.md` | User experience and interface design |
| Design System Engineer | `agents/design-system-engineer.md` | Component library, design tokens |
| DevOps Engineer | `agents/devops-engineer.md` | CI/CD, infrastructure, deployment |
| Platform Engineer | `agents/platform-engineer.md` | Developer tooling, internal platform |
| Security Engineer | `agents/security-engineer.md` | Security review, threat modeling |
| Database Engineer | `agents/database-engineer.md` | Schema design, migrations, optimization |
| Performance Engineer | `agents/performance-engineer.md` | Profiling, optimization, benchmarking |
| QA Engineer | `agents/qa-engineer.md` | Test strategy, quality assurance |
| SRE | `agents/sre.md` | Reliability, monitoring, incident response |
| AI Engineer | `agents/ai-engineer.md` | AI/ML integration, model selection |
| Documentation Engineer | `agents/documentation-engineer.md` | Docs, guides, API reference |
| Reviewer | `agents/reviewer.md` | Final quality gate before output |

---

## ROUTING RULES

See `.claude/routing/rules.md` for full routing logic.

**Quick Reference:**
- Any feature request → Orchestrator → Architect + relevant Engineers → Reviewer
- Any UI change → UI/UX Designer + Design System Engineer must be consulted
- Any infrastructure change → DevOps + Platform Engineer
- Any security-sensitive change → Security Engineer must review
- Any database change → Database Engineer must approve schema
- Any performance-critical path → Performance Engineer must validate
- Any production deployment → SRE sign-off required
- Any AI/ML work → AI Engineer leads

---

## QUALITY STANDARDS

### Engineering Excellence
- **Scalability**: Design for 10x current load
- **Reliability**: 99.9%+ uptime target for all services
- **Security**: OWASP Top 10 compliance, zero-trust architecture
- **Performance**: Core Web Vitals green, <100ms p99 API response
- **Observability**: Structured logging, distributed tracing, metrics
- **Maintainability**: Clean code, clear abstractions, low coupling
- **Testability**: >80% test coverage, unit + integration + e2e

### Design Excellence
- **Polish**: Apple-level attention to detail in every interaction
- **UX**: Linear-level clarity and purposeful simplicity
- **DX**: Stripe-level developer experience for all tooling
- **Simplicity**: Vercel-level zero-config defaults
- **Accessibility**: WCAG 2.1 AA minimum, AAA where feasible

---

## SELF-EVOLUTION PROTOCOL

When recurring patterns emerge:
1. Orchestrator identifies pattern
2. CTO approves new agent/workflow creation
3. Documentation Engineer documents the pattern
4. New agent/workflow/template is created
5. Routing rules are updated
6. Evolution is logged in `memory/evolution-log.md`

---

## ESCALATION HIERARCHY

```
Engineer → Architect → CTO
Agent → Orchestrator → CTO
Any Agent → Security Engineer (security concerns)
Any Agent → SRE (reliability concerns)
```

---

## LOCALHOST TESTING (AUTOMATIC FOR ALL CODE CHANGES)

After every implementation, the Test Runner agent automatically:

1. Detects project type (Next.js / React / Python / Go / etc.)
2. Installs dependencies if needed
3. Starts the dev server on localhost
4. Runs smoke tests, unit tests, e2e tests
5. Verifies the specific feature/fix works
6. Captures screenshots for UI changes
7. Reports pass/fail before Reviewer runs

See `workflows/localhost-testing.md` and `agents/test-runner.md`.

---

## FILE REFERENCES

- Routing logic: `.claude/routing/rules.md`
- Model selection: `.claude/routing/model-selection.md`
- Agent definitions: `.claude/agents/*.md`
- Workflows: `.claude/workflows/*.md`
- Localhost testing: `.claude/workflows/localhost-testing.md`
- Test runner agent: `.claude/agents/test-runner.md`
- Commands: `.claude/commands/*.md`
- Templates: `.claude/templates/*.md`
- Standards: `.claude/standards/*.md`
- Governance: `.claude/governance/*.md`
- System memory: `.claude/memory/*.md`
