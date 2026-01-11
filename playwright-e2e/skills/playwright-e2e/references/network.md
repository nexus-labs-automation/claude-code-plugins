# Network Mocking

## Route-Based Mocking

```typescript
await page.route('**/api/users', async (route) => {
  await route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify([
      { id: 1, name: 'John Doe' },
      { id: 2, name: 'Jane Smith' },
    ]),
  });
});
```

## Conditional Responses

```typescript
await page.route('**/api/products/*', async (route) => {
  const productId = route.request().url().split('/').pop();

  if (productId === '404') {
    await route.fulfill({ status: 404 });
  } else {
    await route.fulfill({
      status: 200,
      body: JSON.stringify({ id: productId, name: `Product ${productId}` }),
    });
  }
});
```

## Modify Request Headers

```typescript
await page.route('**/api/**', async (route) => {
  await route.continue({
    headers: {
      ...route.request().headers(),
      'Authorization': 'Bearer mock-token',
    },
  });
});
```

## Block Resources

```typescript
// Block images for faster tests
await page.route('**/*.{png,jpg,jpeg,gif,webp}', (route) => route.abort());

// Block analytics
await page.route('**/analytics/**', (route) => route.abort());
await page.route('**/gtag/**', (route) => route.abort());
```

## HAR Recording & Playback

```typescript
// Record
const context = await browser.newContext({
  recordHar: { path: 'recordings/api.har' },
});
// ... perform actions ...
await context.close();

// Playback
await page.routeFromHAR('recordings/api.har', {
  url: '**/api/**',
  update: false,
});
```

## Wait for Response

```typescript
const [response] = await Promise.all([
  page.waitForResponse('**/api/data'),
  page.getByRole('button', { name: 'Fetch' }).click(),
]);

const data = await response.json();
expect(data.items).toHaveLength(10);
```
