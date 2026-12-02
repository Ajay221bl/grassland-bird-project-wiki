# Grassland Bird Richness Wiki

A first-principles study wiki for the BIOL580V Ecological Modeling project *Bird Species Richness in Fragmented Arkansas Grasslands*, published with [Quartz v4](https://quartz.jzhao.xyz) at
https://ajay221bl.github.io/grassland-bird-project-wiki/

- `content/` holds the notes: atomic notes (one idea each), molecular insight notes, maps of content, a learning path, the presentation Q&A, the two R scripts and the R figures.
- Project numbers come from the audited Final Draft and the final R scripts (with the HO55 fix).
- Every push to `main` rebuilds and redeploys the site (`.github/workflows/deploy.yml`). In the repo settings, Pages must use **GitHub Actions** as its source.

To preview locally: `npm ci && npx quartz build --serve`.
