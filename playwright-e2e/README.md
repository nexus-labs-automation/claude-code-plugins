# Playwright E2E Plugin

Enterprise-grade Playwright E2E testing patterns for Claude Code.

## Features

- **Skill**: Core testing philosophy, locator strategies, anti-patterns
- **Agent**: Proactive test reviewer (auto-runs after `.spec.ts` edits)
- **Commands**: `/e2e-scaffold` and `/e2e-review`

## Installation

```bash
# Add to your project
claude --plugin ~/.claude/plugins/playwright-e2e
```

Or install globally in `~/.claude/settings.json`:
```json
{
  "plugins": ["~/.claude/plugins/playwright-e2e"]
}
```

## Usage

### Skill (Automatic)

Triggers on phrases like:
- "write playwright test"
- "e2e test"
- "playwright locator"
- "page object"

### Commands

```bash
# Generate test scaffolding
/playwright-e2e:e2e-scaffold login
/playwright-e2e:e2e-scaffold checkout --with-fixtures

# Review existing tests
/playwright-e2e:e2e-review
/playwright-e2e:e2e-review tests/e2e/
```

### Agent (Proactive)

The `e2e-reviewer` agent automatically runs after you create or edit `.spec.ts` files. It detects:

- `waitForTimeout()` usage (CRITICAL)
- CSS class selectors (CRITICAL)
- XPath expressions (CRITICAL)
- Auto-generated IDs (HIGH)
- Missing test isolation (HIGH)

## Core Principles

1. **Test user-visible behavior** - Role-based locators, visible assertions
2. **Isolate every test** - Fresh context, own data, no shared state
3. **Use web-first assertions** - Auto-waiting, no manual sleeps
4. **Never test third parties** - Mock external services
5. **Prefer API setup over UI** - Faster, more reliable

## Locator Priority

| Priority | Method | When to Use |
|----------|--------|-------------|
| 1 | `getByRole()` | Interactive elements |
| 2 | `getByLabel()` | Form controls |
| 3 | `getByText()` | Non-interactive elements |
| 4 | `getByTestId()` | When semantics fail |
| 5 | CSS/XPath | **AVOID** |

## Hookify Rules (Enforcement)

Copy these to your project's `.claude/` directory to enforce patterns:

```bash
# Copy all hooks
cp ~/.claude/plugins/playwright-e2e/examples/hookify.*.md .claude/
```

| Hook | Action | Catches |
|------|--------|---------|
| `e2e-pom-enforcement` | warn | Tests not using POM imports |
| `e2e-selectors-in-tests` | block | `page.getByRole()` in test files |
| `e2e-assertions-in-pom` | block | `expect()` in POM files |
| `e2e-mocking-in-pom` | block | `page.route()` in POM files |
| `e2e-wait-for-timeout` | block | `waitForTimeout()` anywhere |
| `e2e-conditional-skip` | warn | `if (count() > 0)`, silent passes |
| `e2e-headlessui-selectors` | block | `headlessui-*` ID selectors |

## References

Detailed patterns in `skills/playwright-e2e/references/`:
- `locators.md` - Chaining, filtering, examples
- `page-objects.md` - POM + fixtures pattern
- `auth.md` - storageState, multi-role
- `network.md` - Mocking, HAR recording
- `ci-cd.md` - GitHub Actions, sharding
- `headless-ui.md` - Dialog, Menu, Listbox (Tailwind UI)
- `anti-patterns.md` - What NOT to do

## License

MIT
