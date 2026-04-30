# assets

Orphan branch holding screenshots and other binary assets used in PR
descriptions and issue comments. Kept off `master` so cloning master stays
lightweight.

## Files

- `docs-screenshots/issue-716-before.png` — `https://repronim.org/neurodocker`
  (no trailing slash) before the fix in #716. Page renders unstyled because
  relative `_static/...` URLs resolve against the domain root.
- `docs-screenshots/issue-716-after.png` — same URL after the
  `<base href="/neurodocker/">` index-only fix is applied. Page renders with
  full styling.
