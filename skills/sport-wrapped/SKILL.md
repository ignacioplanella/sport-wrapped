---
name: sport-wrapped
description: Build a tap-through "sport wrapped" story artifact from someone's Strava year — annual training recap, wrapped deportivo, year in review of runs, rides and swims.
---

# Sport Wrapped

Turn a year of training into a tap-through story: full-screen slides, one big number each, the person's own photos behind them. Spotify Wrapped, for sport.

## Scope

Default range is the current calendar year (1 Jan → today). If they name another start — "desde que empecé con el club", "since my first marathon block" — use it, and state the range on the opening slide. Write in the language they used and the units on their Strava profile.

## 0. Check the prerequisites first

Before anything else, confirm the Strava tools (`mcp__Strava__*`) are present in the session. If they aren't, stop and say what's missing, in one short message:

- the **Strava connector**, added in Claude and authorized with their own account
- an **active Strava subscription**, which Strava's API requires

Then stop there. Don't build a wrapped out of numbers they type from memory, don't offer to estimate the year, and don't start designing the page while they go and connect it. A wrapped built on invented numbers is worse than no wrapped.

If the tools are present but a call fails on eligibility, that's the subscription and not the connection. Say so plainly instead of retrying.

## 1. Get the data before designing anything

Pull from the Strava connector: `search_activities` / `list_activities` across the range, paging back until you reach the start date.

Write every activity to a local file — `data.py` or `data.json`, one row per activity: date, sport, distance, moving time, elevation. Then aggregate with a script. Never total anything by reading tool output, and never estimate a figure in prose: every number on a slide comes from the script.

**Deduplicate.** Trainer and pool sessions routinely log twice (watch + indoor app). Two activities of the same sport starting within ~10 minutes of each other are one session: keep the one with real distance, drop the zero-distance twin.

Compute at least:

- per sport: sessions, distance, moving time, elevation gain
- totals, with total time also expressed in days ("386 horas = 16 días")
- days trained vs days in range, and the weekly average
- longest streak of consecutive days, plus the top five
- days with two sports, days with three
- a month-by-month matrix for a stacked bar chart
- a per-day intensity level (0–4 by daily moving seconds) for a calendar heatmap
- races and milestone sessions with their results

## 2. Ask for photos early

Photos are what make it theirs. Ask once for six to twelve — racing, training, the team, a podium if there is one — while the data pull runs. Build without them if none arrive; the design has to survive a photoless run. Give each photo its own slide as a full-bleed background, and don't reuse one more than twice.

## 3. Shape

Twelve to sixteen slides, one idea each. A working order:

1. Cover — their name, the range
2. The span — how many days, where it started
3. Total hours, converted to days
4. Sessions and total distance
5. The three sports side by side
6–8. One slide per sport, its own number and colour
9. Month by month — stacked bars
10. Consistency — calendar heatmap, days trained, weekly average
11. The longest streak
12. The races — dates and results as a list
13. The headline race, alone on a slide
14. The arc — first session against best session
15. Close — the totals again, a photo gallery

Two lines of prose per slide at most. The number is the content.

## 4. Page contract

Load `artifact-design` before writing. On top of it, this page is a story player, and these are the parts that break when improvised.

**Slides.**

```css
.slide{position:absolute;inset:0;display:none;flex-direction:column;
  justify-content:flex-start;            /* never center */
  overflow-y:auto;overscroll-behavior:contain;
  padding:76px max(20px,env(safe-area-inset-left,0px))
          68px max(20px,env(safe-area-inset-right,0px))}
.slide > .inner{margin-block:auto}       /* this is what centers it */
.slide.on{display:flex}
```

`justify-content:center` on a scroll container puts the top of overflowing content permanently out of reach. Centering belongs on the child, as auto margins.

**Navigation.** Tap on the right → next, left 30% → previous, horizontal swipe → either. Detect it on the stage with pointer events: `pointerdown` records x/y/time, `pointerup` classifies — under ~12px of movement and under 700ms is a tap, over 50px horizontal (and mostly horizontal) is a swipe. Do **not** lay absolutely positioned tap-zone buttons over the stage; they swallow the drag and kill scrolling on tall slides. Add arrow keys and a segmented progress bar across the top.

**History.** The artifact renders in an `about:srcdoc` iframe, where `history.replaceState` throws `SecurityError`. Wrap every history read and write in try/catch.

**Photos.** `.slide.photo` holds the image at `inset:0;z-index:0` with `object-fit:cover`, then a gradient veil at `z-index:1` beneath the text. Two strengths: the default, dark at top and bottom and clear through the middle; and a `.dim` variant dark edge to edge, for slides carrying a chart or a list. Text over an undimmed photo gets `text-shadow:0 1px 14px rgba(0,0,0,.7)`. At ≥780px switch the veil to a horizontal gradient and pin the text to one side so the photo stays visible.

Never hide photos at narrow widths. Most people open this on a phone, and a black slide where a photo should be is the worst outcome available.

`object-fit:cover` crops only on the axis that overflows — a portrait photo in a tall box crops horizontally, so `object-position` on Y does nothing. When the part to cut is the top or bottom (a leaderboard, a timestamp), crop the source file.

**Animation.** Key everything off `.slide.on` so it replays on every visit: text rising with a per-element `--d` delay, bars growing with `transform-box:fill-box;transform-origin:bottom`, big numbers counting up via `requestAnimationFrame` with an ease-out. Honour `prefers-reduced-motion`.

**One file.** Markup, styles and script in a single HTML file; photos as published supporting files.

## 5. Verify before publishing

Render every slide headlessly (Playwright is installed) at 390×844 and 1280×860 and assert per slide: no horizontal overflow, no broken image, no console error, nothing clipped at the top on the phone viewport. Fix and re-run. This gets tapped through slide by slide — one broken slide is the whole thing.

## 6. Deliver

Publish as an artifact and say in one line what it is; don't recap the slides.

If they want to send it outside their organization, build a self-contained copy as well: inline the CSS, embed the photos as base64, wrap in `<!doctype html>` with a minimal reset in place of the artifact skeleton. Embed each photo **once** — swap `src="img/x.jpg"` for `data-img="x"` and assign from a single JS map on `DOMContentLoaded`. Embedding per reference multiplies the file size.

## Facts

Every number on a slide traces to the aggregation script. Anything read off a screenshot or inferred — which session was a race, which row on a leaderboard was theirs — goes in, and then you tell them what you assumed and ask them to confirm it. Never guess quietly.
