# Security Standards

> These are non-negotiable. Security Engineer enforces these with veto authority.

---

## Security Principles

1. **Default deny**: All access is denied unless explicitly permitted
2. **Least privilege**: Every component has minimum required permissions
3. **Defense in depth**: Security controls at every layer (client, API, data)
4. **Fail secure**: On failure, system defaults to more restrictive state
5. **Zero trust**: Never trust the network; always verify identity and authorization
6. **Security as code**: Security controls defined in code, not manual configuration

---

## Authentication Standards

### Password Handling
- Hashing: bcrypt (cost 12+) or Argon2id — never MD5, SHA1, or plain SHA256
- Minimum length: 12 characters
- No maximum length restrictions (hash the password, don't truncate)
- Never store plaintext passwords, ever
- Never log passwords, ever

### Session Management
- Session tokens: cryptographically random, minimum 128 bits
- Storage: HttpOnly, Secure, SameSite=Strict cookies
- JWT (if used): short-lived (15 min), signed with RS256 or ES256
- JWT secret: minimum 256 bits, rotated annually
- Refresh tokens: rotated on each use, revocable
- Session invalidation: immediate on logout, password change, or suspicious activity

### Multi-Factor Authentication
- Required for: all admin access, production system access, privileged API endpoints
- Supported methods: TOTP, WebAuthn/Passkeys (preferred), SMS (fallback only)
- Never: SMS-only MFA for high-security operations

---

## Authorization Standards

### Role-Based Access Control
- Roles defined explicitly, documented, and minimal
- Permissions assigned to roles, never directly to users
- Permission check: server-side only (never client-side only)
- Resource ownership: enforce that user owns/has access to the specific resource

### API Authorization
- All endpoints authenticated unless explicitly marked public
- Public endpoints: rate-limited aggressively
- Resource endpoints: verify caller has access to the specific resource ID (IDOR prevention)
- Admin endpoints: separate authentication layer (not just role check)

---

## Input Validation Standards

### All Input Sources
Validate: request body, query parameters, path parameters, headers, cookies, file uploads

### Validation Rules
- Type: is it the expected type?
- Format: does it match the expected pattern?
- Length: is it within min/max bounds?
- Range: is it within acceptable value range?
- Allowlist: only expected values accepted (not blocklist)

### Special Cases
- SQL: parameterized queries only — no string interpolation
- Shell: no dynamic shell commands with user input
- HTML: sanitize with DOMPurify or server-side equivalent before rendering
- File uploads: validate file type by content (magic bytes), not extension
- URLs: validate scheme (https only), validate against allowlist if following redirects

---

## Data Protection Standards

### Encryption at Rest
- Sensitive fields: AES-256-GCM encrypted at column level
- Database: encrypted volumes (managed by cloud provider)
- Backups: encrypted before transmission
- Encryption keys: stored in key management service (AWS KMS, HashiCorp Vault), never in code

### Encryption in Transit
- TLS 1.2 minimum, TLS 1.3 preferred
- HSTS enabled for all web services (min-age: 1 year)
- Certificate pinning for mobile apps (critical endpoints)
- No self-signed certificates in production

### PII Data Standards
- Collect minimum required PII (data minimization)
- PII fields: identified and documented in data catalog
- PII in logs: NEVER (mask or exclude)
- PII in URLs: NEVER (use body/headers)
- PII retention: defined retention period with automatic deletion
- PII access: logged and auditable

---

## Secrets Management

### Prohibited
- Secrets in source code
- Secrets in git history (even if "deleted" later)
- Secrets in Docker images
- Secrets in environment variable files committed to git
- Secrets in CI/CD logs
- Secrets in error messages or responses

### Required
- Secrets in: AWS Secrets Manager, HashiCorp Vault, or equivalent
- Secrets injected at runtime via environment variables
- Secrets rotated on schedule (API keys: 90 days, DB: 30 days, signing keys: 1 year)
- Compromised secrets: rotate immediately, audit access logs

### Secret Scanning
- Pre-commit hook: secret pattern scanning
- CI pipeline: gitleaks or trufflehog scan
- Any detected secret: BLOCK merge, alert Security Engineer

---

## API Security Standards

### Rate Limiting
- All public endpoints: rate limited by IP
- Authenticated endpoints: rate limited by user
- Limits: designed for legitimate use, tight enough to prevent abuse
- Responses: 429 Too Many Requests with Retry-After header

### CORS
- No wildcard origin (`*`) in production
- Allowlist of permitted origins explicitly configured
- Preflight caching: max 24 hours

### HTTP Security Headers
Required on all web responses:
```
Content-Security-Policy: [strict policy]
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: [restrict unneeded APIs]
```

---

## Dependency Security

- All dependencies version-pinned (lock files committed)
- CVE scanning: automated on every CI run
- Critical CVEs: block merge
- High CVEs: fix within 1 sprint
- Medium CVEs: fix within 30 days
- Dependency updates: automated PRs via Dependabot or Renovate
- Supply chain: verify package integrity (npm provenance, checksums)

---

## Security Incident Response

1. Detect → Alert Security Engineer immediately
2. Contain → Isolate affected systems
3. Preserve → Lock logs, do not rotate
4. Assess → Determine scope and impact
5. Remediate → Fix root cause
6. Notify → Legal/compliance if PII involved (GDPR 72-hour rule)
7. Post-mortem → Document and share learnings
