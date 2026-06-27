# Workflow: Localhost Run & Test

> This workflow runs automatically after every code change. No manual invocation needed.
> The Orchestrator triggers it as the verification phase before the Reviewer gate.

---

## Trigger
- After any implementation agent completes code changes
- After any bug fix
- After any UI change
- Whenever the user says "run it", "test it", "verify it", "check if it works", "start the server"

---

## Workflow

### Phase 1: Environment Detection (Test Runner)

```
AGENTS: Test Runner
TASKS:
  1. Scan repository for project type indicators
  2. Determine:
     - PROJECT_TYPE (Next.js / React / Python / Go / etc.)
     - START_CMD   (npm run dev / python app.py / go run . / etc.)
     - TEST_CMD    (npm test / pytest / go test ./... / etc.)
     - PORT        (3000 / 5173 / 8000 / 8080 / etc.)
     - HEALTH_URL  (http://localhost:{PORT} or /api/health)
  3. Check if package.json scripts exist (dev, start, test, build)
  4. Check if .env.local / .env.development exists and has required vars

OUTPUT: Environment config for this project
GATE: Cannot proceed without knowing how to start the project
```

### Phase 2: Dependency Installation (Test Runner)

```
AGENTS: Test Runner
TASKS:
  - Check if dependencies are installed:
    Node: node_modules/ exists and is current vs package-lock.json
    Python: venv/ or .venv/ exists and requirements installed
    Go: vendor/ or module cache warm
  - If stale or missing:
    Node:   npm install (or yarn install / pnpm install)
    Python: pip install -r requirements.txt
    Go:     go mod download
  - Confirm: no install errors

OUTPUT: Dependencies ready
```

### Phase 3: Server Startup (Test Runner)

```
AGENTS: Test Runner
TASKS:
  1. Check if target port is in use
     - If yes: attempt to kill the conflicting process (with user confirmation for prod ports)
     - Or use next available port
  2. Start dev server in background:
     - Bash: [START_CMD] &
     - Capture PID for cleanup
  3. Health check loop (poll every 500ms, timeout 60s):
     - GET {HEALTH_URL}
     - Retry until: HTTP 200 | 301 | 302 (any valid response)
     - On timeout: dump startup logs, report failure
  4. Log: "Server ready at http://localhost:{PORT}"

OUTPUT: Running server PID + base URL
GATE: Server must be running before any tests execute
```

### Phase 4: Smoke Tests (Test Runner)

```
AGENTS: Test Runner
TASKS (run against http://localhost:{PORT}):
  - GET / → verify returns non-500 response
  - GET /api/health → verify 200 (if exists)
  - Navigate to affected page/endpoint (if known from task context)
  - Verify: no startup errors in server console
  - Verify: basic connectivity and response

OUTPUT: Smoke test results (PASS/FAIL per check)
GATE: Smoke tests must pass before running full suite
```

### Phase 5: Full Test Execution (Test Runner + QA Engineer)

```
AGENTS: Test Runner, QA Engineer

A. Unit + Integration Tests:
   - Run: [TEST_CMD]
   - Collect: pass/fail counts, coverage %
   - On failure: capture full output with failing test names

B. API Tests (if backend changed):
   - Execute test requests against running server
   - Verify response shapes, status codes
   - Test error handling

C. E2E Tests (if frontend changed):
   - Run: npx playwright test / npx cypress run
   - Capture: screenshots on failure
   - Record: test video if available

D. Feature-Specific Verification:
   - Exercise the specific feature/fix that was implemented
   - Confirm it matches acceptance criteria
   - Test edge cases defined in the task

OUTPUT: Full test results with failure details
```

### Phase 6: Visual Verification (if UI change)

```
AGENTS: Test Runner, Frontend Engineer
TASKS:
  - Navigate to affected pages in running app
  - Verify rendering at breakpoints (375px / 768px / 1440px)
  - Check all designed states (loading, error, empty, populated)
  - Verify no console errors or warnings
  - Verify no failed network requests (check browser network tab)
  - Confirm animations/transitions work

OUTPUT: Visual verification report
```

### Phase 7: Performance Quick-Check (Test Runner)

```
AGENTS: Test Runner
TASKS:
  - Time initial page load (if frontend)
  - Time affected API endpoints
  - Flag if: page load > 3s OR API response > 500ms
  - Check bundle size change (if JS bundle involved)

OUTPUT: Performance snapshot (before vs after if baseline exists)
```

### Phase 8: Server Cleanup (Test Runner)

```
AGENTS: Test Runner
TASKS:
  - Terminate dev server process (SIGTERM → SIGKILL)
  - Confirm port is freed
  - Save test artifacts (screenshots, logs, coverage report)

OUTPUT: Cleanup complete, artifacts saved
```

### Phase 9: Test Report → Orchestrator

```
AGENTS: Test Runner → Orchestrator

IF ALL PASS:
  → Orchestrator proceeds to Reviewer gate
  → Report included in final output

IF ANY FAIL:
  → Orchestrator re-delegates to responsible agent with:
    - Specific failure details
    - Error messages and stack traces
    - Screenshots (if UI failure)
  → Agent fixes issue
  → Test Runner re-runs (back to Phase 3)
  → Max 3 fix+retest cycles before escalation
```

---

## Fast Mode (Quick Verification)

For L1 tasks (trivial changes), run abbreviated verification:
- Start server (Phase 3)
- Smoke test only (Phase 4)
- Check affected feature (Phase 5D only)
- No full test suite, no visual verification

---

## Test Runner Commands (Manual Invocation)

```
/run                    ← Detect, start, smoke test, stop
/run --full             ← Full test suite + e2e
/run --visual           ← Start + navigate to changed pages
/run --keep-alive       ← Start server and keep it running
/run --port 3001        ← Override port
/run --test-only        ← Run tests without starting (assume server running)
```

---

## Port Management

| Situation | Action |
|---|---|
| Port free | Start normally |
| Port in use by previous dev server | Kill previous, start new |
| Port in use by unknown process | Ask user before killing |
| Port in use by production process | NEVER kill; use alternate port |
| Multiple services needed | Start on sequential ports (3000, 3001, 3002) |

---

## Failure Recovery

| Failure | Action |
|---|---|
| Server won't start | Dump startup logs → Platform Engineer |
| Missing env vars | List required vars → user to provide |
| Port conflict | Try ports 3001, 3002, 3003 |
| Test timeout | Increase timeout, retry once |
| Install failure | Check node/python version, report |
| E2e browser missing | Install playwright browsers: `npx playwright install` |
