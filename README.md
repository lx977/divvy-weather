# Weather-Ready Divvy

Final project for Data Visualization Strategies & Techniques: Divvy bike-share demand and Chicago weather. See `PLAN.md` for scope, roles and timeline.

## What's here

| Folder | Contents |
|---|---|
| `data/exports/` | Hand-off tables (CSV) for Tableau |
| `data/processed/` | The same tables as parquet for Streamlit, plus `daily_rides` (day × rider type × bike type) |
| `data/raw/` | Dated GBFS station snapshot (`gbfs_station_information_2026-11-26.json`) and Chicago community-area boundaries (GeoJSON). Raw trip and weather files stay outside git, see below |
| `pipeline/` | `pipeline.py` (ingest, clean, join, KPI tables), `lineage.py` (OpenLineage events, `lineage_events.jsonl`), `tests/` (format adapter test) |
| `notebooks/` | EDA notebook and its charts |
| `deck/` | Final deck `Weather_Ready_Divvy_Final.pptx` (rebuild: `python deck/deck_data.py && node deck/build_deck.js`; every number comes from `deck_data.json`), plus the Week 4 scope deck. **Rule:** don't edit the .pptx by hand. Teammates save their visuals as `deck/visuals/brief1.png`, `brief2.png`, `brief3.png` and the build places them on slides 8, 7 and 9. Hand edits are allowed only after the final freeze, by one person (Teammate C) |
| `docs/` | `viz_briefs.md` (one open-ended visualization brief per teammate), `demo_script.md` (15-minute run of show) |
| `model/` | `forecast.py`: daily demand regression, same-day-last-year baseline, holdout test; `metrics.json` (holdout MAPE) and `forecast_holdout.csv` (per-day results) |
| `app/` | Streamlit app (System B): `streamlit run app/app.py` |
| `config.yaml`, `dvc.yaml` | Study window, cleaning rules, paths; pipeline stages for `dvc repro` |

## Hand-off tables

The apps read these small aggregated tables only; none of them touch the 12M trips. Columns from the starter tables keep their names; new columns are appended.

| Table | One row per | Columns |
|---|---|---|
| `daily_rides_weather` | day (760) | `date`, `casual_rides`, `member_rides`, `total_rides`, `avg_min`, Midway weather (`tmax_f`, `tmin_f`, `tavg_f`, `precip_in`, `snow_in`, `snow_depth_in`, `wind_mph`, weather-type flags), `rain_day`, `snow_on_ground`, `temp_band`, `weekday`, `is_weekend`, `month`, **`is_holiday`, `holiday_name`, `dockless_rides`, `dockless_share`** |
| `hourly_rides` | weekday × hour × rider type | `weekday`, `hour`, `member_casual`, `rides` |
| `station_rides` | station × rider type | `start_station_name`, `member_casual`, `rides` (starts), **`station_id`, `short_name`, `lat`, `lng`, `capacity`, `is_public_rack`, `end_rides`, `active_days`, `rides_per_dock_per_day`, `match_method`, `community_area`** |
| `station_condition_rides` (new, Brief 2) | docked station × `day_type` × `temp_band` × `rain_day` × `time_band` | `station_id`, `start_station_name`, `community_area`, `lat`, `lng`, `capacity`, `day_type` (Weekday / Weekend / Holiday), `temp_band`, `rain_day`, `time_band` (All day, Morning peak (6-10), Midday (10-16), Evening peak (16-20), Night (20-6)), `n_days`, `casual_starts`, `casual_ends`, `member_starts`, `member_ends`, `rides`, `rides_per_dock_per_day` |
| `area_hourly` (new, Brief 2) | community area × `day_type` × `weather` × hour | `community_area`, `day_type` (Weekday / Weekend), `weather` (Warm / Cold / All), `hour` (0–23), `hour_from_4am` (0 = 4 am, for sorting), `hour_label`, `n_days`, `docks`, `arrivals`, `departures` (totals over the days), `arrivals_per_dock`, `departures_per_dock`, `net_per_dock`, `since_4am_per_dock` (per dock per average day) |
| `netflow_bands.geojson` (new, Brief 2) | map shape: band × hour × `day_type` × `weather` × `view` | properties `day_type`, `weather`, `view` (`since_4am` / `this_hour`), `hour`, `hour_from_4am`, `hour_label`, `band` (0–6), `band_label` (Draining fast … Filling fast), `band_min`, `band_max` |
| `trip_quality` | raw file | `month`, `inner_file`, `rows_raw`, `duplicates`, `too_short`, `too_long_or_negative`, `label_matches_data`, `missing_start_station`, `rows_clean`, **`scooters_dropped`** |
| `area_rides` (new) | community area × rider type | `community_area` (77 areas + "Outside Chicago"), `member_casual`, `rides`, `station_rides`, `dockless_rides` |
| `area_daily_rides` (new, Brief 2) | day × community area × rider type | `date`, `community_area`, `member_casual`, `rides`, `station_rides`, `dockless_rides` (same meaning as `area_rides`, per day), `dock_starts`, `dock_ends` (rides starting / ending at docked stations in the area), `docks` (dock capacity of the area's docked stations), `rides_per_dock_per_day` |
| `weather_sensitivity` (new, KPI 2) | rider type (casual, member, total) | `pct_per_10f`, `pct_rain_day`, `pct_weekend`, `pct_holiday`, `pct_per_year_trend`, `r2`, `n_days` |
| `station_match` (new) | trip station (ID + name) | raw ID, name, trips, first/last date, median coordinates, matched GBFS station, `match_method`, `match_dist_m` |

Definitions:

- `rides_per_dock_per_day` (KPI 4) = (start + end rides) ÷ `capacity` ÷ `active_days`. `active_days` counts the days from the station's first ride to its last in the window. The value is per rider-type row, so add the two rows to get the station total. It is empty for public racks and unmatched stations.
- `weather_sensitivity` (KPI 2): OLS of log daily rides on `tavg_f`, `rain_day`, `is_weekend`, `is_holiday` and a linear trend, fitted separately per rider type. `pct_per_10f` = exp(10 × coefficient) − 1, so it's the % change in rides for +10°F at the same rain, weekday type and holiday status. It's one average slope; the real curve flattens above 80°F.
- `dockless_share` (KPI 5) = rides with no start station ÷ all rides, per day.
- `community_area`: station rides use the station's location. Dockless rides use their start coordinates, which Divvy rounds to 0.01° (about 1 km), so dockless rides near a boundary can land in the neighbouring area. Rides outside the 77 areas (mostly Evanston) are "Outside Chicago". Boundaries: City of Chicago "Boundaries - Community Areas" (`data/raw/Boundaries_Community_Areas.geojson`, committed so Tableau can draw the polygons).
- `area_daily_rides`: the per-day version of `area_rides`, so Tableau can join it to `daily_rides_weather` on `date` and filter maps by weather, weekday type or date. Every day × area × rider type is present (a day with no rides is 0, not missing), so averages over days are correct. `rides_per_dock_per_day` = (`dock_starts` + `dock_ends`) ÷ `docks` for that day and rider type; add the two rider-type rows for the area total. `docks` sums the 2026-11-26 snapshot capacity of the docked stations in the area that have rides in the window, so it is the same on every day (stations that opened or closed during the window still count every day). It is empty for areas with no docked station. Public racks count in `station_rides` but not in `dock_starts`, `dock_ends` or `docks`.
- `station_condition_rides`: starts and ends at each of the 1,168 docked stations, split by weather, day type and time of day, so the station map can be filtered by them. `n_days` is the number of days of that condition between the station's first and last ride (summed over conditions it equals `active_days` in `station_rides`), and `rides_per_dock_per_day` = `rides` ÷ `capacity` ÷ `n_days`. Starts use the start hour; ends use start time + duration, and are counted on the ride's start date. `day_type`: a holiday on a weekend counts as Weekend. Every station × condition × time band is present (0 when there were no rides). "All day" is the sum of the four bands, so pick **one** `time_band` at a time; across conditions, compute pressure as `SUM(rides) / SUM(capacity × n_days)` (not an average of the row values). Some conditions are rare (e.g. 10 weekend days at 80°F+), so values for small stations in rare conditions are noisy.
- `area_hourly` and `netflow_bands.geojson` (the Brief 2 net-flow map): arrivals at docked stations are timed at start + duration, departures at the start hour, both counted on the ride's start date. `day_type`: Weekday or Weekend (a holiday on a weekend counts as Weekend; weekday holidays are left out). `weather`: Warm (daily mean 65°F+), Cold (below 32°F) or All days (all three seasons), so pick **one** value. "Since 4 am" adds up arrivals minus departures from 4 am, because the day starts then. `area_hourly` gives exact counts per community area (it matches `station_condition_rides`). For the map, each dock's net flow is blended over about 300 m (Gaussian weights, σ = 0.3 km) on an 80 m grid covering the city, divided by the blended dock count, and cut into 7 steps. The step edges are 1/7, 3/7 and 5/7 of the 97th percentile in the busiest hour, for each view: ±0.014 / 0.041 / 0.069 bikes per dock per hour (`this_hour`) and ±0.042 / 0.126 / 0.211 bikes per dock since 4 am (`since_4am`). The middle "Balanced" step is left out of the file, so in Tableau it shows the basemap, as do places with no docks nearby. Blending evens out single-dock extremes. Rider trips only: Divvy's own rebalancing trucks are not in the data.
- `is_holiday`: US federal holidays from the `holidays` package, on their observed dates (24 days in the window).
- `station_rides` covers rides with a station only. Dockless rides count in the daily and hourly tables.

## Run the pipeline

```bash
pip install -r requirements.txt
cp config.local.example.yaml config.local.yaml   # then edit the two raw paths
dvc repro                                        # or: python pipeline/pipeline.py
python pipeline/tests/test_adapter.py            # format adapter check
```

Teammates don't need to run anything to use the tables: they are committed in `data/exports/` and `data/processed/`.

**Raw data (about 480 MB, not in git).** Divvy trip zips come from [divvybikes.com/system-data](https://divvybikes.com/system-data), and the weather file is NOAA GHCN-Daily station USW00014819 (Chicago Midway). Put them anywhere and point `config.local.yaml` at them (the file is git-ignored, so the paths stay on your laptop). Paths can be relative to the repo root, e.g. Lin's copy is `../../MLOps/HW1/partb_data/divvy`. `dvc.yaml` reads the same two files, so `dvc repro` uses your paths too. `dvc.lock` records the raw paths (relative) and file hashes of the last full run.

**Steps** (each one is a DVC stage and an OpenLineage job): `clean_trips` → `clean_weather` → `match_stations` → `aggregate_trips` → `join_weather` → `weather_sensitivity` → `station_conditions` → `netflow_bands` → `export`. `python pipeline/pipeline.py fetch_gbfs` saves a new dated GBFS snapshot. It isn't part of `dvc repro` because it needs the network; to use the new file, point `stations.gbfs_snapshot` in `config.yaml` at it.

## Forecast model and app (H1)

`python model/forecast.py` trains on days before 2026-06-01 and tests on Jun–Sep 2026 (122 days the model hasn't seen). It writes `model/metrics.json` and `model/forecast_holdout.csv` (actual, model and baseline per day, for Tableau or the deck).

- **Model:** one linear regression per rider type on log(1 + daily rides). Features: `tavg_f` and its square, `precip_in`, `rain_day`, `snow_depth_in`, `wind_mph`, weekday, month, a linear trend, and holidays split by season (Apr–Sep vs. Oct–Mar), because summer holidays lift casual rides while winter ones cut both rider types. Total = casual + member. `snow_depth_in` is missing Apr–Oct because Midway only reports it Nov–Mar, so it's set to 0.
- **Baseline:** rides on the same weekday a year earlier (364 days before).
- **Holdout result (MAPE):** total 14.0% vs 21.9% for the baseline (36% less error); casual 17.4% vs 28.8%; member 13.4% vs 19.4%.
- **With forecast weather** (`python model/forecast_noise.py` → `model/metrics_noise.json`): the holdout uses the weather that actually happened, but in operations only a day-ahead forecast is available. With the test-day weather blurred like a forecast (temperature ±3°F, about the NWS day-1 error, and the rain/dry call wrong on 15% of days, our assumption), total MAPE rises to 17.3%, still below the baseline's 21.9%. Wrong rain calls cost more than temperature error.
- **Appendix, LightGBM** (`python model/lgbm_appendix.py` → `model/metrics_lgbm.json`): same features and holdout, total MAPE 14.0% vs 14.0% for the linear model. It's no more accurate, so the interpretable linear model stays. Juneteenth is still under-forecast (26.6k vs 33.7k actual), because there are only two years of summer holidays to learn from.

`streamlit run app/app.py`: pick a date and the weather and get forecast casual, member and total rides against the same day last year. It also shows the temperature response by rider type, the busiest docked stations to stage bikes at, and the holdout chart. The model refits on all days at start-up (under a second).

## Value estimate (slide 9)

`python model/roi.py` → `model/roi.json`. It's an illustrative range for a pilot at the 20 docked stations with the most casual starts, on warm weekend and holiday days (32 in the last 12 months). Every input that doesn't come from our data is listed in `ASSUMPTIONS` with its source:

- 2026 Divvy single-ride prices
- a ride-uplift scenario of 2.4% / 6% / 12% at the pilot stations (public data never shows riders who found an empty dock; Kabra, Belavina & Girotra 2020, *Management Science* 66(9), show availability drives ridership, but their elasticity isn't used)
- an assumed $75 per truck-hour

Result: net −$17.9k / +$2.1k / +$40.5k (low / base / high). The headline doesn't depend on the uplift scenario: the pilot breaks even if it adds about 3,800 casual rides (+5.4%) at the pilot stations on warm weekends, which the pilot measures against control stations.

## Data notes (for the audit slide)

- **Format adapter.** Every Divvy file format is mapped to the current 13 columns before cleaning, including 2013–2019 quarterly files (`trip_id`/`usertype` headers, and the `01 - Rental Details ...` headers in 2018 Q1 and 2019 Q2). Pre-2020 files have no bike type and no coordinates. The test runs on 500-row samples of `Divvy_Trips_2019_Q2` and `202409`.
- **Mislabeled file.** Divvy's `202601` zip contains a CSV named `202501`. Each zip is read directly, and its month is checked against the data (`label_matches_data`).
- **Dropped rows.** 2.6% of raw rows are dropped for duration (under 1 minute, over 24 hours, or negative). Another 1.2% (144,337) are e-scooters, which appear only in Sep 2024 and are dropped as a different product.
- **Dockless rides.** 19.6% of clean rides have no start station, mostly dockless e-bikes. Their coordinates are rounded to 0.01°.
- **Station IDs changed in Jun 2025.** Before that, IDs look like `516`, `13061` or `TA1308000012`. From Jun 2025 they look like `CHI00220`, which matches GBFS `short_name`. Names change too: the same ID can carry two names (e.g. `CHI01747` was "Streeter Dr & Grand Ave" and is now "Navy Pier"). Sep 2024 has 38 IDs with more than one name.
- **Station matching.** Each trip station (ID + name) is matched to the GBFS snapshot in three passes:
  1. Trip ID = GBFS `short_name`
  2. Station name (the current GBFS name, or an older name that an ID-matched station used)
  3. Nearest docked station within 150 m

  Matched by trip ends: 70.1% by ID, 28.6% by name, 0.9% by coordinates; **99.6% matched overall**, 0.4% unmatched (stations that have since been removed). Before Jun 2025, 98.1% match by name; from Jun 2025, 96.5% match by ID. The coordinate pass can fold a removed neighbouring dock into a current one (e.g. "St. Clair St & Erie St 1" → "… 2"), and `station_match.match_dist_m` shows each distance.
- **Public racks.** GBFS lists 901 public racks and e-bike corrals. They have no `short_name` and 1–4 spots, so they get `is_public_rack = 1` and no stress value.
- **Dock capacity is a 2026-11-26 snapshot** applied to past rides, and station names change over time.
- **Weather.** Midway doesn't report `TAVG` or `SNOW` in this period, so `tavg_f` = (max + min) / 2 and snow is measured as snow depth (`snow_on_ground`).
