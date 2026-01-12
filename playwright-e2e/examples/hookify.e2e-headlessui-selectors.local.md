---
name: e2e-headlessui-selectors
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: (\.spec\.ts$|pages?/.*\.ts$|e2e/.*\.ts$)
  - field: content
    operator: contains
    pattern: headlessui-
---

**HeadlessUI internal ID selector detected!**

Never use HeadlessUI's auto-generated IDs. They change between renders.

**Why this matters:**
- `headlessui-dialog-panel-:r0:` IDs are not stable
- IDs change on re-render, causing flaky tests
- HeadlessUI components have proper ARIA roles

**Fix:** Use role-based selectors:

```typescript
// ❌ BAD: HeadlessUI internal ID
await page.locator('[id^="headlessui-dialog-panel"]').click();
await page.locator('[id^="headlessui-menu-item"]').click();
await page.locator('[id^="headlessui-listbox-option"]').click();

// ✅ GOOD: Role-based selectors
await page.getByRole('dialog').click();
await page.getByRole('menuitem', { name: 'Edit' }).click();
await page.getByRole('option', { name: 'United States' }).click();
```

**HeadlessUI → ARIA Role mapping:**
| Component | Role |
|-----------|------|
| Dialog | `dialog` |
| Menu.Item | `menuitem` |
| Listbox.Option | `option` |
| Combobox.Option | `option` |
| Tab | `tab` |
| Tab.Panel | `tabpanel` |
