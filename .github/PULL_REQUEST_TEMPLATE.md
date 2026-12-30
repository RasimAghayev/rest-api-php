## What & why
<!-- One paragraph. Link the decision/ADR if any. -->

Closes #<!-- issue number (GR-07: required) -->

## Flow check (GR-06)
- [ ] `<type>/<issue>-<slug>` → `test`  ·  or `test` → `preview`  ·  or `preview` → `main`  ·  or bot → `preview`

## Evidence (GR-11)
- Tests: <!-- e.g. unit 142 ✓, feature 38 ✓, e2e 12 ✓ -->
- Static analysis / lint: <!-- level + result -->
- CI run: <!-- link -->

## Checklist
- [ ] Ran everything in Docker (GR-03)
- [ ] Tests added/updated; a bug fix starts with a failing test
- [ ] No secrets, no lowered gates, no skipped tests (GR-08, GR-10)
- [ ] Docs / ADR / CHANGELOG updated where behaviour changed
- [ ] Security impact considered (auth, input, queries, deps, CI permissions)
