# Animation Setup Skill

Set up framer-motion animations in a Next.js site with reusable animation components.

## When to Use

- Adding animations to a Next.js site
- Creating smooth scroll-triggered animations
- Adding micro-interactions to UI elements
- Building animated counters or statistics

## Prerequisites

- Next.js 14+ with App Router
- Tailwind CSS (optional but recommended)

## Procedure

### Step 1: Install framer-motion

```bash
npm install framer-motion
```

### Step 2: Create animation components directory

```bash
mkdir -p src/components/animations
```

### Step 3: Create reusable animation components

#### FadeIn Component
Fades content in when it enters the viewport.

```typescript
// src/components/animations/FadeIn.tsx
'use client';

import { motion, useReducedMotion } from 'framer-motion';
import type { ReactNode } from 'react';

type FadeInProps = {
  children: ReactNode;
  delay?: number;
  duration?: number;
  direction?: 'up' | 'down' | 'left' | 'right' | 'none';
  className?: string;
};

export const FadeIn = ({
  children,
  delay = 0,
  duration = 0.5,
  direction = 'up',
  className = '',
}: FadeInProps) => {
  const prefersReducedMotion = useReducedMotion();

  const directions = {
    up: { y: 40 },
    down: { y: -40 },
    left: { x: 40 },
    right: { x: -40 },
    none: {},
  };

  if (prefersReducedMotion) {
    return <div className={className}>{children}</div>;
  }

  return (
    <motion.div
      initial={{ opacity: 0, ...directions[direction] }}
      whileInView={{ opacity: 1, x: 0, y: 0 }}
      viewport={{ once: true, margin: '-100px' }}
      transition={{ duration, delay, ease: 'easeOut' }}
      className={className}
    >
      {children}
    </motion.div>
  );
};
```

#### StaggerChildren Component
Staggers animation of child elements.

```typescript
// src/components/animations/StaggerChildren.tsx
'use client';

import { motion, useReducedMotion } from 'framer-motion';
import type { ReactNode } from 'react';

type StaggerChildrenProps = {
  children: ReactNode;
  staggerDelay?: number;
  className?: string;
};

const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1,
    },
  },
};

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.5, ease: 'easeOut' },
  },
};

export const StaggerChildren = ({
  children,
  staggerDelay = 0.1,
  className = '',
}: StaggerChildrenProps) => {
  const prefersReducedMotion = useReducedMotion();

  if (prefersReducedMotion) {
    return <div className={className}>{children}</div>;
  }

  return (
    <motion.div
      variants={{
        ...containerVariants,
        visible: {
          ...containerVariants.visible,
          transition: { staggerChildren: staggerDelay },
        },
      }}
      initial="hidden"
      whileInView="visible"
      viewport={{ once: true, margin: '-50px' }}
      className={className}
    >
      {children}
    </motion.div>
  );
};

export const StaggerItem = ({
  children,
  className = '',
}: {
  children: ReactNode;
  className?: string;
}) => {
  const prefersReducedMotion = useReducedMotion();

  if (prefersReducedMotion) {
    return <div className={className}>{children}</div>;
  }

  return (
    <motion.div variants={itemVariants} className={className}>
      {children}
    </motion.div>
  );
};
```

#### AnimatedCounter Component
Animates numbers counting up.

```typescript
// src/components/animations/AnimatedCounter.tsx
'use client';

import { animate, motion, useInView, useReducedMotion } from 'framer-motion';
import { useEffect, useRef, useState } from 'react';

type AnimatedCounterProps = {
  value: number;
  duration?: number;
  prefix?: string;
  suffix?: string;
  className?: string;
};

export const AnimatedCounter = ({
  value,
  duration = 2,
  prefix = '',
  suffix = '',
  className = '',
}: AnimatedCounterProps) => {
  const [displayValue, setDisplayValue] = useState(0);
  const ref = useRef<HTMLSpanElement>(null);
  const isInView = useInView(ref, { once: true, margin: '-100px' });
  const prefersReducedMotion = useReducedMotion();

  useEffect(() => {
    if (!isInView) return;

    if (prefersReducedMotion) {
      setDisplayValue(value);
      return;
    }

    const controls = animate(0, value, {
      duration,
      ease: 'easeOut',
      onUpdate: (latest) => setDisplayValue(Math.round(latest)),
    });

    return () => controls.stop();
  }, [isInView, value, duration, prefersReducedMotion]);

  return (
    <motion.span ref={ref} className={className}>
      {prefix}
      {displayValue}
      {suffix}
    </motion.span>
  );
};
```

#### ScrollProgress Component
Shows a progress bar as user scrolls.

```typescript
// src/components/animations/ScrollProgress.tsx
'use client';

import { motion, useReducedMotion, useScroll, useSpring } from 'framer-motion';

type ScrollProgressProps = {
  color?: string;
  height?: number;
  zIndex?: number;
};

export const ScrollProgress = ({
  color = 'linear-gradient(90deg, #4A9B94 0%, #2D5F5D 100%)',
  height = 3,
  zIndex = 100,
}: ScrollProgressProps) => {
  const prefersReducedMotion = useReducedMotion();
  const { scrollYProgress } = useScroll();
  const scaleX = useSpring(scrollYProgress, {
    stiffness: 100,
    damping: 30,
    restDelta: 0.001,
  });

  if (prefersReducedMotion) {
    return null;
  }

  return (
    <motion.div
      style={{
        scaleX,
        position: 'fixed',
        top: 0,
        left: 0,
        right: 0,
        height,
        background: color,
        transformOrigin: '0%',
        zIndex,
      }}
    />
  );
};
```

### Step 4: Create barrel export

```typescript
// src/components/animations/index.ts
export { FadeIn } from './FadeIn';
export { StaggerChildren, StaggerItem } from './StaggerChildren';
export { AnimatedCounter } from './AnimatedCounter';
export { ScrollProgress } from './ScrollProgress';
```

### Step 5: Use in components

```typescript
// Example: Hero.tsx
'use client';

import { motion } from 'framer-motion';
import { FadeIn } from '@/components/animations';

export const Hero = () => {
  return (
    <section>
      <FadeIn>
        <h1>Welcome to our site</h1>
      </FadeIn>

      <FadeIn delay={0.2}>
        <p>This appears slightly after the title</p>
      </FadeIn>

      <motion.button
        whileHover={{ scale: 1.05 }}
        whileTap={{ scale: 0.95 }}
      >
        Get Started
      </motion.button>
    </section>
  );
};
```

---

## Important: 'use client' Directive

All animation components MUST have `'use client'` at the top because framer-motion uses React hooks and browser APIs.

```typescript
'use client';  // REQUIRED

import { motion } from 'framer-motion';
```

---

## Common Animation Patterns

### Hover Effects
```typescript
<motion.div
  whileHover={{ scale: 1.02 }}
  transition={{ duration: 0.2 }}
>
  Card content
</motion.div>
```

### Entrance Animations
```typescript
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

### Scroll-Triggered
```typescript
<motion.div
  initial={{ opacity: 0 }}
  whileInView={{ opacity: 1 }}
  viewport={{ once: true }}
>
  Appears on scroll
</motion.div>
```

---

## Common Issues

### "Cannot use import statement outside a module"
- Make sure component has `'use client'` directive

### Animations not working in production
- Check if component is being rendered server-side
- Add `'use client'` to component

### Animations janky/laggy
- Use `transform` properties (scale, x, y) instead of `width`, `height`, `top`, `left`
- Reduce animation complexity

### User prefers reduced motion
- All components above respect `useReducedMotion()` hook
- Animations are disabled for users who prefer reduced motion

---

## Verification Checklist

- [ ] framer-motion installed
- [ ] Animation components created with 'use client'
- [ ] Components respect reduced motion preferences
- [ ] Animations smooth and performant
- [ ] Test on mobile devices
