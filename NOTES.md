# The Divergence — build notes

Decisions made while building, and what's worth iterating on later.

## What's in the repo

| File | What it is |
|---|---|
| `data.js` | The full simulation: 8 branches × 9 timepoints = 72 written cells, plus branch/timepoint metadata. Plain `const SIMULATION`, loadable with a `<script src>` — no build step. |
| `index.html` | The interactive dashboard. Opens directly in any browser from disk (`file://` works). |
| `the-divergence-standalone.html` | Single-file version with the data inlined — send this one file to anyone. |
| `NOTES.md` | This file. |

## Decisions and why

1. **Eighth branch added.** Took the suggested `didyou_never_takes_off` ("The Ghost"). It's arguably the most probable real-world outcome, and it gives the whole exercise its grounding — the millennium cell ends the dashboard's argument.
2. **No CDN dependencies.** The spec suggested React + Tailwind + Recharts via CDN, but that breaks offline and breaks in sandboxed viewers. Everything is vanilla JS + hand-rolled SVG. Same features, zero network requests, works from a double-click.
3. **Log-scaled time is the signature element.** The 5→1000-year timepoints sit on a log axis in both the scrubber and the divergence chart. The far future compresses visually the way it compresses in the data; the hinge decades (2031–2076) get the room. This is also why the timeline labels stagger — the right end is deliberately dense.
4. **Colorblind-validated palette.** The 8 branch colors were run through a CVD/contrast validator on the near-black surface in their display adjacency order; the assignment (orange = the corporate Capture, poison-violet = the Dark Mirror, red = the Race, green = Restraint, ochre = the faded Ghost) was chosen from the orderings that pass all checks. Don't reshuffle colors without re-validating.
5. **Committed single-theme dark.** A civilizational archive at near-black, per the design brief. Serif carries the chronicle voice (narratives, headlines), monospace carries the instrument chrome (years, metrics, labels).
6. **Not a morality play.** Every good branch carries a named cost (the Commons: total legibility; Restraint: 140 million lives of waiting), every bad branch carries grace (the Dark Mirror invents provenance; the Capture's stewards open the vault). The baseline and the Ghost end *fine* — benevolent estrangement, not apocalypse — because "fine, but less than it could have been" is the more honest fear.
7. **Shared fictional universe.** The same labs (Helion, Qingyun, Tessellate, Norne, Sable, Meridian) and the same calibration events (the Jakarta Incident, the Compute Curtain) recur across branches so the divergence reads as one world forked, not eight unrelated stories.
8. **Metrics are narrative instruments, not predictions.** Stated in the footer. Trajectories were designed for cross-branch comparability: e.g. every branch's `existential_risk` peaks at its own hinge (the Strait Incident spikes the Concert to 84 in 2046; Restraint never exceeds 38).
9. **State in the URL hash.** `#b=<branch>&t=<offset>&m=<metric>&vs=<branch>` — any view is shareable/bookmarkable.
10. **Accessibility**: keyboard navigation (arrows for time, `[` `]` for branches), a data-table view under the chart, legend + direct labels so identity never rides on color alone, `prefers-reduced-motion` respected, focus states visible.

## Worth iterating later

- A "run variance" layer: 3–5 stochastic runs per branch with divergent cells, as originally discussed — the current data is one authored run per branch.
- A per-branch "what would falsify this" note, to keep the simulation honest as a thinking tool.
- Small-multiples view (all four metrics at once for one branch).
- An intro scroll sequence that walks fire → electricity → internet → AI before landing on 2026, for first-time viewers.
