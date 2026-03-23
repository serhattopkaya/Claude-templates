# Code Review Process

> **[POLICY]** All code entering `main` must pass the review process defined in this document.

---

## Purpose

Code review serves three purposes:
1. **Correctness** — catch bugs before they reach production
2. **Knowledge sharing** — spread understanding of changes across the team
3. **Standards enforcement** — ensure code meets our documented guidelines

Code review is **not** a gatekeeping exercise. Reviewers are collaborators, not gatekeepers.

---

## Author Responsibilities

Before requesting review, the author must:

### PR Checklist

- [ ] The PR has a clear, descriptive title
- [ ] The description explains *what* changed and *why*
- [ ] The PR links to the relevant ticket
- [ ] CI pipeline passes (build, lint, tests, security scan)
- [ ] Code coverage has not decreased
- [ ] No secrets, credentials, or PII in the code or diff
- [ ] No commented-out code committed
- [ ] No TODOs without a linked ticket
- [ ] Breaking changes are clearly called out in the PR description
- [ ] The PR is reasonably sized (see below)

### PR Size Guidance

| Size | Lines changed | Expectation |
|---|---|---|
| Small | < 100 | Preferred. Easy to review thoroughly. |
| Medium | 100–400 | Acceptable. Consider splitting if logical boundaries exist. |
| Large | 400–800 | Requires justification. Break up where possible. |
| Extra large | > 800 | Requires Engineering Lead approval. Split the PR. |

**Exceptions:** Auto-generated code, dependency updates, and migrations are exempt from size limits.

---

## Reviewer Responsibilities

### SLA

**[POLICY]** Reviewers must respond to a review request within:

| Priority | Response time |
|---|---|
| Standard PR | 1 business day |
| `[HOTFIX]` PR | 2 hours |

"Respond" means: approve, request changes, or comment with an estimated review time.

### What Reviewers Must Check

Reviewers are expected to verify:

**Correctness**
- [ ] The code does what the PR description says it does
- [ ] Edge cases and error paths are handled
- [ ] No obvious bugs or logic errors

**Standards compliance**
- [ ] Follows the relevant coding standards document
- [ ] Tests are present and meaningful (not just coverage padding)
- [ ] Logging follows the [Logging Standards](../04-observability/logging-standards.md)

**Security**
- [ ] No secrets or credentials committed
- [ ] User input is validated before use
- [ ] No SQL injection, XSS, or other OWASP Top 10 risks introduced

**Design**
- [ ] The solution is appropriately simple (no over-engineering)
- [ ] No duplicate code that could be extracted into a shared utility
- [ ] Abstractions are justified and not premature

### What Reviewers Are NOT Expected to Do

- Catch every potential future requirement
- Approve or reject based on personal style preferences not covered by our standards
- Run the code locally for every PR (rely on CI for this)

---

## Review Comment Conventions

Use prefixes to signal the intent of a comment:

| Prefix | Meaning | Blocks merge? |
|---|---|---|
| `[BLOCKING]` | Must be resolved before merge | Yes |
| `[SUGGESTION]` | Improvement idea, author decides | No |
| `[QUESTION]` | Seeking understanding, not necessarily a problem | No |
| `[NIT]` | Minor style issue, trivial | No |
| `[FYI]` | Informational note for author | No |

Example:
```
[BLOCKING] This method can throw a NullReferenceException if `user` is null.
Please add a null check or guard clause.

[SUGGESTION] Consider extracting this logic into a separate private method
to improve readability.

[NIT] Trailing whitespace on line 47.
```

---

## Merge Rules

**[POLICY]** A PR may be merged only when:

1. Required approvals are met (see [Branching Strategy](./branching-strategy.md))
2. All `[BLOCKING]` comments are resolved
3. All CI checks pass
4. No "Request Changes" reviews are outstanding

The **author** is responsible for merging after all conditions are met.

Use **squash merge** to maintain a clean linear history on `main`.

---

## Handling Disagreements

If an author and reviewer cannot agree on a change:

1. Both parties discuss in the PR thread, providing justification
2. If unresolved after 2 exchanges, escalate to the Engineering Lead
3. The Engineering Lead makes a final decision and documents it in the PR thread
4. Personal style preferences that are not covered by documented standards are decided in favour of the author

---

## Automated Checks (CI Gates)

The following checks are automated and mandatory — they cannot be bypassed: **[POLICY]**

| Check | Tool | Failure action |
|---|---|---|
| Build | Azure DevOps | PR blocked |
| Lint | ESLint / ruff / `dotnet format` | PR blocked |
| Unit tests | Jest / pytest / xUnit | PR blocked |
| Code coverage | Cobertura / pytest-cov | PR blocked if below threshold |
| Security scan | OWASP Dependency Check / Snyk | PR blocked on high/critical |
| Secret detection | gitleaks | PR blocked |

---

## Post-Merge

After merge:
- Delete the source branch immediately
- Confirm the deployment to Staging succeeded (CI/CD pipeline)
- Monitor the [Staging environment](../06-environment-management/environment-definitions.md) for errors in the 30 minutes following deployment
