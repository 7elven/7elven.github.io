# Repository guidance

## Keep intact

Keep the site static and preserve the address-search demo under `js/fullTextSearchAddress/`. Distinguish authored code from bundled Fuse and minified assets; avoid editing generated files by hand.

## Verify changes

Serve the checkout locally (for example with `python3 -m http.server`) and verify the changed page in a browser. For search changes check a known match and a no-result query against the bundled data. Do not publish to Pages as a test.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
