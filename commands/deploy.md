# Command: /deploy

## Usage
```
/deploy                     Deploy current changes
/deploy --staging           Deploy to staging only
/deploy --production        Deploy to production (requires SRE sign-off)
/deploy --canary            Deploy as canary (5% traffic)
/deploy --rollback          Rollback to previous version
/deploy --status            Check deployment status
/deploy --plan              Show deployment plan without executing
```

## Description
Invokes the DevOps Engineer + SRE to execute a deployment through the standard deployment workflow.

## Behavior
1. Load `agents/devops-engineer.md`
2. Load `agents/sre.md`
3. Load `workflows/deployment.md`
4. DevOps runs pre-flight checklist
5. SRE approves deployment gate
6. Execute deployment with canary progression
7. Post-deployment monitoring window

## Flags
```
--staging           Target staging environment
--production        Target production (requires SRE approval)
--canary            Start canary at 5%
--rollback          Execute rollback to previous version
--status            Show current deployment status
--plan              Show deployment plan only
--emergency         P0/P1 expedited deployment path
```

## Safety Gates
- Production deployment always requires SRE approval
- Rollback can be executed without approval (emergency measure)
- Error budget check runs automatically before production deployment
- Auto-rollback configured for all canary deployments
