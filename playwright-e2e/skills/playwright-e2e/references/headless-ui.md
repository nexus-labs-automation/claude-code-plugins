# HeadlessUI Testing Patterns

HeadlessUI components are ARIA-compliant by default. Use role-based locators, not implementation details.

## Dialogs/Modals

```typescript
// ❌ WRONG: Implementation detail
const dialogPanel = page.locator('[id^="headlessui-dialog-panel"]');

// ✅ CORRECT: Role-based
const dialog = page.getByRole('dialog');
await expect(dialog).toBeVisible();
await dialog.getByRole('button', { name: 'Confirm' }).click();
```

## Menus/Dropdowns

```typescript
// ❌ WRONG: CSS classes
const menu = page.locator('.headlessui-menu-items');

// ✅ CORRECT: Role-based
await page.getByRole('button', { name: 'Options' }).click();
await page.getByRole('menuitem', { name: 'Edit' }).click();
```

## Listbox/Select

```typescript
// ❌ WRONG: HeadlessUI internals
const listbox = page.locator('[id^="headlessui-listbox"]');

// ✅ CORRECT: Role-based
await page.getByRole('combobox', { name: 'Country' }).click();
await page.getByRole('option', { name: 'United States' }).click();
```

## Combobox/Autocomplete

```typescript
// ✅ Search and select pattern
const combobox = page.getByRole('combobox', { name: 'Search customer' });
await combobox.fill('John');
await page.getByRole('option', { name: /John Doe/ }).click();
```

## Disclosure/Accordion

```typescript
// ✅ Button expands content
await page.getByRole('button', { name: 'Details' }).click();
await expect(page.getByRole('region')).toBeVisible();
```

## Transitions

HeadlessUI uses transitions. **Never use waitForTimeout** - use web-first assertions:

```typescript
// ❌ WRONG: Arbitrary wait
await page.waitForTimeout(500);
await expect(dialog).toBeVisible();

// ✅ CORRECT: Auto-waits for transition
await expect(dialog).toBeVisible({ timeout: 5000 });
```

## Tab/Focus Management

HeadlessUI traps focus in dialogs. Test with keyboard:

```typescript
// Open dialog
await page.getByRole('button', { name: 'Open' }).click();
await expect(page.getByRole('dialog')).toBeVisible();

// Tab should stay within dialog
await page.keyboard.press('Tab');
await page.keyboard.press('Tab');
await page.keyboard.press('Tab');

// Focus still in dialog
const focused = await page.evaluate(() =>
  document.activeElement?.closest('[role="dialog"]') !== null
);
expect(focused).toBe(true);

// Escape closes
await page.keyboard.press('Escape');
await expect(page.getByRole('dialog')).not.toBeVisible();
```

## Key Insight

**HeadlessUI adds proper ARIA roles automatically.** If you're using `locator('[id^="headlessui"]')`, you're doing it wrong. The role-based approach:
- Works with any HeadlessUI version
- Matches what screen readers see
- Won't break when HeadlessUI updates
- Tests user-facing behavior, not implementation
