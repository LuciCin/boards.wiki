# How the boards work

Live club boards — **Portland Hearts of Pine**, **Arsenal**, **Manchester City** — rendered as images from live data every two hours and served at **[lucicin.github.io/boards](https://lucicin.github.io/boards/)**. This page is the deep version of the README: the full pipeline, the branch model, and how to change things. For why this exists at all, see [[Kick-Off]].

## The pipeline

```
ESPN public endpoints ──► Raspberry Pi renderer ──► publisher ──► GitHub Pages
     (standings,           (Python + Pillow,        (git push       (serves the
      schedules,            every 2 h via a          to `live`)      `live` branch)
      results)              systemd timer)
```

1. **Fetch.** A Raspberry Pi pulls each club's standings, schedule, and results from ESPN's public JSON endpoints. Every fetch is cached last-good, so an API hiccup holds the previous data instead of breaking a board — and a render whose data has actually gone stale says so on the board itself rather than pretending.
2. **Render.** A Python/Pillow renderer draws every view as an image: the standings board (crest hero, last-5 form, full table), next match, recent results, a season sparkline that morphs into the table, and a combined *upcoming* list — one fixture row per club. Everything renders twice: grayscale for the e-ink device, color for this site.
3. **Publish.** A publisher script (cron, every 30 minutes) checks whether the renders are newer than its last publish. If so, it rebuilds the served branch — `main`'s site files plus the fresh images — as a single amended commit and force-pushes it using a deploy key scoped to only this repo.
4. **Serve.** GitHub Pages serves the `live` branch. The page is one static `index.html`: a hash-routed landing page of club cards, each opening that club's boards (`#hearts`, `#arsenal`, `#mancity` are deep-linkable).

## The branch model

| Branch | What it is | Who writes it |
|---|---|---|
| `main` | **Source.** The site page, README, workflows. Normal git — branch, PR, merge. | People |
| `live` | **Served.** `main`'s site files + the latest renders, exactly one commit, rebuilt and force-pushed each publish. | The Pi. Nobody edits it |
| `archive` | **History.** Weekly `snapshots/<date>/` of the board PNGs via a GitHub Action. | The Action |

Why the odd `live` branch: publishing ~1 MB of images a dozen times a day as normal commits would grow the repo by gigabytes a year for history nobody wants. A single amended commit keeps the repo permanently tiny — and the `archive` branch keeps the history that *is* wanted (see below).

## Making a change

- **Site page** (`index.html` on `main`): branch → edit → PR → merge. The publisher folds merged changes into `live` on its next cycle, so the site updates within ~30 minutes without touching an image.
- **README / workflows**: same — they live on `main`, normal flow.
- **Boards themselves** (layout, views, data): that's the renderer, which lives in a private repo along with the device firmware. Changes there deploy to the Pi and show up in the next render.
- **Never** edit `live` — the next publish erases anything put there.

## Adding a club

The renderer is team-agnostic; a club is a **team pack** — a ~6-line registry entry (league + team ids, labels, tiebreaker rule, season length). From that one entry: every view renders on the existing timer, the club joins the combined upcoming list, and the site needs only a card in `index.html`'s team registry. Manchester City took one dict entry and one site card.

Each card can carry an **animated crest** — the Hearts one is hand-built (the official crest vectorized into layers, then animated: the heart beats, rays shimmer, waves ripple, the pine sways). Clubs without one show ESPN's static art until theirs is made ([issue #2](https://github.com/LuciCin/boards/issues/2)).

## The e-ink device

The site's sibling is a battery-powered e-ink display showing the grayscale versions of the same boards. It spends almost all its time fully powered off — the screen keeps its image for free — and wakes two ways: a nudge (motion sensor) or a 2-hour RTC alarm, refreshing its data each time. It caches every screen locally, so away from its home network it shows the last-good boards instead of an error. How you hold it picks the view: flat or landscape gets the standings, flipped gets the sparkline, portrait gets the crest; swiping cycles within a shape.

## Season archive

`live` only ever shows *now* — so a season's final table would vanish at rollover. The weekly snapshot Action preserves the board PNGs on `archive` (skipping cleanly when nothing changed), and a manual run can capture the exact final day. The end goal is promoting each season's final snapshot into a permanent wrap-up page on the site — tracked in [issue #1](https://github.com/LuciCin/boards/issues/1).

---

*Unofficial, non-commercial fan project. Not affiliated with the clubs, the leagues, or ESPN; crest artwork belongs to the clubs.*
