# Section 02: Testing Standards

This section defines the testing strategy, tooling, and minimum quality bars for all software delivered by the engineering team.

## Documents

| Document | Purpose |
|---|---|
| [Testing Strategy Overview](./testing-strategy-overview.md) | Testing pyramid, coverage targets, CI integration |
| [Unit Testing](./unit-testing.md) | Unit test standards per stack (C#, Python, Angular) |
| [Integration Testing](./integration-testing.md) | API, database, and service integration tests |
| [E2E Testing](./e2e-testing.md) | End-to-end testing with Cypress |

## Testing Tooling Summary

| Stack | Unit Tests | Integration Tests | E2E Tests | Coverage |
|---|---|---|---|---|
| C# (.NET) | xUnit + FluentAssertions + NSubstitute | `WebApplicationFactory` + Testcontainers | — | Cobertura |
| Python | pytest + pytest-asyncio | pytest + httpx + Testcontainers | — | pytest-cov |
| Angular | Jest + Angular Testing Library | HttpClientTestingModule | Cypress | Istanbul |

## Non-Negotiables

- **[POLICY]** Tests must be written for all new code.
- **[POLICY]** CI pipeline fails if code coverage drops below 80%.
- **[POLICY]** All tests must pass before a PR can be merged.
- **[POLICY]** Flaky tests must be fixed or quarantined within 2 sprints.
