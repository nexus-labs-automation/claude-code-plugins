---
name: e2e-selectors-in-tests
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.spec\.ts$
  - field: content
    operator: regex_match
    pattern: page\.(getByRole|getByLabel|getByText|getByTestId|getByPlaceholder|locator)\(
---

**Selectors found directly in test file!**

All selectors must live in Page Object Models, not test files.

**Why this matters:**
- Selectors in tests create duplication
- UI changes require updating multiple test files
- POMs centralize locator definitions

**Found pattern:** `page.getByRole()`, `page.getByLabel()`, `page.locator()`, etc.

**Fix:** Move selectors to POM, access via fixture:

```typescript
// ❌ BAD: Selector in test
test('login', async ({ page }) => {
  await page.getByLabel('Email').fill('test@example.com');
});

// ✅ GOOD: Use POM via fixture
test('login', async ({ loginPage }) => {
  await loginPage.fillEmail('test@example.com');
});
```
