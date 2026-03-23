# Testing Strategy Overview

> **[POLICY]** All services must maintain the testing quality bars defined in this document.

---

## The Testing Pyramid

We follow the testing pyramid model:

```
        /\
       /  \
      / E2E \          10% — Slow, expensive, high confidence
     /────────\
    /Integration\      20% — Medium speed, tests component contracts
   /────────────\
  /  Unit Tests  \     70% — Fast, cheap, tests logic in isolation
 /────────────────\
```

| Level | What it tests | Speed | Cost | Target % |
|---|---|---|---|---|
| Unit | Individual functions, methods, components in isolation | Fast (ms) | Low | 70% |
| Integration | Multiple components working together, real infrastructure | Medium (seconds) | Medium | 20% |
| E2E | Full user workflows through the UI | Slow (minutes) | High | 10% |

Do not invert this pyramid. Over-reliance on E2E tests creates slow, fragile test suites.

---

## Coverage Targets

**[POLICY]** Minimum code coverage thresholds enforced in CI:

| Metric | Minimum |
|---|---|
| Line coverage | 80% |
| Branch coverage | 75% |

Coverage is measured per service/application. The CI pipeline fails if thresholds are not met.

**What counts toward coverage:**
- Business logic in Application and Domain layers (C#)
- Service functions (Python)
- Component logic (Angular)

**Excluded from coverage requirements:**
- Auto-generated code (migrations, scaffolded code)
- Entry points (`Program.cs`, `main.py`)
- Pure data transfer objects (DTOs/records with no logic)
- Test code itself

---

## Test Naming Convention

All test names must follow this pattern:

```
<MethodOrScenario>_<GivenCondition>_<ExpectedResult>
```

Examples:
```
# C# / Python
GetUser_WhenUserExists_ReturnsUser
CreateOrder_WhenItemOutOfStock_ThrowsOutOfStockException
CalculateTotal_WithDiscountApplied_ReturnsDiscountedPrice

# Angular (describe/it style)
describe('UserProfileComponent')
  it('should display user name when user is loaded')
  it('should show error message when loading fails')
```

---

## Test Quality Standards

A good test has these properties:

**F.I.R.S.T. principles:**
- **Fast** — runs in milliseconds (unit), seconds (integration)
- **Independent** — no shared mutable state between tests; each test sets up and tears down its own data
- **Repeatable** — produces the same result every time, in any order
- **Self-validating** — has a clear pass/fail assertion; no manual verification
- **Timely** — written alongside the code, not as an afterthought

**Anti-patterns to avoid:**
- Tests that always pass (no assertions)
- Tests that test implementation details (change the internal structure, tests break)
- Tests that depend on execution order
- Tests with `Thread.Sleep()` or arbitrary delays (use `WaitForAsync` or proper async patterns)
- Tests that only test happy paths (cover error paths too)
- Production data in test fixtures

---

## Test Doubles

Use test doubles to isolate units under test:

| Double type | When to use | Example |
|---|---|---|
| **Stub** | Returns predefined values, no verification | Return a fixed user from a repo |
| **Mock** | Verifies interactions (was method called?) | Verify email was sent |
| **Fake** | Working implementation, not production-grade | In-memory repository |
| **Spy** | Records calls for later inspection | |

In general:
- Prefer **stubs/fakes** for dependencies that return data.
- Use **mocks** sparingly — only when the interaction itself is what you're testing.

---

## CI Integration

**[POLICY]** The following test gates must pass before merging to `main`:

| Gate | Scope | Failure action |
|---|---|---|
| Unit tests | All changes | Block merge |
| Integration tests | All changes | Block merge |
| Coverage threshold | New code + existing | Block merge |
| E2E smoke tests | Staging environment post-deploy | Trigger rollback alert |

Tests run in Azure DevOps pipelines. See [Azure DevOps Pipelines](../03-deployment-and-release/azure-devops-pipelines.md) for pipeline configuration.

---

## Test Data Management

- Unit tests: use hardcoded constants or builder/factory patterns for test data
- Integration tests: seed data in test setup; clean up in teardown
- E2E tests: use dedicated test user accounts; never use production data
- **[POLICY]** No personally identifiable information (PII) in test data committed to source control
