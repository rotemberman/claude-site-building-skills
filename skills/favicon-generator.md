# Favicon Generator Skill

Generate all required favicon sizes from a source image for a Next.js website.

## When to Use

- Setting up a new site's branding
- Updating an existing site's favicon/icon
- User provides a logo and wants it as the browser tab icon

## Prerequisites

- `sharp` package installed (usually comes with Next.js/Storybook)
- Source image (PNG or JPG, ideally square, at least 180x180px)
- Next.js project with App Router

## Procedure

### Step 1: Verify sharp is available

```bash
npm list sharp
```

If not installed:
```bash
npm install sharp
```

### Step 2: Locate or request source image

Ask user for a **square** image. If they provide a wide logo:
- Suggest cropping to just an icon/symbol portion
- A full text logo won't be readable at 16x16px

Common locations to check:
- `public/assets/images/`
- `public/images/`
- `public/`

### Step 3: Generate favicon files

Run this Node.js script (adjust paths as needed):

```javascript
const sharp = require('sharp');

const inputFile = './public/assets/images/SOURCE_IMAGE.png';

async function generateFavicons() {
  // favicon-16x16.png
  await sharp(inputFile)
    .resize(16, 16)
    .toFile('./public/favicon-16x16.png');
  console.log('Created favicon-16x16.png');

  // favicon-32x32.png
  await sharp(inputFile)
    .resize(32, 32)
    .toFile('./public/favicon-32x32.png');
  console.log('Created favicon-32x32.png');

  // apple-touch-icon.png (180x180)
  await sharp(inputFile)
    .resize(180, 180)
    .toFile('./public/apple-touch-icon.png');
  console.log('Created apple-touch-icon.png');

  // favicon.ico (32x32 works for modern browsers)
  await sharp(inputFile)
    .resize(32, 32)
    .toFile('./public/favicon.ico');
  console.log('Created favicon.ico');

  console.log('All favicons generated!');
}

generateFavicons().catch(console.error);
```

Execute with:
```bash
node -e "PASTE_SCRIPT_HERE"
```

### Step 4: Verify layout.tsx metadata

Check `src/app/[locale]/layout.tsx` (or `src/app/layout.tsx`) has the icons configured:

```typescript
export const metadata: Metadata = {
  icons: [
    {
      rel: 'apple-touch-icon',
      url: '/apple-touch-icon.png',
    },
    {
      rel: 'icon',
      type: 'image/png',
      sizes: '32x32',
      url: '/favicon-32x32.png',
    },
    {
      rel: 'icon',
      type: 'image/png',
      sizes: '16x16',
      url: '/favicon-16x16.png',
    },
    {
      rel: 'icon',
      url: '/favicon.ico',
    },
  ],
};
```

### Step 5: Test

1. Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
2. Check browser tab shows new icon
3. May need to clear browser cache if old icon persists

## Output Files

| File | Size | Purpose |
|------|------|---------|
| `public/favicon-16x16.png` | 16x16 | Small browser tabs |
| `public/favicon-32x32.png` | 32x32 | Standard favicon |
| `public/apple-touch-icon.png` | 180x180 | iOS home screen |
| `public/favicon.ico` | 32x32 | Legacy browser support |

## Common Issues

### Image looks blurry at small sizes
- Source image may have too much detail
- Use a simpler icon/symbol, not full logo text

### Old favicon still showing
- Clear browser cache
- Try incognito/private window
- Check if old favicon files still exist

### sharp not found
```bash
npm install sharp
```

## Verification Checklist

- [ ] All 4 favicon files created in `public/`
- [ ] layout.tsx has icons metadata
- [ ] Browser tab shows new icon after hard refresh
- [ ] Keep source image for future regeneration
