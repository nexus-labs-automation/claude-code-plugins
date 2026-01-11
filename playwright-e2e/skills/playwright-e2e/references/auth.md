# Authentication Patterns

## Setup Project Pattern (Recommended)

```typescript
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        storageState: 'playwright/.auth/user.json',
      },
      dependencies: ['setup'],
    },
  ],
});
```

```typescript
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();

  await page.waitForURL('/dashboard');
  await page.context().storageState({ path: authFile });
});
```

**Add to `.gitignore`:**
```
playwright/.auth/
```

## Multiple Roles

```typescript
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'admin-tests',
      use: { storageState: 'playwright/.auth/admin.json' },
      dependencies: ['setup'],
      testMatch: /.*admin.*\.spec\.ts/,
    },
    {
      name: 'user-tests',
      use: { storageState: 'playwright/.auth/user.json' },
      dependencies: ['setup'],
      testMatch: /.*user.*\.spec\.ts/,
    },
  ],
});
```

## API-Based Auth (Faster)

```typescript
setup('authenticate via API', async ({ request }) => {
  const response = await request.post('/api/auth/login', {
    data: {
      email: process.env.TEST_USER_EMAIL,
      password: process.env.TEST_USER_PASSWORD,
    },
  });

  await request.storageState({ path: 'playwright/.auth/api-user.json' });
});
```

## One Account Per Worker (Stateful Tests)

```typescript
setup('authenticate', async ({ page }, testInfo) => {
  const workerIndex = testInfo.workerIndex;
  const email = `testuser${workerIndex}@example.com`;

  await page.goto('/login');
  await page.getByLabel('Email').fill(email);
  // ...
  await page.context().storageState({
    path: `playwright/.auth/user${workerIndex}.json`
  });
});
```
