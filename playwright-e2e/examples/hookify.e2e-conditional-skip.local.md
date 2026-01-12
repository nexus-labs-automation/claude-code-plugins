---
name: e2e-conditional-skip
enabled: true
event: file
action: warn
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.spec\.ts$
  - field: content
    operator: regex_match
    pattern: (catch\s*\{[^}]*test\.skip|if\s*\([^)]*\.count\(\)[^)]*\)\s*\{|if\s*\([^)]*isVisible\(\)[^)]*\)\s*\{[^}]*\}(?!\s*else))
---

**Conditional test execution detected!**

Tests that skip based on element presence can silently pass without testing anything.

**Why this matters:**
- If element is missing due to bug, test passes without catching it
- Creates false confidence in test coverage
- Bugs accumulate undetected

**Patterns found:**
- `catch { test.skip() }` - Skips when feature broken
- `if ((await el.count()) > 0)` - Silent pass if missing
- `if (await el.isVisible())` without else - Silent pass if hidden

**Fix:** Assert element exists, let test fail if missing:

```typescript
// ❌ BAD: Silent pass if button missing
if ((await rescheduleButton.count()) > 0) {
  await rescheduleButton.click();
}

// ✅ GOOD: Fail if button missing
await expect(rescheduleButton).toBeVisible();
await rescheduleButton.click();

// ❌ BAD: Skip when feature broken
try {
  await bookingWizard.selectSlot();
} catch {
  test.skip(true, 'No slots');  // HIDES THE BUG
}

// ✅ GOOD: Let test fail, fix the bug
await expect(timeSlots.first()).toBeVisible();
await timeSlots.first().click();
```
