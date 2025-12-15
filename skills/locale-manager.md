# Locale Manager Skill

Add, remove, or manage locales (i18n) in a Next.js site using next-intl.

## When to Use

- Adding support for a new language
- Removing a language that's no longer needed
- Syncing translation keys across locale files
- Fixing missing translations

## Prerequisites

- next-intl configured
- Locale files in `src/locales/` (e.g., `en.json`, `es.json`)
- AppConfig with locale settings in `src/utils/AppConfig.ts`

## Project Structure

```
src/
├── locales/
│   ├── en.json          # English translations
│   ├── es.json          # Spanish translations (if enabled)
│   └── he.json          # Hebrew translations (if enabled)
├── utils/
│   └── AppConfig.ts     # Locale configuration
├── middleware.ts        # Locale routing middleware
└── app/
    └── [locale]/        # Locale-based routing
```

---

## Procedure: Adding a New Locale

### Step 1: Create locale file

Copy an existing locale file as a starting point:
```bash
cp src/locales/en.json src/locales/fr.json
```

### Step 2: Translate content

Update all values in the new locale file:
```json
{
  "Hero": {
    "title_line1": "Arrêtez de gérer l'information.",
    "title_line2": "Commencez à gérer les récits."
  }
}
```

### Step 3: Update AppConfig.ts

Add the locale to the configuration:
```typescript
// src/utils/AppConfig.ts
export const AllLocales = ['en', 'fr'] as const;
// or
export const AppConfig = {
  locales: [
    { id: 'en', name: 'English' },
    { id: 'fr', name: 'Français' },
  ],
  defaultLocale: 'en',
};
```

### Step 4: Update middleware (if needed)

Check `src/middleware.ts` includes the new locale in routing.

### Step 5: Add E2E tests for new locale

```typescript
// tests/e2e/I18n.e2e.ts
test('should display French text on the homepage', async ({ page }) => {
  await page.goto('/fr');
  await expect(page.getByText('Arrêtez de gérer')).toBeVisible();
});
```

### Step 6: Test

```bash
npm run dev
# Visit http://localhost:3000/fr
```

---

## Procedure: Removing a Locale

### Step 1: Delete locale file

```bash
rm src/locales/es.json
rm src/locales/he.json
```

### Step 2: Update AppConfig.ts

Remove from locale list:
```typescript
// Before
export const AllLocales = ['en', 'es', 'he'] as const;

// After
export const AllLocales = ['en'] as const;
```

### Step 3: Update middleware

If middleware has explicit locale checks, update them.

### Step 4: Update E2E tests

Remove or update tests that reference removed locales:
- `tests/e2e/I18n.e2e.ts` - Remove language switching tests
- `tests/e2e/Visual.e2e.ts` - Remove Spanish/Hebrew screenshot tests

### Step 5: Remove language switcher (optional)

If only one locale remains, consider removing the language switcher UI from `Navbar.tsx`.

### Step 6: Commit

```bash
git add -A
git commit -m "chore: remove [locale] locale"
```

---

## Procedure: Syncing Translation Keys

When English has new keys that other locales are missing:

### Step 1: Find missing keys

Compare locale files:
```bash
# Quick diff to see differences
diff <(jq 'keys' src/locales/en.json) <(jq 'keys' src/locales/es.json)
```

Or manually compare JSON structure.

### Step 2: Add missing keys with placeholders

Add missing keys to other locales with `[TODO]` prefix:
```json
{
  "NewSection": {
    "title": "[TODO] New Feature Title",
    "description": "[TODO] Description here"
  }
}
```

### Step 3: Get translations

Either:
- Use a translation service
- Ask user to provide translations
- Use AI to generate initial translations (verify with native speaker)

---

## Locale File Structure

Standard structure for locale JSON:
```json
{
  "Navbar": {
    "home": "Home",
    "about": "About"
  },
  "Hero": {
    "title": "Welcome",
    "subtitle": "Get started"
  },
  "Footer": {
    "copyright": "© 2024 Company"
  }
}
```

### Naming Conventions
- Top-level keys = Component or Section names (PascalCase)
- Nested keys = Specific text elements (snake_case or camelCase)
- Keep structure consistent across all locale files

---

## Common Issues

### "Missing message" errors
- Key exists in one locale but not another
- Run sync procedure above

### Locale not showing in URL
- Check middleware.ts configuration
- Verify locale is in AllLocales array

### RTL languages (Hebrew, Arabic) not displaying correctly
Check layout.tsx handles direction:
```typescript
const direction = locale === 'he' || locale === 'ar' ? 'rtl' : 'ltr';
return <html lang={locale} dir={direction}>
```

### E2E tests failing after locale changes
- Use the e2e-test-updater skill to fix tests

---

## Verification Checklist

### Adding a locale:
- [ ] Locale file created with all keys
- [ ] AppConfig.ts updated
- [ ] Middleware allows new locale
- [ ] Site loads at `/[locale]` URL
- [ ] E2E tests added/updated

### Removing a locale:
- [ ] Locale file deleted
- [ ] AppConfig.ts updated
- [ ] E2E tests updated (removed locale-specific tests)
- [ ] No broken links to removed locale
- [ ] CI passes
