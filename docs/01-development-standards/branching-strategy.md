# Branching Strategy

> **[POLICY]** All repositories follow GitHub Flow. No exceptions without Engineering Lead approval.

---

## Overview: GitHub Flow

GitHub Flow is a lightweight, trunk-based branching model where:

- `main` is always in a **deployable state**
- All development happens on **short-lived feature branches**
- Changes enter `main` exclusively via **Pull Requests**
- Merging to `main` automatically triggers deployment to **Staging**

```
main ──────●──────────────●──────────────●──────────>
           │              ↑              ↑
           │     feature/ABC-123         hotfix/XYZ-001
           └──────────────┘              ↑
                (PR merged)      (hotfix branch merged)
```

---

## Branch Types and Naming

**[POLICY]** All branches must follow this naming convention:

| Type | Pattern | Example |
|---|---|---|
| Feature / Story | `feature/<ticket-id>-short-description` | `feature/ABC-123-user-login` |
| Bug fix | `fix/<ticket-id>-short-description` | `fix/ABC-456-fix-null-reference` |
| Hotfix (prod) | `hotfix/<ticket-id>-short-description` | `hotfix/INC-789-critical-auth-bypass` |
| Documentation | `docs/<short-description>` | `docs/update-api-readme` |
| Chore / dependency | `chore/<short-description>` | `chore/upgrade-angular-17` |
| Release tag | `v<MAJOR>.<MINOR>.<PATCH>` | `v2.3.0` (tag on main, not a branch) |

**Rules:**
- Use lowercase letters, numbers, and hyphens only. No spaces or special characters. **[POLICY]**
- Keep branch names concise — under 60 characters.
- Always include the ticket ID for traceability. **[POLICY]**

---

## The Development Workflow

```
1. Create branch from main
   git checkout main && git pull origin main
   git checkout -b feature/ABC-123-user-profile

2. Develop and commit locally
   git add <files>
   git commit -m "feat(user): add profile picture upload endpoint"

3. Push and open PR
   git push -u origin feature/ABC-123-user-profile
   # Open PR on Azure DevOps / GitHub

4. CI runs automatically on push

5. Address review feedback, push more commits

6. Squash and merge to main after approval

7. Delete branch after merge
```

---

## Commit Message Format

**[GUIDELINE]** Use the Conventional Commits specification:

```
<type>(<scope>): <short description>

[optional body]

[optional footer: ticket reference]
```

**Types:**
| Type | When to use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no logic change |
| `refactor` | Code restructure, no behaviour change |
| `test` | Adding or fixing tests |
| `chore` | Maintenance, dependency updates, CI |
| `perf` | Performance improvement |

**Examples:**
```
feat(auth): add JWT refresh token support

fix(orders): correct null reference when order has no items

Fixes: ABC-456

chore: upgrade to Angular 18

test(users): add integration tests for user creation endpoint
```

---

## Pull Request Rules

### Opening a PR

**[POLICY]** Every PR must include:
- A clear title following: `<type>(<scope>): <description>` or link to the ticket
- A description explaining *what* changed and *why*
- Link to the relevant ticket/issue
- Confirmation that tests pass locally

### Merge Requirements

**[POLICY]** A PR can only be merged when:

| Requirement | Standard services | Critical / Production services |
|---|---|---|
| Approvals required | 1 | 2 |
| CI pipeline | Must pass | Must pass |
| Code coverage | Must not decrease | Must not decrease |
| No open requested changes | Required | Required |
| Security scan | Must pass | Must pass |

### Merge Strategy

**[POLICY]** Use **squash merge** for feature and fix branches. This keeps a linear, readable history on `main`.

Exception: Merge commits are acceptable for long-running release branches (not typically used in GitHub Flow).

---

## Branch Lifetime

- **Feature branches:** Deleted immediately after merge. **[POLICY]**
- **Hotfix branches:** Deleted after merge and verification in production.
- **Stale branches (no activity > 30 days):** Author notified; branch deleted after 7 days if no response.

---

## Protecting `main`

Configure the following branch protection rules in Azure DevOps / GitHub: **[POLICY]**

- Require PR before merging
- Require at least 1 approval (2 for critical services)
- Dismiss stale reviews when new commits are pushed
- Require CI status checks to pass
- Do not allow force push to `main`
- Do not allow deletion of `main`

---

## Hotfix Process

For critical production bugs that cannot wait for the normal feature cycle:

```
1. Branch from main
   git checkout main && git pull origin main
   git checkout -b hotfix/INC-789-fix-auth-bypass

2. Apply minimal fix (no unrelated changes)

3. Open PR with [HOTFIX] prefix in title

4. Get expedited review (target: < 2 hours response)

5. Merge to main → auto-deploys to Staging

6. Fast-track approval to Production in Azure DevOps

7. Tag the release: git tag v1.2.1
```
