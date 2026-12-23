# Dashboard Royale: Luck, Location, or a Leak?

**TAMU Datathon 2026 · Team 116** · Open `index.html` in a browser to see the dashboard.

Management at The Gilded Ace, a fictional 300-machine casino, planned to replace the ten machines that earned the least from January to June 2025. We tested whether those machines were actually the problem, and recommended how to spend a $100,000 budget for July.

## What we found

- **The bottom ten are not weak machines.** Seven sit in the low-traffic Back Forty zone and three were on the floor for only part of the six months. Location and game explain about 96% of the differences between machines; the machine itself explains about 1%.
- **Luck is not the story at floor level.** The floor kept 9.5% of coin-in against a designed 9.46%. At machine level, one machine (M-1158) kept 3% against a designed 10% (z = -4.6), which makes it an inspection lead.
- **Location moves play.** Back Forty seats are empty 35% more often than the floor average, and a machine moved to the main entrance doubled its play (+106%).
- **Downtime is small.** About $90K of expected win, under 0.4% of the total.
- **Losses are concentrated.** The top 10% of losing card players account for about 53% of losses.

## Forecast

Gradient boosting on bank, game, weekday and event type, trained January to May and tested on June, missed daily floor coin-in by $42.1K on average (MAE), against $46.3K for a weekday × event baseline (9% better). Refit on all six months with the promotion added, it forecasts July coin-in at $39.9M.

## Recommendation

Spend $19,800 and keep $80,200.

| Action | Cost | July benefit (conservative / central / optimistic) | How to measure |
|---|---|---|---|
| Inspect M-1158 | $1,200 | $0 / $2.9K / $5.8K | July hold vs designed 10% |
| Move 2 Back Forty machines to Center Pit | $3,600 | $6.7K / $13.5K / $16.2K | Coin-in per hour before vs after |
| Promo weekend (Jul 18-20) | $15,000 | $34.6K / $60.6K / $86.5K | Coin-in above the no-promo P90 |

## Repository layout

```
index.html                         the dashboard (open it in a browser)
assets/                            style.css and layout.css for the dashboard
charts/                            interactive Plotly charts; 26 are shown in the dashboard, the rest are extra analysis
notebooks/
  01_floor_analysis.ipynb          floor, demand, downtime, player and comp analysis; writes the charts
  02_ml_forecast.ipynb             models trained Jan-May, tested on June; July forecast
  earlier_versions/                drafts kept for reference
scripts/make_charts.py             chart template (edit its CONFIG block before running)
scripts/explore_data.py            first look at every table (row counts and columns)
docs/summary.pdf                   400-word write-up of the results
```

## Run it

```bash
pip install -r requirements.txt
```

The competition data is not included. Download it from the organizers' repository, [tamu-datathon-org/dashboard-royale](https://github.com/tamu-datathon-org/dashboard-royale), and put it in `data/` at the repo root (`data/1_prepared_views/`, `data/2_machine_decision/`, ...), as their guide describes. Then run the notebooks in order; both find the repo root themselves and write charts to `charts/`.

## License

MIT for our code and write-up. The competition data belongs to the organizers and its source publishers.
