# Landing Section Generator Skill

Create new landing page sections following established patterns with i18n support.

## When to Use

- Adding a new section to a landing page (Features, Pricing, FAQ, Testimonials, etc.)
- Creating custom content sections
- Building out a site from a template

## Prerequisites

- Next.js with App Router
- next-intl for translations
- Tailwind CSS
- Existing section components as reference (Hero, Footer, etc.)

## Project Structure

```
src/
├── features/
│   └── [product-name]/     # Product-specific sections
│       ├── BusinessImpact.tsx
│       ├── DemoForm.tsx
│       └── HowItWorks.tsx
├── templates/              # Generic reusable templates
│   ├── Hero.tsx
│   ├── Footer.tsx
│   └── Navbar.tsx
├── locales/
│   └── en.json             # Translation strings
└── app/
    └── [locale]/
        └── (unauth)/
            └── page.tsx    # Landing page composition
```

## Procedure

### Step 1: Plan the section

Define:
- **Section name**: e.g., "Testimonials", "Pricing", "FAQ"
- **Content structure**: What data/text will it display?
- **Layout**: Grid, list, cards, etc.
- **Interactive elements**: Buttons, accordions, tabs?

### Step 2: Add translations

Add section strings to `src/locales/en.json`:

```json
{
  "Testimonials": {
    "title": "What Our Customers Say",
    "subtitle": "Real feedback from real users",
    "testimonial1_quote": "This product changed everything...",
    "testimonial1_author": "Jane Doe",
    "testimonial1_role": "CEO, TechCorp",
    "testimonial2_quote": "Amazing experience...",
    "testimonial2_author": "John Smith",
    "testimonial2_role": "CTO, StartupXYZ"
  }
}
```

### Step 3: Create the component

#### Basic Section Template

```typescript
// src/features/[product]/Testimonials.tsx
'use client';

import { useTranslations } from 'next-intl';

import { FadeIn, StaggerChildren, StaggerItem } from '@/components/animations';
import { Section } from '@/features/landing/Section';

export const Testimonials = () => {
  const t = useTranslations('Testimonials');

  const testimonials = [
    {
      quote: t('testimonial1_quote'),
      author: t('testimonial1_author'),
      role: t('testimonial1_role'),
    },
    {
      quote: t('testimonial2_quote'),
      author: t('testimonial2_author'),
      role: t('testimonial2_role'),
    },
  ];

  return (
    <Section id="testimonials" className="py-24 bg-gray-50">
      <div className="mx-auto max-w-6xl px-4">
        {/* Header */}
        <FadeIn className="text-center mb-16">
          <h2 className="text-4xl font-bold text-gray-900 mb-4">
            {t('title')}
          </h2>
          <p className="text-xl text-gray-600 max-w-2xl mx-auto">
            {t('subtitle')}
          </p>
        </FadeIn>

        {/* Content Grid */}
        <StaggerChildren className="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
          {testimonials.map((testimonial, index) => (
            <StaggerItem key={index}>
              <div className="bg-white rounded-xl p-8 shadow-lg hover:shadow-xl transition-shadow">
                <blockquote className="text-gray-700 mb-6">
                  "{testimonial.quote}"
                </blockquote>
                <div className="flex items-center gap-4">
                  <div className="w-12 h-12 rounded-full bg-gradient-to-br from-primary to-secondary" />
                  <div>
                    <div className="font-semibold text-gray-900">
                      {testimonial.author}
                    </div>
                    <div className="text-sm text-gray-500">
                      {testimonial.role}
                    </div>
                  </div>
                </div>
              </div>
            </StaggerItem>
          ))}
        </StaggerChildren>
      </div>
    </Section>
  );
};
```

### Step 4: Add to landing page

Update `src/app/[locale]/(unauth)/page.tsx`:

```typescript
import { Testimonials } from '@/features/[product]/Testimonials';

const IndexPage = () => {
  return (
    <>
      <Navbar />
      <Hero />
      <BusinessImpact />
      <Testimonials />  {/* Add new section */}
      <HowItWorks />
      <DemoForm />
      <Footer />
    </>
  );
};
```

---

## Common Section Types

### Features Grid
```typescript
const features = [
  { icon: Zap, title: t('feature1_title'), description: t('feature1_desc') },
  { icon: Shield, title: t('feature2_title'), description: t('feature2_desc') },
  { icon: Clock, title: t('feature3_title'), description: t('feature3_desc') },
];

return (
  <div className="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
    {features.map((feature, i) => (
      <div key={i} className="p-6 rounded-lg border">
        <feature.icon className="w-12 h-12 text-primary mb-4" />
        <h3 className="text-xl font-semibold mb-2">{feature.title}</h3>
        <p className="text-gray-600">{feature.description}</p>
      </div>
    ))}
  </div>
);
```

### Pricing Cards
```typescript
const plans = [
  { name: t('basic_name'), price: t('basic_price'), features: [...] },
  { name: t('pro_name'), price: t('pro_price'), features: [...], popular: true },
  { name: t('enterprise_name'), price: t('enterprise_price'), features: [...] },
];
```

### FAQ Accordion
```typescript
const faqs = [
  { question: t('faq1_q'), answer: t('faq1_a') },
  { question: t('faq2_q'), answer: t('faq2_a') },
];
```

### Stats/Metrics
```typescript
const stats = [
  { value: '50M+', label: t('stat1_label') },
  { value: '99.9%', label: t('stat2_label') },
  { value: '24/7', label: t('stat3_label') },
];
```

---

## Section Component (Wrapper)

If you don't have a Section component, create one:

```typescript
// src/features/landing/Section.tsx
import type { ReactNode } from 'react';

type SectionProps = {
  id?: string;
  className?: string;
  children: ReactNode;
};

export const Section = ({ id, className = '', children }: SectionProps) => {
  return (
    <section id={id} className={`relative ${className}`}>
      {children}
    </section>
  );
};
```

---

## Styling Patterns

### Consistent spacing
```css
/* Standard section padding */
py-16 md:py-24 lg:py-32

/* Container max-width */
max-w-6xl mx-auto px-4
```

### Background variations
```css
/* Light background */
bg-gray-50

/* White */
bg-white

/* Gradient */
bg-gradient-to-b from-white to-gray-50

/* Accent background */
bg-primary/5
```

### Typography hierarchy
```css
/* Section title */
text-3xl md:text-4xl lg:text-5xl font-bold

/* Section subtitle */
text-lg md:text-xl text-gray-600

/* Card title */
text-xl font-semibold

/* Body text */
text-gray-600 leading-relaxed
```

---

## Common Issues

### Translations not showing
- Verify key exists in locale JSON
- Check `useTranslations('SectionName')` matches JSON key
- Restart dev server after adding new keys

### Section not appearing
- Verify import path is correct
- Check component is added to page.tsx
- Look for TypeScript errors

### Layout issues
- Use responsive classes: `md:`, `lg:` prefixes
- Test on mobile viewport
- Check container max-width

---

## Verification Checklist

- [ ] Translations added to en.json
- [ ] Component created with proper TypeScript types
- [ ] 'use client' added if using hooks/interactivity
- [ ] Section added to page.tsx in correct order
- [ ] Responsive design tested (mobile, tablet, desktop)
- [ ] Animations working (if using FadeIn, etc.)
- [ ] Links/buttons functional
- [ ] Accessibility: proper headings, alt text, focus states
