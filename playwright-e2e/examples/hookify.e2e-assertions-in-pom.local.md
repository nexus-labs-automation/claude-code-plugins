---
name: e2e-assertions-in-pom
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: (pages?|page-objects?)/.*\.ts$
  - field: content
    operator: regex_match
    pattern: (await\s+)?expect\(
---

**Assertions found in Page Object Model!**

Assertions must exist ONLY in test files. POMs should expose state helpers instead.

**Why this matters:**
- POMs should be reusable across different test scenarios
- Different tests may need different assertions for the same action
- Keeps POMs focused on interactions, tests focused on verification

**Fix:** Return state from POM, assert in test:

```typescript
// ❌ BAD: Assertion in POM
class LoginPage {
  async login(email: string) {
    await this.emailInput.fill(email);
    await expect(this.successMessage).toBeVisible();  // NO!
  }
}

// ✅ GOOD: Return state, assert in test
class LoginPage {
  async login(email: string) {
    await this.emailInput.fill(email);
  }

  async isLoggedIn(): Promise<boolean> {
    return this.successMessage.isVisible();
  }
}

// In test:
await loginPage.login('test@example.com');
await expect(loginPage.successMessage).toBeVisible();
```
