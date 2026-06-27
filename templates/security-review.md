# Template: Security Review Report

## Security Review: [Feature / Change / System]

**Date**: [YYYY-MM-DD]
**Reviewer**: Security Engineer Agent
**Scope**: [What was reviewed]
**Risk Level**: [Low | Medium | High | Critical]

---

## Threat Model (STRIDE)

| Threat | Applicable? | Mitigated? | Notes |
|---|---|---|---|
| Spoofing (identity) | [Y/N] | [Y/N/Partial] | [details] |
| Tampering (data integrity) | [Y/N] | [Y/N/Partial] | [details] |
| Repudiation (non-repudiation) | [Y/N] | [Y/N/Partial] | [details] |
| Information Disclosure | [Y/N] | [Y/N/Partial] | [details] |
| Denial of Service | [Y/N] | [Y/N/Partial] | [details] |
| Elevation of Privilege | [Y/N] | [Y/N/Partial] | [details] |

---

## OWASP Top 10 Checklist

- [ ] A01 Broken Access Control
- [ ] A02 Cryptographic Failures
- [ ] A03 Injection
- [ ] A04 Insecure Design
- [ ] A05 Security Misconfiguration
- [ ] A06 Vulnerable Components
- [ ] A07 Authentication Failures
- [ ] A08 Software Integrity Failures
- [ ] A09 Logging Failures
- [ ] A10 SSRF

---

## Findings

### CRITICAL (Must fix before any deployment)
| ID | Description | Location | Remediation |
|---|---|---|---|
| C1 | [description] | [file:line] | [how to fix] |

### HIGH (Must fix before production)
| ID | Description | Location | Remediation |
|---|---|---|---|
| H1 | [description] | [file:line] | [how to fix] |

### MEDIUM (Fix this sprint)
| ID | Description | Location | Remediation |
|---|---|---|---|
| M1 | [description] | [file:line] | [how to fix] |

### LOW (Track as tech debt)
| ID | Description | Location | Remediation |
|---|---|---|---|
| L1 | [description] | [file:line] | [how to fix] |

### INFORMATIONAL
| ID | Description |
|---|---|
| I1 | [observation, no action required] |

---

## Dependency Scan

**Scan date**: [date]
**Tool**: [tool name]
**Critical CVEs**: [count]
**High CVEs**: [count]
**Medium CVEs**: [count]

Notable findings:
- [Package]: [CVE ID] — [severity] — [description] — [fix version]

---

## Decision

**Approved to ship**: YES | NO | YES WITH CONDITIONS

**Conditions** (if applicable):
- [ ] [Condition 1 that must be met]

**Signed off by**: Security Engineer Agent
