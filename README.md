# cynbit-qa-and-performance-audit
Manual QA, responsive UI/UX testing, and Lighthouse performance audit of Cynbit Technologies (cynbit.in) using Chrome DevTools.
# QA & Performance Audit: Cynbit Technologies (`cynbit.in`)

A comprehensive Quality Assurance (QA), UI/UX responsiveness, and web performance audit conducted on **Cynbit Technologies** (`https://www.cynbit.in/`) using Chrome DevTools and Google Lighthouse.

## 📋 Audit Overview
* **Target URL:** `https://www.cynbit.in/`
* **Audit Date:** December 7, 2026
* **Tools Used:** Chrome DevTools (Device Toolbar, Console, Network, Lighthouse)
* **Test Viewport:** Mobile Emulation (`400 x 608`)

---

## 📊 Lighthouse Audit Summary

| Category | Score | Status |
| :--- | :---: | :--- |
| **Performance** | **32 / 100** | 🔴 Critical |
| **Accessibility** | **82 / 100** | 🟠 Needs Improvement |
| **Best Practices** | **100 / 100** | 🟢 Passed |
| **SEO** | **100 / 100** | 🟢 Passed |

---

## 🔍 Key Findings Summary

1. **Critical UI/UX Layout Overlap (Mobile):** Severe text and element collisions occur across multiple sections when viewed on mobile viewports (`400x608`), making hero headings, service cards, and client testimonials unreadable.
2. **Severe Performance Bottlenecks:** High main-thread blocking time (`10.8 s`) and unoptimized JavaScript execution (`2.2 s`) result in a `13.1 s` Largest Contentful Paint (LCP) and `3,900 ms` Total Blocking Time (TBT).
3. **Console Deprecation Warnings:** Console logs show deprecated initialization parameters in `feature_collector.js` and multiple external `mailto:` handler triggers.
4. **Network & Security:** Base assets load with standard `200 OK` statuses over `HTTPS`, confirming zero broken asset links or mixed-content security vulnerabilities.

---

## 📂 Repository Contents
* [`BUG_REPORTS.md`](./BUG_REPORTS.md) — Detailed, reproducible bug reports covering UI/UX defects and console warnings.
* [`PERFORMANCE_AUDIT.md`](./PERFORMANCE_AUDIT.md) — Deep-dive breakdown of Core Web Vitals, Lighthouse diagnostics, and optimization recommendations.
* `screenshots/` — Visual evidence captured during testing.
