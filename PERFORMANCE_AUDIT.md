# Lighthouse Performance & Diagnostics Audit

**Target URL:** `https://www.cynbit.in/`  
**Audit Timestamp:** 5:41:57 PM IST (December 7, 2026)  
**Overall Performance Score:** **32 / 100**

---

## 1. Core Web Vitals & Metrics

| Metric | Measured Value | Target Threshold | Rating |
| :--- | :---: | :---: | :--- |
| **First Contentful Paint (FCP)** | `3.1 s` | `< 1.8 s` | 🔴 Poor |
| **Largest Contentful Paint (LCP)** | `13.1 s` | `< 2.5 s` | 🔴 Poor |
| **Total Blocking Time (TBT)** | `3,900 ms` | `< 200 ms` | 🔴 Poor |
| **Speed Index (SI)** | `8.1 s` | `< 3.4 s` | 🔴 Poor |
| **Cumulative Layout Shift (CLS)** | `0` | `< 0.1` | 🟢 Good |

---

## 2. Diagnostics Breakdown

Lighthouse flagged the following specific bottlenecks dragging down the performance score:

1. **Minimize main-thread work — `10.8 s`**
   * The browser spends over 10 seconds parsing, compiling, and executing scripts/styles on the main thread.
2. **Reduce JavaScript execution time — `2.2 s`**
   * Heavy client-side scripts delay hydration and interactivity.
3. **Reduce unused JavaScript — `Est. savings of 138 KiB`**
   * Unused script bundles are downloaded and parsed upfront on initial load.
4. **Avoid long main-thread tasks — `19 long tasks found`**
   * 19 individual JavaScript tasks exceed `50 ms`, causing noticeable UI freezes during animations.
5. **Page prevented back/forward cache restoration — `1 failure reason`**
   * Caching headers or unload listeners prevent instant back/forward browser navigation.

---

## 3. Network & Security Observations

* **Protocol:** Served securely over `HTTPS` (`https://www.cynbit.in/`).
* **Network Requests:** All primary JS chunks (`page-*.js`, `contact-*.js`, `bitelevate-*.js`) and fetch calls (`ai-agents-business-operations`) returned `200 OK` statuses.
* **Transfer Size:** `25.8 kB` transferred / `3.1 MB` uncompressed resources loaded across `43 requests` (`Finish: 6.25 s`).

---

## 4. Actionable Improvement Recommendations

1. **Code Splitting & Tree Shaking:** Implement dynamic imports (`React.lazy` / Next.js dynamic imports) so off-screen sections (like *Testimonials* and *Footer*) do not block the initial hero render.
2. **Optimize Text Rotator Animations:** Replace heavy JS-driven text animations in the hero banner with lightweight CSS `@keyframes` transitions to reduce main-thread long tasks.
3. **Enable Back/Forward Cache (bfcache):** Remove any `unload` event listeners and adjust `Cache-Control` headers so returning visitors experience instant page loads.
4. **Accessibility Enhancements (Score: 82/100):** Ensure sufficient color contrast ratios on light-blue/grey cards and add explicit `aria-label` attributes to icon-only navigation buttons.
```[cite: 1, 2, 3, 4]
