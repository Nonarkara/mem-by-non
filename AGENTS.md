# MEM maintenance

Read `STYLE.md` before UI work. Preserve this map, authored panels, sponsor credits and reference distinctions. Follow https://github.com/Nonarkara/Non-Slop : protect deliberate choices, subtract generic defaults, test actual rendered breakpoints and obtain an independent review.

Never put keys in source. Never ship key-required tile images just because the tile endpoint returned 200. Keep all instruments reachable through the tabs and Layers disclosure. Deploy this repository only to MEM, not a v3 dashboard slot. Done means attributed commit, push, correct deployment and live browser verification.

<!-- non-slop:start -->
## Design quality: Non-Slop
Before any UI, page, dashboard, deck or visual work, read `.non-slop/AGENTS.md` and follow it.
`STYLE.md` lists this repo's deliberate choices: it wins over every generic rule, and nothing listed there is stripped.
Check with `node .non-slop/bin/non-slop.mjs scan .` (and `render <url>` when Playwright is installed). A different agent or person reviews; never self-review.
<!-- non-slop:end -->
