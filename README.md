# Claude Site Building Skills

A collection of reusable skills for Claude to use when building websites. These skills document best practices, step-by-step procedures, and code templates for common site-building tasks.

## How to Use

Reference this repository in your project's `CLAUDE.md`:

```markdown
## Skills Reference
When performing site-building tasks, reference skills from:
https://github.com/rotemberman/claude-site-building-skills

Available skills:
- favicon-generator: Generate favicons from a source image
- e2e-test-updater: Update E2E tests to match current content
- locale-manager: Add/remove locales and manage translations
- animation-setup: Set up framer-motion animations
- landing-section: Create new landing page sections
```

## Available Skills

| Skill | Description | Use When |
|-------|-------------|----------|
| [favicon-generator](skills/favicon-generator.md) | Generate all favicon sizes from a source image | Updating site branding/icon |
| [e2e-test-updater](skills/e2e-test-updater.md) | Update E2E tests to match current page content | Tests failing due to content changes |
| [locale-manager](skills/locale-manager.md) | Add/remove locales and sync translations | Changing supported languages |
| [animation-setup](skills/animation-setup.md) | Set up framer-motion with reusable components | Adding animations to a Next.js site |
| [landing-section](skills/landing-section.md) | Create new landing page sections | Building out landing pages |

## Skill Format

Each skill follows this structure:
- **When to Use**: Scenarios where this skill applies
- **Prerequisites**: What needs to be in place first
- **Procedure**: Step-by-step instructions
- **Code Templates**: Reusable code snippets
- **Common Issues**: Troubleshooting guide
- **Verification**: How to confirm success

## Tech Stack Assumptions

These skills assume:
- Next.js 14+ (App Router)
- TypeScript
- Tailwind CSS
- next-intl for i18n
- Playwright for E2E tests
- sharp for image processing (usually already installed)

Adjust as needed for different stacks.
