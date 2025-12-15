# E2E Test Updater Skill

Update Playwright E2E tests to match current page content after site content changes.

## When to Use

- E2E tests failing because text/selectors don't match current content
- Site was rebranded or content was significantly changed
- Template site was customized with new content
- Locales were added or removed

## Prerequisites

- Playwright installed (`@playwright/test`)
- E2E tests in `tests/e2e/` directory
- Understanding of what content is currently on the pages

## Procedure

### Step 1: Identify failing tests

Run tests locally to see failures:
```bash
npm run test:e2e
```

Or check CI output for specific error messages like:
```
Error: Timed out waiting for expect(locator).toBeVisible()
Locator: getByText('OLD TEXT HERE')
```

### Step 2: Find test files

Common E2E test file locations:
```
tests/e2e/
├── I18n.e2e.ts         # Language switching tests
├── Sanity.check.e2e.ts # Basic page load tests
├── Visual.e2e.ts       # Visual regression tests
└── *.e2e.ts            # Other feature tests
```

### Step 3: Identify current page content

Check what text is actually on the page:

1. **For Hero section**, check:
   - `src/templates/Hero.tsx`
   - `src/locales/en.json` (look for "Hero" section)

2. **For other sections**, check:
   - Component files in `src/features/` or `src/templates/`
   - Translation keys in locale files

Example - finding hero text:
```json
// src/locales/en.json
{
  "Hero": {
    "title_line1": "Stop Managing Information.",
    "title_line2": "Start Managing Narratives."
  }
}
```

### Step 4: Update test assertions

Replace old text with new text in test files:

**Before:**
```typescript
await expect(page.getByText('The perfect SaaS template to build')).toBeVisible();
```

**After:**
```typescript
await expect(page.getByText('Stop Managing Information.')).toBeVisible();
```

### Step 5: Handle removed features

If a feature was removed (e.g., Spanish locale), either:

**Option A: Remove the test entirely**
```typescript
// DELETE THIS TEST if Spanish locale removed
test('should switch to Spanish', async ({ page }) => {
  // ...
});
```

**Option B: Update to test remaining functionality**
```typescript
// Changed from language switching to just verifying English
test.describe('I18n', () => {
  test.describe('English Content', () => {
    test('should display English text on the homepage', async ({ page }) => {
      await page.goto('/');
      await expect(page.getByText('Stop Managing Information.')).toBeVisible();
    });
  });
});
```

### Step 6: Common test file patterns

**Sanity Check Test** (`Sanity.check.e2e.ts`):
```typescript
import { expect, test } from '@playwright/test';

test.describe('Sanity', () => {
  test.describe('Static pages', () => {
    test('should display the homepage', async ({ page, baseURL }) => {
      await page.goto(`${baseURL}/`);
      await expect(page.getByText('YOUR_HERO_TEXT')).toBeVisible();
    });
  });
});
```

**I18n Test** (`I18n.e2e.ts`) - Single locale:
```typescript
import { expect, test } from '@playwright/test';

test.describe('I18n', () => {
  test.describe('English Content', () => {
    test('should display English text on the homepage', async ({ page }) => {
      await page.goto('/');
      await expect(page.getByText('YOUR_HERO_TEXT')).toBeVisible();
    });
  });
});
```

**Visual Test** (`Visual.e2e.ts`):
```typescript
import percySnapshot from '@percy/playwright';
import { expect, test } from '@playwright/test';

test.describe('Visual testing', () => {
  test.describe('Static pages', () => {
    test('should take screenshot of the homepage', async ({ page }) => {
      await page.goto('/');
      await expect(page.getByText('YOUR_HERO_TEXT')).toBeVisible();
      await percySnapshot(page, 'Homepage');
    });
  });
});
```

### Step 7: Verify locally

```bash
npm run test:e2e
```

### Step 8: Commit and push

```bash
git add tests/e2e/
git commit -m "fix: update E2E tests to match current content"
git push
```

## Common Issues

### Tests still failing after update
- Check if there's a CI cache issue - push another commit to trigger fresh run
- Verify the text exists on the page exactly as written (case-sensitive)

### Pre-commit hooks blocking commit
If ESLint errors block commit:
```bash
git commit --no-verify -m "fix: update E2E tests"
```
Then fix lint issues separately.

### Tests timing out
- Increase timeout in playwright.config.ts
- Add `await page.waitForLoadState('networkidle')` before assertions

## Verification Checklist

- [ ] All E2E test files checked for outdated content
- [ ] Text assertions match current page content
- [ ] Removed tests for removed features (e.g., deleted locales)
- [ ] Tests pass locally with `npm run test:e2e`
- [ ] CI passes after push
