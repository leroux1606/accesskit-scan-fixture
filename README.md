# AccessKit scan fixture

A test fixture, not a real website. It is the target of AccessKit's end-to-end scanner check (register item K10):
pages with deliberate, documented accessibility defects (`defects.html`, and `rtl-defects.html`: right-to-left
Arabic content with a Hebrew section), pages with none (`index.html`, `clean.html`, `rtl-clean.html`), and
`ground-truth.json`, the list of every finding the scanner must report.

- Static files only: no personal data, no secrets, no tracking, no scripts.
- `.well-known/accesskit-verify.txt` holds the ownership token of the current test run; the check rewrites it.
- Every page carries `noindex, nofollow`. `robots.txt` disallows everything, but on a GitHub Pages project site
  crawlers read robots.txt only from the host root (`leroux1606.github.io/robots.txt`), so the meta tag is what
  keeps the pages out of search engines.

Do not fix the defects in `defects.html` and `rtl-defects.html`: they are the test.

`large/` is a website of its own with 1,000 generated pages, to measure how long a large scan takes and what it costs (register
item N161). No page above links to it. Two pictures on each page have no text alternative, on purpose.
