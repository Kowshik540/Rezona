# Rezona — Production-Ready Components

> Enterprise-grade UI components for the **Resume ATS Checker SaaS** platform.
> Battle-tested, accessible, and mobile-optimized out of the box.

---

## Table of Contents

- [Overview](#overview)
- [Components](#components)
  - [TailorResumeModal](#tailorresumemodal)
  - [Header](#header)
  - [TemplatePickerModal](#templatepickermodal)
- [Installation](#installation)
- [CSS Customization](#css-customization)
- [Backend Integration](#backend-integration)
- [Accessibility](#accessibility)
- [Responsive Breakpoints](#responsive-breakpoints)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)
- [QA & Testing Checklists](#qa--testing-checklists)
- [Deployment Checklist](#deployment-checklist)
- [Version History](#version-history)

---

## Overview

This package ships three drop-in components that replace their v1 counterparts with zero breaking API changes. Every component follows WCAG AA contrast standards, uses semantic HTML, and degrades gracefully on older devices.

| Component | Version | Status |
|---|---|---|
| TailorResumeModal | v3 | ✅ Production Ready |
| Header | v2 | ✅ Production Ready |
| TemplatePickerModal | v2 | ✅ Production Ready |

---

## Components

### TailorResumeModal

**Files:** `TailorResumeModal.v3.js` · `TailorResumeModal.v2.css`

Collects job targeting information from the user and submits it to `/resume/modify` for AI-assisted resume tailoring.

**What's new in v3:**

- Real-time field validation with progressive error clearing
- Character counter with threshold warnings
- Quick-fill example buttons to speed up testing
- Loading states with step-by-step progress indicators
- Submit button auto-disables while the form is invalid or a request is in flight
- Full keyboard and screen-reader support
- Touch targets enforced at ≥ 44 × 44 px

---

### Header

**Files:** `Header.v2.js` · `Header.v2.css`

Sticky top navigation with backdrop blur, active-link indicators, and a gradient CTA button.

**What's new in v2:**

- Semantic landmarks: `role="banner"`, `role="navigation"`
- `aria-live` status region for dynamic updates
- Focus management and full keyboard traversal
- Mobile-ready hamburger structure
- GPU-accelerated transitions at 60 FPS

---

### TemplatePickerModal

**Files:** `TemplatePickerModal.v2.js` · `TemplatePickerModal.v2.css`

Template selection gallery with live preview and one-click PDF download.

**What's new in v2:**

- 6 templates (3 free · 3 premium with badges)
- Iframe-based live preview with proper sandbox attributes
- Improved download error handling and retry messaging
- Responsive CSS Grid layout with correct aspect ratios
- Loading spinners during network operations

---

## Installation

### 1 — Back up existing files

```bash
cp client/src/components/TailorResumeModal.js  client/src/components/TailorResumeModal.backup.js
cp client/src/components/TemplatePickerModal.js client/src/components/TemplatePickerModal.backup.js
cp client/src/components/Header.js              client/src/components/Header.backup.js
```

### 2 — Copy new files

```bash
cp TailorResumeModal.v3.js   client/src/components/TailorResumeModal.js
cp TailorResumeModal.v2.css  client/src/components/TailorResumeModal.css

cp TemplatePickerModal.v2.js  client/src/components/TemplatePickerModal.js
cp TemplatePickerModal.v2.css client/src/components/TemplatePickerModal.css

cp Header.v2.js   client/src/components/Header.js
cp Header.v2.css  client/src/components/Header.css
```

### 3 — Add CSS imports

In your `App.css` or `index.css`:

```css
@import './components/TailorResumeModal.css';
@import './components/TemplatePickerModal.css';
@import './components/Header.css';
```

### 4 — Verify

```bash
npm start
```

Walk through the smoke test:

1. Header renders and all nav links are clickable
2. "Tailor Resume" button opens the modal
3. Fill in test data — validation messages appear and clear correctly
4. Submit navigates to the template picker
5. Select a template and download a PDF

---

## CSS Customization

All visual tokens live in CSS custom properties. Override any of them in your `:root` block and every component updates automatically.

```css
:root {
  /* Brand */
  --color-accent-primary:   #6366f1;   /* Buttons, links, focus rings */
  --color-accent-secondary: #a5b4fc;   /* Hover states, badges */

  /* Backgrounds */
  --color-bg-primary:       #12131f;   /* Page background */

  /* Text */
  --color-text-primary:     #f0f0f8;   /* Body copy */
  --color-text-tertiary:    #8b8fa8;   /* Placeholders, hints */

  /* Spacing */
  --space-lg:               16px;      /* Base padding unit */

  /* Shape */
  --border-radius-md:       10px;      /* Buttons and cards */
}
```

To re-brand with a single change, swap `--color-accent-primary` to your brand hex.

---

## Backend Integration

### `POST /resume/modify` — TailorResumeModal

**Request:**

```json
{
  "resumeId": "string",
  "jobTitle": "string",
  "jobDescription": "string",
  "skills": ["string"]
}
```

**Response:**

```json
{
  "success": true,
  "tailoredContent": {},
  "suggestedSkills": ["string"],
  "error": "string | undefined"
}
```

---

### `POST /resume/download` — TemplatePickerModal

**Request:**

```json
{
  "resumeId": "string",
  "templateId": "string",
  "jobTitle": "string"
}
```

**Response:** PDF blob (`Content-Type: application/pdf`)

---

## Accessibility

### Keyboard shortcuts

| Key | Action |
|---|---|
| `Tab` | Move to next focusable element |
| `Shift + Tab` | Move to previous focusable element |
| `Enter` | Submit focused form or activate button |
| `Escape` | Close modal (disabled while loading) |

### Screen reader support

- Modals use `role="dialog"` with descriptive `aria-label`
- All form fields have associated `<label>` elements
- Inline errors use `role="alert"` for immediate announcement
- Async status messages use `aria-live="polite"`
- Focus is trapped inside open modals and restored on close

### Standards compliance

- WCAG 2.1 AA color contrast throughout
- Minimum touch target size: 44 × 44 px
- No information conveyed by color alone
- Tested with VoiceOver (macOS/iOS) and NVDA (Windows)

---

## Responsive Breakpoints

| Breakpoint | Width | Layout |
|---|---|---|
| Desktop | ≥ 1024 px | Side-by-side, full width |
| Tablet | 768 – 1023 px | Stacked grid, adjusted spacing |
| Mobile | 480 – 767 px | Single column, large touch targets |
| Small mobile | < 480 px | Minimal layout, oversized buttons |

---

## Performance

The following optimizations are already applied — no configuration needed:

- CSS custom properties (zero JS runtime overhead)
- `transform` and `opacity` animations only (GPU composited)
- Event delegation reduces listener count
- Modals mount on demand (no idle memory cost)
- `useCallback` and `useMemo` prevent unnecessary re-renders

**Optional: lazy-load modals**

```jsx
import { lazy, Suspense } from 'react';

const TailorResumeModal   = lazy(() => import('./TailorResumeModal'));
const TemplatePickerModal = lazy(() => import('./TemplatePickerModal'));

// Wrap call sites:
<Suspense fallback={<LoadingSpinner />}>
  <TailorResumeModal {...props} />
</Suspense>
```

---

## Troubleshooting

**Modal doesn't close with Escape**
The Escape handler is intentionally disabled while a request is in flight. Verify the `loading` prop returns to `false` after the API call resolves or rejects.

```jsx
// Close is blocked while loading
onKeyDown={e => e.key === 'Escape' && !loading && onClose()}
```

**CSS isn't applying**
Check that each component imports its own stylesheet. A missing import is the most common cause.

```js
import './TailorResumeModal.css';
```

**Buttons don't respond to clicks**
The submit button is disabled when `loading` is `true` or the required fields are empty. Open DevTools → Elements and inspect the `disabled` attribute.

```jsx
disabled={loading || !jobRole.trim()}
```

**Template preview is blank**
The preview relies on the `/resume/download` endpoint returning a valid PDF blob. Open DevTools → Network, trigger a preview, and confirm the response has `Content-Type: application/pdf` and a non-zero body.

---

## QA & Testing Checklists

### Functional

- [ ] Modals open and close correctly (button click + Escape)
- [ ] Form validation triggers on blur and clears on correction
- [ ] Error messages appear and are announced by screen readers
- [ ] Submit button enables only when all required fields are valid
- [ ] Loading spinner appears during API calls
- [ ] PDF download triggers a file save dialog
- [ ] All navigation links route correctly

### Responsive

- [ ] 375 px — all text readable, all buttons tappable
- [ ] 768 px — grid adapts, no horizontal scroll
- [ ] 1280 px — full layout, no overflow

### Accessibility

- [ ] Tab order is logical throughout each flow
- [ ] All interactive elements have visible focus indicators
- [ ] Screen reader announces modal open/close and error states
- [ ] Keyboard-only navigation completes all user flows
- [ ] Color contrast passes WCAG AA (use browser DevTools or axe)

### Browser

- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS 12+)
- [ ] Chrome Mobile (Android 8+)

---

## Deployment Checklist

### Code quality

- [ ] `npm run lint` — zero errors
- [ ] `npm run format` — no diff
- [ ] No `console.error` or `console.warn` in DevTools
- [ ] No deprecated React API warnings

### Performance

- [ ] Lighthouse score ≥ 90 (Performance, Accessibility, Best Practices)
- [ ] Bundle size within budget
- [ ] No memory leaks after repeated open/close cycles
- [ ] Animations stay at 60 FPS on mid-range mobile

### Security

- [ ] No API keys or secrets in source code
- [ ] HTTPS enforced in all environments
- [ ] CORS headers restrict origins to your domains
- [ ] All user input validated and sanitized server-side

### Observability

- [ ] Error tracking configured (e.g. Sentry)
- [ ] Analytics events fire on key interactions
- [ ] Performance monitoring active
- [ ] User feedback channel available

---

## Version History

| Version | Date | Notes |
|---|---|---|
| **v2.1** | Current | Production-ready; enterprise styling and full accessibility |
| v2.0 | — | Accessibility pass; ARIA, keyboard, focus management |
| v1.0 | — | Initial release |

---

**Browser support:** Chrome, Firefox, Safari, Edge (latest two versions each)
**Mobile support:** iOS Safari 12+, Chrome Mobile, Android 8+
**Last updated:** May 2024
