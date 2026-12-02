# Sport Wrapped

A skill for Claude that turns your year on Strava into a tap-through story — full-screen slides, one big number each, your own photos behind them. Spotify Wrapped, for sport.

Ask for it in plain language:

> hazme un sport wrapped de este año

> make me a sport wrapped

Claude pulls your activities from Strava, aggregates them with a script so the numbers are counted rather than estimated, asks you for a handful of photos, and publishes the result as an artifact you can tap through on your phone and share with a link.

## What it makes

Twelve to sixteen slides: total hours converted into days, sessions and distance per sport, a month-by-month bar chart, a calendar heatmap of every day you trained, your longest streak, your races with their results, and the arc from your first session of the year to your best one.

## What you need

- **The Strava connector**, added in Claude and authorized with your own account. The skill reads nobody's data but yours.
- **An active Strava subscription** — their API requires one.
- Optionally, six to twelve photos of yourself racing or training. It works without them.

## Install

In Claude: Customize → Plugins → add this repository as a marketplace, then install `sport-wrapped`.

In Claude Code:

```
claude plugin marketplace add ignacioplanella/sport-wrapped
claude plugin install sport-wrapped@planella-plugins
```

## Status

Early. It has produced exactly one wrapped so far, and it was mine — three sports, thirteen months, metric, in Spanish. If it does something dumb with your year (a sport it skips, the wrong units, a slide that breaks on your phone), open an issue and describe what your year looked like.

## License

MIT
