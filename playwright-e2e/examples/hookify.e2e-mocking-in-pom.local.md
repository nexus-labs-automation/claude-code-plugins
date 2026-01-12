---
name: e2e-mocking-in-pom
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: (pages?|page-objects?)/.*\.ts$
  - field: content
    operator: regex_match
    pattern: page\.route\(|page\.unroute\(
---

**API mocking found in Page Object Model!**

API mocks belong in test files or fixtures, not POMs.

**Why this matters:**
- POMs should represent UI, not API behavior
- Different tests need different mock responses
- Mocks in POMs couple UI representation to test data

**Fix:** Move mocking to test file or fixture:

```typescript
// ❌ BAD: Mock in POM
class DashboardPage {
  async setupMocks() {
    await this.page.route('/api/data', ...);  // NO!
  }
}

// ✅ GOOD: Mock in test or fixture
// fixtures/mocks.ts
export async function mockDashboardApi(page: Page) {
  await page.route('/api/dashboard', async (route) => {
    await route.fulfill({ json: { data: [] } });
  });
}

// In test:
test('dashboard loads', async ({ page, dashboardPage }) => {
  await mockDashboardApi(page);
  await dashboardPage.goto();
});
```
