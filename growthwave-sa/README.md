# Growth Wave (`growthwave-sa.com`) — QA Audit & Test Cases

- **Target URL:** https://growthwave-sa.com/home
- **Report Date:** December 10–11, 2026
- **Full QA Report & Test Cases:** [QA_Test_Report_and_Test_Cases.md](./QA_Test_Report_and_Test_Cases.md)

## Quick Highlights
- **Pages Audited:** Home (`/home`), About Us (`/aboutus`), HR Consultations (`/hr-consultations`), Services (`/services`), Courses (`/Courses`), Resources (`/resources`), Contact Us (`/contact-us`), Policies (`/policies?tab=terms`), Login navigation (`/login`), EN switcher, 404 behavior, and Mobile (`390×844`).
- **High Findings:**
  - JavaScript runtime crash on `/aboutus` (`ERROR TypeError: Cannot read properties of undefined (reading 'nativeElement') at t.ngAfterViewInit`).
  - Course images hosted on `dashboard.growthwave-sa.com/pluginfile.php/...` fail to load inside `/Courses` (`brokenCount: 2`, `ERR_ABORTED`).
- **Medium/Low Findings:** Invalid merged `<meta charset="utf-8" name="viewport" ... maximum-scale=1, user-scalable=no">` disabling pinch-zoom, `/robots.txt` & `/sitemap.xml` returning SPA HTML, no 404 page, `X-Powered-By: ASP.NET` disclosure + missing security headers, 0 `<h1>` tags on `/home`, static `<title>Growth Wave</title>`, 14/14 images missing `alt` (plus `example.png` placeholders), and footer `<a>` tags missing `href`.
- **Passed Checks:** `EN` toggle switches `lang="en" dir="ltr"` cleanly; `/contact-us` reactive form validation messages work properly on empty submit; zero horizontal overflow on desktop & mobile.
