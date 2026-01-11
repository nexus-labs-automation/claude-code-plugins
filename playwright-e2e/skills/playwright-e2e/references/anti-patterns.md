# Anti-Patterns

## Locator Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| `.MuiButton-root` | Breaks with styling | `getByRole('button')` |
| `//div[@class="x"]` | XPath is fragile | Semantic locators |
| `button:nth-child(3)` | Layout breaks it | Filter by text/role |
| `#btn-123abc` | Auto-generated IDs | Stable `data-testid` |

```typescript
// ❌ Never
page.locator('.MuiButton-containedPrimary');
page.locator('//div[@class="container"]//button');
page.locator('button:nth-child(3)');

// ✅ Always
page.getByRole('button', { name: 'Submit' });
page.getByTestId('submit-button');
```

## Timing Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| `waitForTimeout(3000)` | Arbitrary delay | Web-first assertions |
| `sleep(2000)` | Wastes time | Wait for conditions |
| No waits at all | Race conditions | Auto-waiting locators |

```typescript
// ❌ Never
await page.waitForTimeout(3000);
await page.click('button');

// ✅ Always
await expect(page.getByRole('button')).toBeEnabled();
await page.getByRole('button').click();
```

## Structure Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| Shared state | Tests interfere | Isolate each test |
| Test dependencies | Order-dependent | Self-contained tests |
| Over-mocking | Tests pass, app fails | Mock boundaries only |
| Third-party testing | Uncontrollable | Mock external services |

## CI/CD Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| Too many workers | Resource contention | Limit to 1 on CI |
| No retries | Transient failures | 1-2 retries on CI |
| Sensitive artifacts | Security risk | Short retention |
| No sharding | Slow pipelines | Shard across machines |

## Detection Regex

Use these to find anti-patterns:
```
waitForTimeout\(
\.locator\(['"]\.\w
\.locator\(['"]//
\.locator\(['"]#\w+-\w+-\w+
```
