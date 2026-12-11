# Manual QA Testing Portfolio — Web Applications Audit

**Prepared by:** Eng. Shahd Hossam (`ShahdHossam9`)  
**Audit Date:** December 10–11, 2026  
**Scope:** Non-destructive Manual & Exploratory QA Testing, Functional Verification, UI/UX & Responsive Checks (`1440×900` Desktop & `390×844` Mobile), i18n/RTL Verification, SEO & Accessibility Review, and HTTP Security Header Inspection across three live web platforms.

---

## Tested Platforms Summary

| # | Platform | Target URL | Primary Stack Observed | Key Confirmed Findings | Report |
|---|---|---|---|---|---|
| 1 | **Moga AI** | https://moga-ai.com/ | Angular / SSR + Cloudflare | Empty `/ar/contact-us` (no form), broken `EN` switch & `/en/home` stays Arabic (`rtl`), no 404 page, 54 lazy images unloaded in hidden sections, H1 spacing typo, missing `og:image` & security headers | [Moga AI QA Report](./moga-ai/QA_Test_Report_and_Test_Cases.md) |
| 2 | **Wfrley** | https://wfrley.com/ | Angular + Cloudflare | Broken RTL switch (`dir` stays empty & `lang="en"` when Arabic is selected), `/login` & unknown routes throw `NG04002` + blank page, broken `bootstrap-icons.js` CDN (`ERR_BLOCKED_BY_ORB`), HTML returned for `robots.txt`/`sitemap.xml`, 3 `<h1>` tags, slow load (`~43.4s`) | [Wfrley QA Report](./wfrley/QA_Test_Report_and_Test_Cases.md) |
| 3 | **Growth Wave** | https://growthwave-sa.com/home | Angular + ASP.NET + Cloudflare | Runtime `TypeError` (`nativeElement` undefined) on `/aboutus`, failing Moodle course thumbnails on `/Courses`, invalid `<meta charset+viewport>` disabling zoom, HTML returned for `robots.txt`/`sitemap.xml`, 0 `<h1>` tags, 14/14 images missing `alt`, `X-Powered-By: ASP.NET` exposed | [Growth Wave QA Report](./growthwave-sa/QA_Test_Report_and_Test_Cases.md) |

---

## Testing Methodology & Boundaries

- **Non-destructive live inspection:** Verified live DOM, routing, navigation flows, language switchers, client-side form validation, console/runtime errors, network requests, image loading after full-page scroll, responsive viewports, HTTP response headers, and SEO/accessibility attributes.
- **Production safety:** No production forms were submitted to backend endpoints, no test user accounts were created on live servers, and no automated load/stress or security exploitation payloads were sent.
- **Clean artifacts:** Tool-generated browser extension errors (if any) were excluded; every reported defect includes direct observed evidence from live runs on **December 10–11, 2026**.
