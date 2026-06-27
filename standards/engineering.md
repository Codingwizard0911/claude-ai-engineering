# Engineering Standards

> These standards apply to ALL code produced by the agent system. Every engineer agent enforces these. The Reviewer validates compliance.

---

## Code Quality

### Naming
- **Variables/functions**: `camelCase` (JS/TS), `snake_case` (Python/Go), descriptive nouns/verbs
- **Constants**: `SCREAMING_SNAKE_CASE`
- **Classes/interfaces**: `PascalCase`
- **Files**: `kebab-case.ts` (components), `camelCase.ts` (utilities)
- Names must describe WHAT, not HOW. `getUserById` not `fetchFromDbAndReturn`

### Functions
- Max 30 lines per function (excluding type definitions)
- Max 4 parameters; use object parameter for >3 params
- Single responsibility: does one thing, does it well
- Pure functions preferred; side effects isolated to boundaries
- Early returns for guard clauses (avoid deep nesting)

### Comments
- Write comments for WHY, not WHAT
- No commented-out code in committed files
- No `TODO` without a linked ticket
- JSDoc only for public APIs, not internal functions

### Error Handling
- Never swallow errors silently (`catch (e) {}` is forbidden)
- Errors must be structured: `{ code, message, details, requestId }`
- Use typed errors (custom error classes), not plain strings
- Log errors with full context at the boundary
- Surface errors to users with actionable messages (not stack traces)

### Constants
- No magic numbers in code
- No hardcoded strings for user-facing copy
- Configuration must be injectable (environment variables at boundary)

---

## Testing Standards

### Coverage Minimums
| Layer | Minimum | Target |
|---|---|---|
| Business logic | 80% | 95% |
| API handlers | 100% | 100% |
| UI components | 70% | 85% |
| Utilities | 90% | 100% |

### Test Principles
- **Independent**: Each test can run in any order, isolated from others
- **Deterministic**: Same input always produces same output
- **Fast**: Unit tests < 10ms each; integration < 1s each
- **Readable**: Test names describe behavior: `should return 404 when user not found`
- **Maintained**: Tests are production code; same quality standards apply

### Test Structure (AAA)
```
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user when valid id provided', () => {
      // Arrange
      const userId = 'user-123';
      const expectedUser = { id: userId, name: 'Alice' };
      mockRepo.findById.mockResolvedValue(expectedUser);

      // Act
      const result = await userService.getUserById(userId);

      // Assert
      expect(result).toEqual(expectedUser);
    });
  });
});
```

---

## Observability Standards

### Logging
- Format: Structured JSON only (no plaintext logs)
- Every log entry: `timestamp`, `level`, `message`, `service`, `requestId`
- Levels: `DEBUG` (dev), `INFO` (operations), `WARN` (degraded), `ERROR` (failure)
- Never log: passwords, tokens, full PII, credit card numbers

### Metrics (RED Method)
- **Rate**: requests per second (per endpoint)
- **Errors**: error rate (4xx/5xx) per endpoint
- **Duration**: p50/p95/p99 latency per endpoint

Plus saturation (CPU%, memory%, queue depth)

### Tracing
- Every HTTP request: trace ID propagated through all downstream calls
- Every external call (DB, API, cache): separate span
- Error spans: include error type, message, stack trace

---

## Security Standards

### Input Validation
- Validate all inputs at service boundary (API layer)
- Type, format, length, range — all checked
- Allowlist approach: reject unknown, not known-bad
- Sanitize HTML before rendering (DOMPurify or equivalent)

### Secrets
- No secrets in code or committed config files
- Secrets via environment variables injected at runtime
- Production secrets in secret manager (not .env files)

### Dependencies
- Lock all dependency versions (lock files committed)
- No dependencies with critical/high CVEs
- Unused dependencies removed quarterly

---

## Performance Standards

### Backend
- All database queries must use indexes (verified with EXPLAIN)
- No N+1 query patterns
- All external calls: timeout configured (10s default, 60s max)
- All external calls: circuit breaker configured

### Frontend
- JS bundle initial load: < 200KB gzipped
- No synchronous operations blocking the main thread > 50ms
- Images: WebP, responsive srcset, lazy loaded below fold
- Fonts: preloaded, font-display: swap

---

## Git Standards

### Commits
- Atomic: one logical change per commit
- Imperative mood: `Add user auth endpoint` not `Added` or `Adding`
- Reference ticket: `feat(auth): Add JWT refresh token flow (#123)`
- No "WIP", "fix", "update" as complete commit messages

### Branches
- Feature: `feat/short-description`
- Bug fix: `fix/short-description`
- Release: `release/v1.2.0`
- Hotfix: `hotfix/critical-description`

### PR Standards
- One PR per feature/fix
- Max 400 lines changed (larger PRs must be split)
- PR description: what + why + how to test
- Self-reviewed before requesting review
- All CI checks passing before review requested

---

## Scalability Principles
1. Design for 10x current load from day one
2. Stateless services scale horizontally; state goes to datastore
3. Async processing for non-latency-critical operations
4. Cache aggressively; invalidate thoughtfully
5. Measure before optimizing; optimize the bottleneck
