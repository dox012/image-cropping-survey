# Contributing

Thanks for helping improve this image‑cropping survey! Contributions of new papers, corrections, and deep‑read pages are all welcome.

## Ways to contribute

1. **Add a paper** to the right route table in `README.md` (Traditional / Evaluation / Regression / Iterative). Keep entries sorted by year. Include: year, title, venue, and a link to a deep‑read page if you write one.
2. **Add a deep‑read page** under `docs/` following the existing single‑paper template (`docs/a2rl.html` is a good reference). Each page covers: meta, motivation, method, results, limitations, significance.
3. **Fix an error** — open a PR with the source (paper page/PDF) that supports the correction.
4. **Improve the overview/timeline** in `docs/index.html`.

## Honesty conventions (important)

This repo's value is in **verified** detail. Please:

- **Cite the paper's own full text** for any number you add. If you could only access the abstract/secondary sources, **mark the value as `unverified`** (see `docs/rl-comprehensive.html` and `docs/reg-deepreg.html` for the convention).
- **Do not invent numbers, formulas, or DOIs.** Omit rather than guess.
- **Flag cross‑paper differences** (e.g., FPS measured on different hardware) instead of silently picking one.
- Use the paper's **actual title** (e.g., CACNet's paper is *"Composing Photos Like a Photographer"*; CACNet is the network name).

## Style

- Deep‑read pages: keep the existing dark theme and section structure; one route = one accent color.
- Filenames: `<route>-<shortname>.html` (e.g., `eval-gaic.html`, `reg-cacnet.html`).
- Cross‑links between pages are relative (all pages live in `docs/`).
- Keep language consistent within a page (these pages are primarily Simplified Chinese).

## PR checklist

- [ ] New/changed numbers are backed by a cited source (or marked unverified).
- [ ] Internal links resolve (all targets exist in `docs/`).
- [ ] README route table updated if a paper was added.
- [ ] No copyrighted PDFs committed (link to the source instead).
