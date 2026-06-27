# Hook: Pre-Commit

## Trigger
Before any code changes are committed.

## Purpose
Final safety check before changes become persistent.

## Hook Logic

```
PRE-COMMIT HOOK
===============

1. SECRET SCAN
   Check all changed files for:
   - API keys, tokens, passwords
   - Connection strings with credentials
   - Private keys or certificates
   If found → BLOCK commit, alert Security Engineer

2. DEPENDENCY CHECK
   If package.json / requirements.txt / go.mod changed:
   - Check for newly added dependencies with critical CVEs
   - Flag suspicious or unusual package names
   If critical CVE found → BLOCK commit

3. SENSITIVE DATA CHECK
   Check for patterns indicating PII in code:
   - Hardcoded email addresses
   - SSN, credit card number patterns
   - Any string matching PII patterns
   If found → BLOCK commit, alert Security Engineer

4. TEST PRESENCE CHECK
   If new business logic added:
   - Does a corresponding test file exist?
   - If NO → warn (not block) and request test addition

5. LINT CHECK
   - TypeScript: type errors
   - Linting: ESLint / Pylint / golint
   - Formatting: Prettier / Black / gofmt
   If errors → BLOCK commit

6. TODO/FIXME SCAN
   Count TODOs and FIXMEs in changed files
   If count increased by >3 → warn

OUTPUT: PASS (proceed) or FAIL with specific findings
```

## Bypass
Security findings: NEVER bypassable.
Lint/test: Bypassable with explicit `--allow-dirty` flag, logged to memory.
