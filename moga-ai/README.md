# Moga AI (`moga-ai.com`) — QA Audit & Test Cases

- **Target URL:** https://moga-ai.com/
- **Report Date:** December 10–11, 2026
- **Full QA Report & Test Cases:** [QA_Test_Report_and_Test_Cases.md](./QA_Test_Report_and_Test_Cases.md)

## Quick Highlights
- **Pages Audited:** Home (`/ar/home`), English route (`/en/home`), Contact (`/ar/contact-us`), 6 Platform pages (`/ar/platforms/*`), 9 Service pages (`/ar/services/*`), 404 behavior, and Mobile (`390×844`).
- **Critical/High Findings:**
  - `/ar/contact-us` renders without any contact form or contact channels.
  - Clicking the `EN` button or navigating directly to `/en/home` fails to switch the page out of Arabic (`lang="ar"`, `dir="rtl"`).
- **Medium/Low Findings:** Silent redirect to `/ar/home` (`200 OK`) on invalid URLs instead of 404, 54 lazy-loaded images in hidden tabs/sliders remain unloaded after full scroll, Hero `<h1>` missing spaces (`مدعومةبالذكاء الاصطناعيتُحدث`), missing `og:image`, accessibility gaps, and missing HTTP security headers.
