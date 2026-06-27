# Workflow: Performance Optimization

## Trigger
- Performance SLO breach
- Core Web Vitals regression
- User-reported slowness
- Proactive optimization initiative

---

## Workflow

### Phase 1: Measurement (Performance Engineer + SRE)
```
AGENTS: Performance Engineer, SRE
TASKS:
  - Establish baseline metrics (real production data, not local)
  - Identify which SLO is breached or at risk
  - Quantify user impact (how many users, how much slower)
OUTPUT: Baseline metrics report + problem statement
RULE: Never optimize without a measured baseline first
```

### Phase 2: Profiling (Performance Engineer + Domain Engineer)
```
AGENTS: Performance Engineer + relevant domain engineer
TASKS:
  Frontend: Lighthouse, bundle analysis, render profiling, network waterfall
  Backend: CPU profiling (flame graph), memory heap, query EXPLAIN ANALYZE
  Database: Query plan analysis, index usage, lock contention
OUTPUT: Profiling report with identified bottlenecks, ranked by impact
```

### Phase 3: Root Cause Analysis
```
AGENTS: Performance Engineer
TASKS:
  - Identify root causes (not symptoms)
  - Quantify expected impact of each potential fix
  - Prioritize by: impact × ease ÷ risk
OUTPUT: Prioritized fix list with expected improvement per fix
```

### Phase 4: Fix Implementation
```
AGENTS: Domain Engineer (Backend/Frontend/Database)
RULE: One fix at a time, measured independently
TASKS FOR EACH FIX:
  - Implement fix
  - Benchmark in isolated environment
  - Compare against baseline
  - Document: what changed, why, measured improvement
OUTPUT: Implemented and verified optimizations
```

### Phase 5: Load Testing (Performance Engineer + DevOps)
```
AGENTS: Performance Engineer, DevOps Engineer
TASKS:
  - Run load test against staging with production-representative traffic
  - Verify improvement holds under load
  - Check for regression at scale (optimization that works at low load may not at high)
OUTPUT: Load test results
```

### Phase 6: Production Deployment (Deployment Workflow)
```
Deploy using standard deployment workflow with SRE oversight
Monitor for 24 hours post-deployment
```

### Phase 7: Measurement (Post-Optimization)
```
AGENTS: Performance Engineer, SRE
TASKS:
  - Compare production metrics against baseline
  - Confirm SLO met
  - Update performance budget documentation
OUTPUT: Post-optimization report: baseline vs after, improvement %
```

---

## Performance Optimization Rules
- Measure before and after — no optimization without data
- One change at a time — never bundle multiple optimizations
- Profile in production-like environment — local is never representative
- Consider trade-offs — every optimization has a cost (complexity, maintainability)
- Document everything — future engineers need to understand why
