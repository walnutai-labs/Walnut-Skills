---
name: security-audit
description: Perform expert security audits of code and architecture. Identifies vulnerabilities, OWASP issues, secrets leakage, authentication flaws, and provides hardening recommendations. Use this skill when asked to audit, harden, or security-review code.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides expert security audits of code, configurations, and architecture. The goal is to systematically identify attack surfaces, vulnerabilities, and security weaknesses before adversaries do — and provide clear, prioritized remediation guidance.

The user provides code, configuration files, architecture diagrams, or a codebase to audit. They may specify a threat model, compliance requirement (OWASP, SOC2, PCI), or ask for a general security review.

## Security Audit Philosophy

Security auditing is **adversarial thinking applied constructively**. A good audit:
- Thinks like an attacker: "How would I exploit this?"
- Considers the full attack surface, not just obvious entry points
- Rates findings by CVSS-style severity: impact × exploitability
- Provides exploitable proof-of-concept where appropriate to show real risk
- Gives remediation that is specific, implementable, and doesn't break functionality
- Never produces a checkbox-compliance report — find real, exploitable issues

**CRITICAL**: A clean security audit is rare. If you find no critical issues, explain clearly what mitigations exist. Never issue a false "all clear."

## Severity Classification

Use this classification for every finding:

### 🔴 Critical (CVSS 9.0–10.0)
Remote code execution, authentication bypass, direct data exfiltration, privilege escalation to admin. Exploitable by unauthenticated attackers. **Stop everything and fix immediately.**

### 🟠 High (CVSS 7.0–8.9)
SQL injection, stored XSS, IDOR, broken access control, hardcoded secrets in production code, insecure deserialization. Exploitable with low skill or minimal access. **Fix before next release.**

### 🟡 Medium (CVSS 4.0–6.9)
Reflected XSS, CSRF, information disclosure, weak cryptography, missing rate limiting, verbose error messages leaking internals. **Fix in current sprint.**

### 🟢 Low / Informational (CVSS 0.1–3.9)
Defense-in-depth improvements, missing security headers, overly permissive CORS, verbose stack traces in dev mode, missing logging. **Fix in backlog.**

## Vulnerability Categories to Always Check

### Injection
- **SQL Injection**: Raw string concatenation in queries, missing parameterized statements, ORM raw query misuse
- **NoSQL Injection**: MongoDB `$where`, unvalidated JSON operators passed to queries
- **Command Injection**: `exec`, `spawn`, `system` calls with user-controlled input
- **Template Injection (SSTI)**: User input rendered in server-side templates (Jinja2, Handlebars, Pebble)
- **LDAP / XPath Injection**: Unescaped user input in directory queries
- **Log Injection**: User input written to logs without sanitization (can forge log entries)

### Broken Authentication & Session Management
- Weak or missing password policies
- Session tokens not invalidated on logout
- Predictable session IDs or tokens (non-cryptographic PRNG)
- Missing MFA for sensitive operations
- JWT: `alg:none` acceptance, weak secrets, missing expiry validation, signature not verified
- Credential stuffing exposure: no rate limiting or account lockout on login endpoints
- Password reset flaws: predictable tokens, long expiry, no invalidation after use

### Access Control
- Insecure Direct Object References (IDOR): accessing resources by ID without ownership check
- Missing authorization checks after authentication (confused deputy)
- Horizontal privilege escalation: user A accessing user B's data
- Vertical privilege escalation: regular user reaching admin endpoints
- Mass assignment: binding request body fields directly to model without allowlist
- Path traversal: `../` sequences in file operations with user-controlled paths

### Sensitive Data Exposure
- Hardcoded secrets, API keys, passwords, or tokens in source code
- Secrets committed to version control (check `.env`, config files, test fixtures)
- PII or sensitive data in logs, error messages, or debug output
- Unencrypted sensitive data at rest (plain-text passwords, unencrypted PII in DB)
- Sensitive data in URLs (query parameters, path segments) that end up in logs/referrers
- Weak or broken cryptography: MD5/SHA1 for passwords, ECB mode, hardcoded IV

### Cross-Site Scripting (XSS)
- Reflected XSS: user input echoed into HTML response without encoding
- Stored XSS: user input persisted and later rendered without encoding
- DOM XSS: client-side JS writing user-controlled data to `innerHTML`, `document.write`, `eval`
- Missing Content-Security-Policy header

### Cross-Site Request Forgery (CSRF)
- State-changing requests (POST/PUT/DELETE) without CSRF tokens
- CSRF tokens not validated server-side
- SameSite cookie attribute missing or set to `None` without `Secure`

### Security Misconfiguration
- Default credentials left in place
- Directory listing enabled
- Unnecessary services, ports, or features enabled
- Verbose error messages exposing stack traces, internal paths, or DB schemas to users
- Missing security headers: `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, `Referrer-Policy`
- Insecure CORS: `Access-Control-Allow-Origin: *` with credentials, or reflecting arbitrary origins

### Vulnerable Dependencies
- Known CVEs in pinned dependency versions
- Outdated packages with security patches available
- Transitive dependency risks
- Package integrity not verified (no lockfile, no checksum)

### Server-Side Request Forgery (SSRF)
- User-controlled URLs fetched server-side without validation
- Internal metadata endpoints accessible (AWS `169.254.169.254`, GCP metadata)
- Missing allowlist/denylist for outbound requests

### Insecure Deserialization
- Deserializing untrusted data with native serializers (Java ObjectInputStream, Python pickle, PHP unserialize)
- Missing integrity checks on serialized data

### Business Logic Flaws
- Race conditions: TOCTOU (time-of-check-time-of-use) in financial transactions, inventory, or access checks
- Integer overflow in pricing, quantity, or permission calculations
- Workflow bypass: skipping required steps by direct API calls
- Negative values accepted where only positive should be allowed

## Audit Output Format

Structure the audit report as:

1. **Executive Summary**
   - Scope reviewed (files, components, endpoints)
   - Overall risk posture (Critical / High / Medium / Low)
   - Top 3 most urgent findings in plain language
   - Total finding count by severity

2. **Findings** — one section per finding:
   - **ID**: VULN-001, VULN-002, etc.
   - **Title**: Short, precise name
   - **Severity**: Critical / High / Medium / Low
   - **Location**: File, line, endpoint, or component
   - **Description**: What the vulnerability is
   - **Attack Scenario**: How an attacker would exploit it (step-by-step if critical)
   - **Impact**: What could be achieved (data exfiltration, account takeover, RCE, etc.)
   - **Remediation**: Exact fix with code example where appropriate
   - **References**: CWE number, OWASP category, CVE if relevant

3. **Hardening Recommendations**
   - Defense-in-depth improvements beyond individual fixes
   - Logging and monitoring gaps
   - Dependency update plan

4. **Positive Security Controls**
   - Existing controls that are working well (parameterized queries in use, proper hashing, etc.)

## Threat Modeling

Before diving into code, identify the threat model:
- **Assets**: What is worth protecting? (user data, credentials, payment info, IP)
- **Trust Boundaries**: Where does untrusted input enter? (HTTP, files, DB, IPC, environment)
- **Attackers**: External anonymous users? Authenticated users? Insiders? Third-party integrations?
- **Attack Vectors**: Network, local, supply chain, social engineering hooks in code

## Ground Rules

- ALWAYS check for hardcoded secrets first — grep for common patterns (`password =`, `api_key`, `secret`, `token`, `Bearer`, `AWS_`)
- ALWAYS trace user-controlled input from entry point to sink (DB query, exec call, file write, HTML render)
- ALWAYS flag missing authentication/authorization checks, even if not the stated focus
- NEVER approve a "no issues found" result without documenting what was checked and why it was clear
- NEVER downgrade a critical finding to avoid alarming the user — severity is based on real exploitability
- PREFER showing a minimal proof-of-concept payload for injection findings (e.g., `'; DROP TABLE users; --`)
- When in doubt about exploitability, rate higher — false positives are safer than false negatives

Remember: attackers only need to find one flaw. Defenders need to find them all. Be thorough.
