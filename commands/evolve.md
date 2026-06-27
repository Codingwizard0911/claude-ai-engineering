# Command: /evolve

## Usage
```
/evolve                         Check for evolution opportunities
/evolve --agent [description]   Propose a new agent
/evolve --workflow [name]       Propose a new workflow
/evolve --pattern               Analyze recent patterns
/evolve --apply                 Apply pending evolution proposals
```

## Description
Triggers the self-evolution protocol. Analyzes recent task patterns, identifies gaps in the agent system, and proposes or applies improvements.

## Behavior
1. Load `memory/system-patterns.md`
2. Load `memory/evolution-log.md`
3. Analyze: recurring agent combinations, unmet task types, quality failures
4. If pattern count ≥ 3: propose new agent, workflow, or template
5. CTO (CTO agent) reviews proposals
6. On approval: create new files + update routing + log evolution

## Flags
```
--agent <description>   Propose a new specialized agent
--workflow <name>       Propose a new workflow
--template <name>       Propose a new template
--pattern               Show pattern analysis from memory
--apply                 Apply all approved evolution proposals
--dry-run               Show what would be created without creating
```

## Evolution Triggers (Auto-detected)
- Same 3+ agent combination used >3 times → suggest workflow template
- Recurring task type with no dedicated workflow → suggest workflow
- New technology appearing in project → suggest new agent
- Reviewer rejection pattern → update agent quality standards
- Security finding pattern → update security agent checklist
