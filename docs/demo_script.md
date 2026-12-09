# 15-minute briefing and demo script

Deck: `deck/Weather_Ready_Divvy_Final.pptx` (speaker notes on every slide). The talk runs about 13.5 minutes: slides 1–9 first, then both live demos in one block, then back to slide 10. That keeps it to three switches (deck → Tableau → Streamlit → deck). The speaker notes on slides 7 and 8 still describe the demos; run them after slide 9 instead.

Before you start, open both apps on the presenting laptop:

- Tableau: open `tableau/divvy_weather.twbx`, go to the "System A · Where" dashboard and switch to presentation mode (the page buttons only work there; in edit mode, Option-click them).
- Streamlit: `pip install -r requirements.txt` once, then `streamlit run app/app.py` and leave the terminal open. The app opens at http://localhost:8501.

Keep backup screenshots in the appendix in case a demo fails.

| Time | Speaker | Slide | Point to land |
|---|---|---|---|
| 0:00 | Lin | 1 Title | Hook: same bikes, two kinds of demand. Members ride in any weather; casual riders only when it's warm and dry. |
| 0:45 | Lin | 2 Decision, KPIs | The decision is when and where to add bikes, trucks and staff. Five KPIs; both hypotheses supported. |
| 1:45 | Lin | 3 Provenance | Landmines: station IDs re-keyed in Jun 2025, the mislabelled 202601 file, Sep 2024 scooters, 19.6% dockless. |
| 2:45 | Lin | 4 Hygiene | One command rebuilds everything. 12.53M → 12.07M rows; 99.6% of station trips matched to a dock. |
| 3:30 | Jack | 5 Signals | Two charts, two numbers: +64% vs +33% per +10°F; rain hits casual riders harder at every temperature. |
| 4:30 | Jack | 6 Stack | Why this stack: reproducible, right-sized, two tools for two jobs. |
| 5:15 | Jack | 7 Monitor | System A: weekday mornings fill the Loop; warm weekends move the pile-ups to the lakefront. |
| 6:00 | Wesley | 8 Engine | System B: forecast daily rides from the weather. H1: 14.0% vs 21.9% error. |
| 7:00 | Yingqi | 9 Value | Pays back if the pilot adds about 3,800 casual rides (+5.4%) on warm weekends, measured against control stations. Close with "Now let's see this live." |
| 8:00 | Yingqi | Tableau demo | **System A, 2 min**, see below. |
| 10:00 | TBD | Streamlit demo | **System B, 2 min**, see below. |
| 12:00 | TBD | 10 Gate | The ask: a May–Sep 2027 pilot at 20 lakefront stations, about $19k of truck time. Then stop and take questions. |

## Tableau demo (System A, 2 min)

The workbook has two dashboards. "System A · Where" has the shared filters (start and end date, rider type, temperature band, rain or dry), the KPI strip and the net-flow map. "System A · Why" has the Brief 1 weather fingerprint and the Brief 3 forecast check. The shared filters drive the KPIs and both Why charts. The map has its own controls (hour, day type, weather, view).

1. **KPI strip** (Where page, no filters, Jun–Sep 2026). Read it left to right, each against last year: about 26,100 rides a day (+11%); casual riders +64% vs members +33% per +10°F; forecast error 14.0% vs 21.9% for copying last year; a typical dock at 0.55 rides per day, the busiest at 8.4; dockless share 20.5% (−0.6 pts).
2. **Filters.** Set Rider type to Casual and Rain or dry to Rain: KPI 1 drops sharply. Set both back to All.
3. **Map.** Set Weekdays, All days and "Bikes gained since 4 am", then drag the hour from 6 am to 10 am. The Loop turns teal (+289 bikes across its docks), while West Town and Lincoln Park turn brown.
4. Switch to Warm days at 10 am. The Loop gains 375 bikes, 3x a cold weekday (118), so even the commuter tide follows the weather.
5. Switch to Weekends, Warm days, 2 pm. The teal moves to the beaches and Wrigley Field. The Lake Shore Dr & North Blvd dock gains 37 bikes a day (64% casual), about as many as Franklin & Monroe on a weekday morning (39, 17% casual). That's where the pilot goes.
6. **Why page.** Click "Why page →". Change one shared filter (e.g. Temp band 80F+) to show that both charts follow it. Point out the caveats in the footnote: KPIs 2 and 4 cover the full period and ignore the filters, and capacity is today's snapshot.

## Streamlit demo (System B, 2 min)

1. Defaults: Saturday, Jun 12, 2027 at 72°F and dry. Read the casual, member and total forecast. The "vs same day last year" change is negative because that day (Jun 13, 2026) was an unusually busy Saturday (37,185 rides), so lead with the forecast itself.
2. Slide the temperature from 60 to 85°F. Casual rides swing far more than member rides (Weather response tab).
3. Add 0.5 in of rain. Casual rides drop the most.
4. Open the "Where to stage bikes" tab to see expected starts per dock at the top stations.
5. Open the "Forecast accuracy" tab: 122 unseen days, error 14.0% vs 21.9%.

## Likely questions

- **Why not a more complex model?** LightGBM scored the same (14.0%) and can't be explained to operations (appendix A).
- **How do you know riders were lost at empty docks?** We don't, because public data can't show them. That's why the pilot logs dock status first (appendix B).
- **The test used actual weather, but you'd only have a forecast?** Re-scored with forecast-like error (±3°F, 15% wrong rain calls): 17.3%, still below 21.9% (appendix A).
- **It barely pays?** About $19k buys a measured answer before any system-wide spend; the upside case is +$40k, and trucks freed on cold days aren't counted yet.
- **Why do the maps ignore Divvy's own rebalancing trucks?** Public trip data doesn't include them. The map shows the pile-ups riders create, which is the work the trucks have to undo.
- **Capacity changes over time?** Yes. Capacity is a dated snapshot, and the pipeline can refresh it (`python pipeline/pipeline.py fetch_gbfs`).
