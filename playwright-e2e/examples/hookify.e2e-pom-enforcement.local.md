---
name: e2e-pom-enforcement
enabled: true
event: file
action: warn
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.spec\.ts$
  - field: content
    operator: not_contains
    pattern: from.*pages/|from.*fixtures/|from.*page-objects/
---

**Page Object Model not detected in E2E test!**

This test file doesn't import from `pages/`, `fixtures/`, or `page-objects/`.

**Why this matters:**
- Inline locators create duplication across tests
- Changes to UI require updates in multiple test files
- Page objects centralize locator definitions
- Fixtures provide test isolation and reusability

**Required pattern:**

```typescript
// fixtures/index.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{ loginPage: LoginPage }>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
});

// tests/login.spec.ts
import { test, expect } from '../fixtures';

test('user can login', async ({ loginPage }) => {
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password');
});
```

**To fix:**
1. Create a page object in `pages/` or `page-objects/`
2. Create fixtures in `fixtures/` that instantiate page objects
3. Import `test` from your fixtures file instead of `@playwright/test`

---

## Installation

Copy this file to your project's `.claude/` directory:

```bash
cp ~/.claude/plugins/playwright-e2e/examples/hookify.e2e-pom-enforcement.local.md .claude/
```
