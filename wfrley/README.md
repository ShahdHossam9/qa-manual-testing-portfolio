# Wfrley (`wfrley.com`) — QA Audit & Test Cases

- **Target URL:** https://wfrley.com/
- **Report Date:** December 10–11, 2026
- **Full QA Report & Test Cases:** [QA_Test_Report_and_Test_Cases.md](./QA_Test_Report_and_Test_Cases.md)

## Quick Highlights
- **Pages Audited:** Home (`/home`), Pricing (`/pricing`), Register (`/register`), Login flow (`admin.wfrley.com` vs `/login`), Arabic/French switcher, 404 route handling, and Mobile (`390×844`).
- **High Findings:**
  - Switching to Arabic (`العربية`) translates UI copy but keeps `<html lang="en">` and empty `dir` (LTR instead of RTL).
  - Unmatched routes (including navigating directly to `/login`) throw Angular Router `NG04002` and render a blank white page.
- **Medium/Low Findings:** `bootstrap-icons.js` CDN request fails (`net::ERR_BLOCKED_BY_ORB`) on every route, `/robots.txt` and `/sitemap.xml` return SPA HTML instead of TXT/XML, 3 `<h1>` tags on `/home`, missing SEO/OG metadata, slow initial load (`~43.4s`), invalid HTML nesting (`<button>` inside `<a>`), 11 images missing `alt`, and missing HTTP security headers.
