# Bug Reports — `https://www.cynbit.in/`

## BUG-001: Severe Text & Component Overlapping on Mobile Viewport
* **Severity:** Critical
* **Priority:** High
* **Category:** UI/UX & Responsive Design
* **Environment:** Chrome Browser (DevTools Mobile Emulation: `400 x 608`)

### Description
When scrolling through the landing page on a mobile screen width (`400px`), multiple headings, subtext paragraphs, buttons, and section cards collide and overlap vertically. Elements from adjacent sections bleed into one another, rendering text illegible.

### Steps to Reproduce
1. Navigate to `https://www.cynbit.in/`.
2. Open Chrome DevTools (`F12` or `Ctrl+Shift+I`) and toggle the Device Toolbar (`Ctrl+Shift+M`).
3. Set dimensions to `400 x 608` (Responsive).
4. Scroll vertically through the Hero, *Our Ecosystem*, *Domain Mastery*, *Bitelevate*, and *Testimonials* sections.

### Expected Result
All sections, cards, and typography should stack cleanly with proper vertical margins, padding, and responsive flex/grid wrapping.

### Actual Result
Text layers overlap directly on top of each other (e.g., *"Architecting the future with..."* animated text colliding with static text, and overlapping cards in *Bitelevate* and *Foundational Pillars*).

### Recommended Fix
* Audit CSS positioning (`position: absolute` or fixed heights like `height: 100vh`) on mobile breakpoints (`@media (max-width: 768px)`).
* Replace fixed container heights with `min-height: auto` and use standard Flexbox/CSS Grid flow with explicit `gap` and `margin` spacing.

---

## BUG-002: Excessive Main-Thread Blocking & Input Delay on Page Load
* **Severity:** High
* **Priority:** High
* **Category:** Performance
* **Environment:** Lighthouse Mobile Audit

### Description
The browser's main thread is blocked for `10.8 seconds` during initial page load, resulting in a `3,900 ms` Total Blocking Time (TBT) and a `13.1 s` Largest Contentful Paint (LCP). Users experience frozen scrolling and delayed interactions immediately after opening the site.

### Steps to Reproduce
1. Open `https://www.cynbit.in/` in Chrome.
2. Open DevTools > **Lighthouse** tab.
3. Select **Navigation** mode and **Mobile** device.
4. Click **Analyze page load**.

### Expected Result
* Largest Contentful Paint (LCP) should be under `2.5 s`.
* Total Blocking Time (TBT) should be under `200 ms`.

### Actual Result
* **LCP:** `13.1 s`
* **TBT:** `3,900 ms`
* **Speed Index:** `8.1 s`
* **Performance Score:** `32 / 100`

### Recommended Fix
* Defer non-critical JavaScript bundles and split code to eliminate the `138 KiB` of unused JavaScript.
* Optimize heavy DOM animations causing the `19 long main-thread tasks`.

---

## BUG-003: Deprecated Initialization Parameters Logged in Console
* **Severity:** Low
* **Priority:** Medium
* **Category:** Code Quality / Console Warnings
* **Environment:** Chrome DevTools Console

### Description
The browser console outputs deprecation warnings during page initialization regarding parameter formatting.

### Console Output
```text
Using deprecated parameters for the initialization function; pass a single object instead (feature_collector.js:23)
