# Pagelove ATS template

Public source: [pagelove/ats-template](https://github.com/pagelove/ats-template). This repository carries the prepared ATS implementation and its source history. The original pagelove/pagelove-ats repository is preserved. Publishing this code does not establish native hosted application permissions or intake acceptance.

This native HTML template keeps roles, candidates and activity records in its source documents. Read [the document-first project record](DOCUMENT-FIRST-REVIEW.md), site/README.html and site/admin/auth.html before installation. Preserve the parameterized site/roles/:role_name/index.html route; Windows requires a checkout mechanism that can preserve or extract this Git path, such as a Linux environment. Do not rename the native route to make a Windows checkout pass.

Run python scripts/check-document-first.py for source identity and inline-script syntax checks. Actual composed routes, application intake, permissions, concurrency and delivery require verification on the target Pagelove host. Use fictional records until those gates pass.

## Consumer regression checks

GitHub Actions runs the affected browser tasks in Chromium, Firefox and WebKit using the pinned Playwright 1.64.1 Linux container. Source/unit checks also run before browser acceptance. The browser script uses the strict accessibility/paint helpers from [design-system revision 63aa695](https://github.com/pagelove/design-system/tree/63aa695a52e38243fe07cb26b48d0ee6e7f95b5a); active-link contrast and unresolved incomplete findings cannot be waived. This test-tool pin does not change the app runtime design.

For local execution, clone that exact design-system revision beside this repository, run its pinned dependency installation and Playwright browser installation, then run `node scripts/check-consumer-browser.mjs ats` here. If located elsewhere, set `DESIGN_SYSTEM_ROOT` to that checkout. The default runs all three engines; `CONSUMER_ENGINES` may select a comma-separated subset for diagnosis, but CI always runs all three. Results, original scans, measured resolutions and screenshots are saved under ignored `test-results/consumer/` (or `CONSUMER_EVIDENCE`).

The fixture binds loopback, blocks external requests and rejects writes. It verifies source hashes, six viewport widths (320/375/768/1024/1280/1768 at height 900), populated/reduced-motion accessibility and relevant keyboard/edit/recovery behaviors. Screenshots are review evidence, not automatic visual acceptance or pixel baselines. Role projection is explicitly composed from local admin HTML; this does not establish native hosted composition or permissions. These checks do not deploy the app or certify live permissions, device/assistive-technology behavior or every WCAG criterion.
