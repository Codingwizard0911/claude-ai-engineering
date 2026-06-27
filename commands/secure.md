# Command: /secure

## Usage
```
/secure                     Security review of current changes
/secure --threat-model      Run full STRIDE threat model
/secure --owasp             OWASP Top 10 audit
/secure --deps              Dependency CVE scan
/secure --auth              Authentication/authorization review
/secure --data              Data handling and PII review
```

## Description
Invokes the Security Engineer to perform a targeted security review.

## Behavior
1. Load `agents/security-engineer.md`
2. Execute the appropriate security review type
3. Return: Findings by severity (CRITICAL / HIGH / MEDIUM / LOW / INFORMATIONAL)
4. CRITICAL and HIGH findings are BLOCKING — must be resolved

## Flags
```
--threat-model    Full STRIDE analysis
--owasp           OWASP Top 10 checklist
--deps            Dependency vulnerability scan
--auth            Authentication/authorization review
--data            PII and sensitive data review
--full            All of the above
```

## Output Format
```
## Security Review Report

CRITICAL: [List — must fix before ship]
HIGH:     [List — must fix before production]
MEDIUM:   [List — fix this sprint]
LOW:      [List — track as tech debt]

Approved to ship: YES | NO | YES WITH CONDITIONS
```
