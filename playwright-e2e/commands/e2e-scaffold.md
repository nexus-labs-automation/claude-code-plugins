---
name: e2e-scaffold
description: Generate Playwright test scaffolding with best practices
argument-hint: <page-name> [--with-fixtures]
allowed-tools:
  - Write
  - Read
  - Glob
---

# E2E Scaffold Command

Generate Playwright test files following enterprise best practices.

## Arguments

- `page-name`: Name of the page/feature (e.g., "login", "checkout", "dashboard")
- `--with-fixtures`: Also generate fixture file with page object registration

## What to Generate

### 1. Page Object: `pages/{PageName}Page.ts`

```typescript
import { Page, Locator, expect } from '@playwright/test';

export class {PageName}Page {
  readonly page: Page;
  // Add locators using getByRole, getByLabel, getByTestId

  constructor(page: Page) {
    this.page = page;
    // Initialize locators
  }

  async goto() {
    await this.page.goto('/{page-name}');
  }

  // Add action methods
}
```

### 2. Test File: `tests/{page-name}.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { {PageName}Page } from '../pages/{PageName}Page';

test.describe('{PageName}', () => {
  let {pageName}Page: {PageName}Page;

  test.beforeEach(async ({ page }) => {
    {pageName}Page = new {PageName}Page(page);
    await {pageName}Page.goto();
  });

  test('should display correctly', async () => {
    // Add assertions
  });
});
```

### 3. (Optional) Fixture: `fixtures/index.ts`

If `--with-fixtures` is provided:

```typescript
import { test as base } from '@playwright/test';
import { {PageName}Page } from '../pages/{PageName}Page';

type Fixtures = {
  {pageName}Page: {PageName}Page;
};

export const test = base.extend<Fixtures>({
  {pageName}Page: async ({ page }, use) => {
    await use(new {PageName}Page(page));
  },
});

export { expect } from '@playwright/test';
```

## Rules

1. Use role-based locators by default
2. Include proper TypeScript types
3. Follow naming convention: `{PageName}Page` for classes
4. Add TODO comments for user to fill in specific locators
