---
name: e2e-wait-for-timeout
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: (\.spec\.ts$|pages?/.*\.ts$|e2e/.*\.ts$)
  - field: content
    operator: contains
    pattern: waitForTimeout
---

**`waitForTimeout()` detected!**

Never use arbitrary timeouts. Use web-first assertions that auto-wait.

**Why this matters:**
- Arbitrary waits are flaky (too short = fails, too long = slow)
- Web-first assertions auto-retry until condition met
- `waitForTimeout` hides real timing issues

**Fix:** Replace with web-first assertion:

```typescript
// ❌ BAD: Arbitrary timeout
await page.waitForTimeout(2000);
await submitButton.click();

// ✅ GOOD: Wait for specific condition
await expect(submitButton).toBeEnabled();
await submitButton.click();

// ❌ BAD: Wait for animation
await modal.click();
await page.waitForTimeout(500);

// ✅ GOOD: Wait for result
await modal.click();
await expect(page.getByRole('dialog')).toBeHidden();
```
