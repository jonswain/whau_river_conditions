# Whau River Conditions

One page for rowing on the Whau River from West End Rowing Club: tide, wind, weather (rain, UV)
and light (including moon and cloud before dawn or after dusk), now or at any time up to about two weeks ahead. It's published on the blog at
`/visualisations/whau-conditions/`.

| Source | What it gives | How it's loaded |
|---|---|---|
| LINZ Auckland standard-port tide tables | High and low water times and heights | Built into the page (`data/tides.json`) |
| Open-Meteo | Hourly wind, gusts, rain, cloud cover, UV index, temperature | Fetched by the browser |
| Calculated here | First light, sunrise, sunset, last light; moon phase, illumination and altitude | In the page |

## Layout

```
data/linz/Auckland YYYY.csv   LINZ tide CSVs (add next year's each year)
data/tides.json               built by scripts/build_tides.py
src/template.html             the page
scripts/build.py              template + data → standalone page
scripts/standalone.py         blog wrapper (same as the rowing projects)
```

## Commands

```bash
python scripts/build_tides.py            # after adding a new LINZ CSV
python scripts/build.py                  # build/index.html for local preview
python scripts/build.py --standalone ../jonswain.github.io/visualisations/whau-conditions/index.html
python scripts/build.py --embed build/whau-river-conditions.html   # plain single file to share
```

Only the Python standard library is needed (3.9+).

## Tuning

- **Settings panel on the page** (saved per browser): the tide time offset from Auckland.
- **`CFG` at the top of the script in `src/template.html`:** the default offset, the S-bend rule
  (`sBendHours`, above the S-bend only within 2 h of high water), the wind and gust thresholds
  (km/h), and the river's downstream bearing.
- **`CFG.harbour`:** the harbour badge. Wind speed is scaled by how exposed each direction is
  (N–E has a long fetch, ×1.3; SE–WNW is over land, ×0.7), then graded: good below 8 km/h with
  gusts below 18 km/h, marginal below 14/28 km/h. Wind against the harbour's tide drops it a
  grade. `ebbTo` is the rough direction the ebb runs at the Whau mouth.
- **Badge order:** Tide, Wind, Weather, then Light, Wind v tide (Whau), Harbour (`ORDER` in `update()`).
- **`CFG.sessionHours` and `CFG.weather`:** the Weather badge looks at the 2 h from the chosen time.
  Amber for 1 mm+ of rain or UV 8+ (very high); red for 8 mm+ or thunderstorms.
- **`CFG.night`:** the Light badge when it's dark. Moonlight = illuminated fraction × moon height
  (full at 20°+, none below the horizon) × clear sky (overcast removes 85%). At 0.35 or more it's
  "Dark, moonlit" (amber), otherwise "Dark" (red). Lights are needed either way.
- **`CFG.windTide`:** the Whau wind-against-tide badge. It counts when the wind is at least
  10 km/h, the tide is changing at least 0.2 m/h, and the wind is within ±50° of directly
  opposing the current.

## Notes

- **Whau Stream badge removed (Nov 2026).** It called the stream from rain in the previous 6 h
  (calibrated against the Auckland Council gauge at Blockhouse Bay Road), but the gauge is too far
  upstream of the club to say much about the river we row on. See git history to restore it.
- LINZ tide CSVs: `https://static.charts.linz.govt.nz/tide-tables/maj-ports/csv/Auckland%20YYYY.csv`.
  The current data runs to the end of 2027, and the page says so when a date has no predictions.
