# Zensical Migration TODO

Added during the MkDocs → Zensical migration. Pre-existing content gaps found
while auditing `image:` frontmatter (not introduced by the migration, not
fabricated). Excluded from the build via `exclude_docs: **/TODO.md`.

## Missing image files (3)

These pages have `image:` frontmatter pointing at a file that does not exist
on disk. Social preview tags (`og:image`/`twitter:image`) will point at a
broken URL until the real image is generated:

- `docs/sims/index.md` → `sims/index-screen-image.png` (same recurring gap
  pattern seen fleet-wide: a MicroSim listing page's cover screenshot was
  never captured).
- `docs/stories/hedy-lamarr/index.md` → `stories/hedy-lamarr/cover.png`
- `docs/stories/maurice-hilleman/index.md` → `stories/maurice-hilleman/cover.png`

These two stories are already called out by name in
`docs/stories/TODO.md` as having zero of their 13 images generated (the
author hit the Gemini API's $10/month spending cap on 2026-04-05, with 91
images remaining across 8 stories at the time). This is just confirming the
cover image specifically is part of that same, already-tracked gap. Note
that `docs/stories/TODO.md`'s list is itself stale on at least one entry:
it also names Hannah Arendt as 0/13, but `docs/stories/hannah-arendt/`
already has all 13 PNGs on disk (cover + 12 panels) — not re-verified for
the other 6 "needing images" stories beyond confirming their `image:`
frontmatter resolves.
