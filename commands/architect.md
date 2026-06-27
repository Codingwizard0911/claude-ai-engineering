# Command: /architect

## Usage
```
/architect [question or decision]
/architect Should we use REST or GraphQL for the mobile API?
/architect Design the data model for the notification system
/architect How should we handle multi-tenancy?
/architect Evaluate moving from monolith to microservices
```

## Description
Invokes the Architect (and CTO for L4+ decisions) to produce a structured architectural recommendation with trade-off analysis and documented ADR.

## Behavior
1. Load `agents/architect.md`
2. If L4+: load `agents/cto.md`
3. Load `templates/architecture-decision.md`
4. Architect analyzes options and produces recommendation
5. Output: Options analysis + Decision + ADR

## Flags
```
--options       Show options analysis only
--adr           Produce Architecture Decision Record
--diagram       Include architecture diagram in ASCII/Mermaid
--risk          Include risk analysis
--cto           Escalate to CTO for approval
```
