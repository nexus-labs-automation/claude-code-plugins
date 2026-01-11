# Locator Patterns

## Chaining Locators

```typescript
// Narrow down by parent
await page
  .getByRole('article')
  .filter({ hasText: 'Product A' })
  .getByRole('button', { name: 'Add to Cart' })
  .click();

// Within a specific card
const card = page.locator('[data-testid="product-card"]').filter({
  hasText: 'Premium Plan',
});
await card.getByRole('button', { name: 'Subscribe' }).click();
```

## Nth Element Selection

```typescript
await page.getByRole('listitem').nth(2).click(); // Third item (0-indexed)
await page.getByRole('listitem').first().click();
await page.getByRole('listitem').last().click();
```

## Role-Based Examples

```typescript
// Buttons
await page.getByRole('button', { name: 'Submit' }).click();
await page.getByRole('button', { name: /submit/i }).click(); // Case-insensitive

// Forms
await page.getByRole('textbox', { name: 'Email' }).fill('test@example.com');
await page.getByRole('checkbox', { name: 'Remember me' }).check();
await page.getByRole('combobox', { name: 'Country' }).selectOption('US');

// Navigation
await page.getByRole('navigation').getByRole('link', { name: 'Home' }).click();

// Dialogs
await expect(page.getByRole('dialog')).toBeVisible();
await page.getByRole('dialog').getByRole('button', { name: 'Confirm' }).click();
```

## Test ID Naming Convention

```
{component}-{element}-{qualifier}

Examples:
- checkout-submit-btn
- product-card-title
- nav-menu-toggle
- modal-close-btn
```

Configure custom attribute:
```typescript
// playwright.config.ts
export default defineConfig({
  use: {
    testIdAttribute: 'data-testid', // or 'data-pw'
  },
});
```
