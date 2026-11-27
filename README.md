# blue-red-and-purple-website

A one-page agency site that ships four complete design systems behind a single wheel.

**Reviewed 2026-11-27** · 2026-07-11 → 2026-08-20 · 63 commits

- **What it is** — Astro + Lit one-pager with essential, brutal, clay, and generative modes plus a full-screen project index
- **Focus** — Proving one content structure can wear four visual identities without forking the page
- **Learning outcome** — Switch modes live and read every element's rendering rule from a layer truth table
- **Innovation** — `page = mode(content)`: pinned chrome stays above the transform while themed layers re-skin; light and dark stay orthogonal to mode
- **Build** — 40 days, 63 commits

## Screenshots / evidence

![Mode-wheel reference](openspec/changes/archive/2026-07-18-add-mode-wheel-one-pager/refs/SCR-20260715-pmhp.png)

Captured reference for the mode-wheel project index.

## Run

```bash
pnpm install
pnpm dev
pnpm check
pnpm test
```

## Details

- The original note read: "I guess we're doing Astro + Lit by default"
