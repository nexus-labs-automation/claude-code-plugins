# Page Object Model

## Architecture Rules

**If any rule is violated, the solution is incorrect.**

| Rule | Requirement |
|------|-------------|
| **Structure** | Each page → own POM file. Shared components (modals, nav, wizards) → shared POMs |
| **Selectors** | ALL selectors in POMs. Tests contain ZERO selectors. Prefer role > label > testid |
| **Assertions** | Assertions ONLY in test files. POMs expose state (`isLoaded()`, `hasError()`) |
| **Interactions** | Tests interact via POM methods ONLY. No `page.click()` in tests |
| **Mocking** | NO API mocking in POMs. Mocks belong in test files or fixtures |

## POM Anatomy

```typescript
// pages/LoginPage.ts
export class LoginPage {
  // 1. Locators as readonly properties
  readonly emailInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');           // Role-based
    this.submitButton = page.getByRole('button', { name: 'Sign in' });
    this.errorMessage = page.getByRole('alert');
  }

  // 2. Navigation
  async goto() {
    await this.page.goto('/login');
  }

  // 3. Actions (no assertions!)
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.submitButton.click();
  }

  // 4. State helpers (return values, don't assert)
  async isLoaded(): Promise<boolean> {
    return this.emailInput.isVisible();
  }

  async getErrorText(): Promise<string | null> {
    if (await this.errorMessage.isVisible()) {
      return this.errorMessage.textContent();
    }
    return null;
  }
}
```

## Test File Pattern

```typescript
// tests/login.spec.ts
import { test, expect } from '../fixtures';  // NOT from @playwright/test

test('shows error for invalid credentials', async ({ loginPage }) => {
  await loginPage.goto();
  await loginPage.login('bad@email.com', 'wrong');

  // Assertions HERE, not in POM
  await expect(loginPage.errorMessage).toBeVisible();
  expect(await loginPage.getErrorText()).toContain('Invalid');
});
```

## Fixture Injection

```typescript
// fixtures/index.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';

type Fixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
};

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },
});

export { expect } from '@playwright/test';
```

## Shared Component POMs

```typescript
// pages/components/ConfirmDialog.ts
export class ConfirmDialog {
  readonly dialog: Locator;
  readonly confirmButton: Locator;
  readonly cancelButton: Locator;

  constructor(page: Page) {
    this.dialog = page.getByRole('dialog');
    this.confirmButton = this.dialog.getByRole('button', { name: /confirm|yes|delete/i });
    this.cancelButton = this.dialog.getByRole('button', { name: /cancel|no/i });
  }

  async confirm() {
    await this.confirmButton.click();
  }

  async cancel() {
    await this.cancelButton.click();
  }

  async isOpen(): Promise<boolean> {
    return this.dialog.isVisible();
  }
}
```

## Anti-Patterns

```typescript
// ❌ BAD: Selector in test file
test('login', async ({ page }) => {
  await page.getByLabel('Email').fill('test@example.com');  // Selector in test!
});

// ❌ BAD: Assertion in POM
class LoginPage {
  async login(email: string) {
    await this.emailInput.fill(email);
    await expect(this.submitButton).toBeEnabled();  // Assertion in POM!
  }
}

// ❌ BAD: API mock in POM
class DashboardPage {
  async mockData() {
    await this.page.route('/api/data', ...);  // Mock in POM!
  }
}

// ✅ GOOD: All patterns correct
test('login', async ({ loginPage }) => {
  await loginPage.goto();
  await loginPage.login('test@example.com', 'password');
  await expect(loginPage.successMessage).toBeVisible();  // Assertion in test
});
```
