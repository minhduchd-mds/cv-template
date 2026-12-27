# CV Studio · Project 2027 showcase

## Product intent

One structured profile feeds multiple A4 resume directions and a portfolio web presentation. Separate Interview Studio helps rehearse and defend CV claims against a job description. The product is local-first; it does not require an account.

## Evidence map

| Surface | Repository evidence | Showcase treatment |
| --- | --- | --- |
| Landing | [RootApp.vue](src/RootApp.vue) | Explain one profile and multiple outputs |
| CV builder | [App.vue](src/App.vue) · [open builder](https://minhduchd-mds.github.io/cv-template/#studio) | Editing, preview, A4 and print |
| Portfolio identities | [route definitions](src/RootApp.vue) | Apple Editorial, Bento, Engineer, Case Study, Executive |
| Interview Studio | [route definitions](src/RootApp.vue) · [open workspace](https://minhduchd-mds.github.io/cv-template/#interview-studio) | CV/JD context and sourced practice |
| Local data | [security policy](SECURITY.md) | Browser localStorage, no encryption-at-rest claim |
| Quality gates | [CI](.github/workflows/ci.yml) · [Pages deploy](.github/workflows/deploy-pages.yml) | Layout, security, unit, E2E, bundle, Lighthouse and deployment checks defined; link only verified run outcomes |

## Visual direction (proposed, not implemented in this repository)

Use OMUI Cloud Blue for the showcase shell: white editorial canvas, cool neutral cards, selective glass chrome, subtle depth, blue accent, bespoke thin-line icons. Use the actual CV itself as the hero rather than a stock laptop image or fabricated metric. Match an Apple-inspired product page's hierarchy and whitespace without implying an Apple affiliation or reproducing its assets. Keep small labels and body copy readable. Use 44px minimum practical touch targets, visible focus states and reduced-motion fallback.

## Visual evidence capture plan

1. Use the documented canonical [demo](https://minhduchd-mds.github.io/cv-template/) or run `npm ci && npm run dev`.
2. Capture landing, `#studio`, a portfolio identity and `#interview-studio` at consistent viewport sizes using the existing fictional Alex Chen sample. Clearly label fictional metrics.
3. Capture A4 print preview and test narrow viewport navigation. Record capture date, commit, route and viewport. Do not use a real user's resume or interview content without permission.
4. Render screenshot assets without fake chrome or fabricated product metrics. The repository's sample SVG artwork is illustrative, not UI capture evidence. No new screenshots or tests are claimed by this documentation update.
5. Link [showcase](https://minhduchd-mds.github.io/cv-studio/), [demo](https://minhduchd-mds.github.io/cv-template/) and [repository](https://github.com/minhduchd-mds/cv-template) distinctly.
