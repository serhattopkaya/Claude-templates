# Section 05: Security

Security is a first-class concern at every stage of the software development lifecycle — from writing code to deploying containers to managing access.

## Documents

| Document | Purpose |
|---|---|
| [Secure Coding Practices](./secure-coding-practices.md) | OWASP Top 10, input validation, XSS/SQLi prevention |
| [Secrets Management](./secrets-management.md) | Azure Key Vault, Docker secrets, pipeline variables |
| [Container Security](./container-security.md) | Image hardening, vulnerability scanning, runtime security |
| [Access Control](./access-control.md) | Azure AD / RBAC, on-prem access, least privilege |

## Security Principles

1. **Defence in depth.** Multiple overlapping controls are better than one strong one.
2. **Least privilege.** Services and users get only the permissions they need.
3. **Secrets never in code.** Not in source, not in Dockerfiles, not in YAML. **[POLICY]**
4. **Shift left.** Security checks run in CI, not just at deployment time.
5. **Auditability.** All access to sensitive resources is logged.

## Security Gates in CI/CD

**[POLICY]** All pipelines must include:

| Check | Tool | Failure threshold |
|---|---|---|
| Dependency vulnerability scan | OWASP Dependency Check or Snyk | High/Critical CVE |
| Secret detection | gitleaks | Any secret found |
| Container image scan | Trivy or Azure Defender | High/Critical CVE |
| SAST (Static Analysis) | SonarQube | Blocker/Critical issues |
