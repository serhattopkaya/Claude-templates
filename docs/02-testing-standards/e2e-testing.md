# End-to-End Testing Standards

> **[GUIDELINE]** E2E tests cover critical user journeys. Not every feature requires an E2E test.

End-to-end tests verify complete user workflows through the real application UI against a deployed environment. They are slower and more expensive to maintain than unit or integration tests — use them selectively for the highest-value journeys.

---

## Tool: Cypress

All Angular applications use **Cypress** for E2E testing.

### Why Cypress

- First-class Angular support via `@cypress/angular`
- Time-travel debugging with screenshot/video capture
- Network request interception and stubbing
- CI-friendly with Docker runner support

### Setup

```bash
npm install --save-dev cypress @cypress/angular
npx cypress open  # initial setup
```

```json
// cypress.config.ts
import { defineConfig } from 'cypress';

export default defineConfig({
  e2e: {
    baseUrl: 'http://localhost:4200',
    specPattern: 'cypress/e2e/**/*.cy.ts',
    screenshotsFolder: 'cypress/screenshots',
    videosFolder: 'cypress/videos',
    retries: { runMode: 1, openMode: 0 },
  },
});
```

---

## Test Structure — Page Object Model (POM)

**[POLICY]** All E2E tests must use the Page Object Model pattern. This decouples test logic from UI selectors and makes tests resilient to UI changes.

```
cypress/
├── e2e/
│   ├── auth/
│   │   ├── login.cy.ts
│   │   └── logout.cy.ts
│   ├── users/
│   │   └── user-management.cy.ts
│   └── orders/
│       └── create-order.cy.ts
├── pages/
│   ├── login.page.ts
│   ├── user-list.page.ts
│   └── order-form.page.ts
├── fixtures/
│   └── users.json
└── support/
    ├── commands.ts
    └── e2e.ts
```

### Page Object Example

```typescript
// cypress/pages/login.page.ts
export class LoginPage {
  visit(): void {
    cy.visit('/login');
  }

  fillEmail(email: string): void {
    cy.get('[data-testid="email-input"]').clear().type(email);
  }

  fillPassword(password: string): void {
    cy.get('[data-testid="password-input"]').clear().type(password);
  }

  submit(): void {
    cy.get('[data-testid="login-button"]').click();
  }

  login(email: string, password: string): void {
    this.visit();
    this.fillEmail(email);
    this.fillPassword(password);
    this.submit();
  }

  getErrorMessage(): Cypress.Chainable {
    return cy.get('[data-testid="error-message"]');
  }
}
```

### Test Example

```typescript
// cypress/e2e/auth/login.cy.ts
import { LoginPage } from '../../pages/login.page';
import { DashboardPage } from '../../pages/dashboard.page';

describe('Login', () => {
  const loginPage = new LoginPage();
  const dashboardPage = new DashboardPage();

  it('should redirect to dashboard after successful login', () => {
    loginPage.login('admin@example.com', 'correctpassword');
    dashboardPage.getWelcomeMessage().should('contain', 'Welcome');
    cy.url().should('include', '/dashboard');
  });

  it('should show error message with invalid credentials', () => {
    loginPage.login('admin@example.com', 'wrongpassword');
    loginPage.getErrorMessage().should('be.visible').and('contain', 'Invalid credentials');
  });

  it('should require email to be filled', () => {
    loginPage.visit();
    loginPage.submit();
    cy.get('[data-testid="email-error"]').should('be.visible');
  });
});
```

---

## Data-testid Attributes

**[POLICY]** All interactive elements and key content elements must have `data-testid` attributes:

```html
<!-- Correct — testable, stable -->
<input data-testid="email-input" type="email" />
<button data-testid="login-button">Login</button>
<div data-testid="error-message">{{ error }}</div>

<!-- Wrong — fragile, subject to CSS/structure changes -->
<input class="email-field" />
<button id="btn-login">Login</button>
```

`data-testid` attributes are only for testing — strip them in production builds if desired.

---

## Critical User Journeys to Cover

Identify and maintain E2E tests for these tiers:

**Tier 1 — Must have E2E coverage (smoke tests):**
- User authentication (login, logout, token refresh)
- Primary business workflow (e.g., create order, submit form)
- Payment / checkout flows (if applicable)

**Tier 2 — Should have E2E coverage:**
- User registration / onboarding
- Search and filter functionality
- Error recovery flows (session expired, network error)

**Tier 3 — Unit/integration tests are sufficient:**
- Form validation
- UI display logic
- Individual component interactions

---

## Running E2E Tests

### Locally

```bash
# Start app first
ng serve

# Open Cypress interactive runner
npx cypress open

# Run headless
npx cypress run
```

### In CI (Azure DevOps)

E2E tests run against the **Staging** environment after deployment:

```yaml
# In CD pipeline, after staging deploy
- stage: E2ETests
  jobs:
    - job: CypressE2E
      pool:
        vmImage: ubuntu-latest
      steps:
        - task: NodeTool@0
          inputs: { versionSpec: '20.x' }
        - script: npm ci
        - script: npx cypress run --config baseUrl=$(STAGING_URL)
          env:
            CYPRESS_username: $(E2E_TEST_USERNAME)
            CYPRESS_password: $(E2E_TEST_PASSWORD)
        - task: PublishTestResults@2
          inputs:
            testResultsFiles: 'cypress/results/*.xml'
          condition: always()
        - task: PublishPipelineArtifact@1
          inputs:
            targetPath: 'cypress/screenshots'
            artifactName: 'cypress-screenshots'
          condition: failed()
```

---

## Flaky Test Policy

A flaky test is one that produces inconsistent results without code changes.

**[POLICY]** Flaky tests must be:

1. **Immediately quarantined** — tagged with `@flaky` and excluded from blocking CI
2. **Investigated and fixed within 2 sprints** — treat as a defect with sprint priority
3. **Deleted if not fixable** — a deleted test is better than a test that gives false confidence

```typescript
// Tag flaky test for quarantine
it.skip('[FLAKY ABC-123] should handle concurrent requests', () => {
  // ...
});
```

Track all flaky tests in the issue tracker.
