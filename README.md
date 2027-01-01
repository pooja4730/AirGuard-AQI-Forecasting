# AirGuard: Smart AQI Forecasting and Pollution Alert System

Mini Project. Topic: **Air Quality Index (AQI) Forecasting**. Subjects: Big Data, Testing of Hypothesis, AI/ML, Industry and Service Management (ISM).

AirGuard studies hourly air-pollution and weather data for Indian cities, tests how weather and season affect pollution, forecasts AQI with machine learning, and shows forecasts and health alerts on a dashboard.

## Team

| Member | Responsibility |
|---|---|
| Pooja Gosavi | AI/ML, dashboard, integration, GitHub |
| Prachi Vaish | Big Data (PySpark), exploratory analysis |
| Shuruthika Vhatkar | Testing of Hypothesis, exploratory analysis (weather) |
| Rakhi Das | ISM: stakeholders, risk assessment, alert workflow, data governance |

## Data

| Source | What | Notes |
|---|---|---|
| Kaggle, *Air Quality Data in India (2015-2020)*, `city_hour.csv` | Hourly pollutants and AQI, 26 cities | Link: https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india (verify) |
| Open-Meteo Historical Weather API | Hourly temperature, humidity, wind, rain, pressure, cloud cover | Joined on City + hour |
| CPCB National AQI | AQI categories and method | AQI categories: Good 0-50, Satisfactory 51-100, Moderate 101-200, Poor 201-300, Very Poor 301-400, Severe 401-500 |

Record counts: 707,875 cleaned hourly records; 549,833 with a valid AQI; 500,493 model-ready records (17 cities). The college requirement is at least 50,000. Full details: `reports/validation_report_v4.md`.

The raw and cleaned data files are **not** stored here (too large). See `datasets/raw/README.md`.

## How the project fits together

```
raw data -> cleaning (src/) -> PySpark analysis (notebook 02) -> EDA (04) -> hypothesis tests (03)
                                     |                                            |
                                     +-------> ML models (05) -> saved models -> NiceGUI dashboard
                                                                       ISM report explains safe use
```

## Repository map

| Folder / file | Contents |
|---|---|
| `notebooks/` | 01 data collection, 02 Big Data PySpark, 03 hypothesis testing, 04 exploratory analysis, 05 machine learning |
| `src/` | Cleaning script |
| `datasets/` | Download instructions and the two small files the dashboard needs |
| `models/` | Saved best models |
| `results/` | Tables and figures produced by the notebooks |
| `dashboard/app.py` | NiceGUI app |
| `reports/` | Four subject reports, validation report, ISM diagrams |
| `docs/` | Roles, task tracker, plain-language summaries, data dictionary |
| `presentations/` | Part 1, Part 2 and final slides (optional) |
| `check_files.py` | Lists files that are still missing |

## Run the dashboard locally

Needs Python 3.10 or newer. Run these from the project folder.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux (use instead of the line above)
pip install -r requirements.txt
python check_files.py
python dashboard/app.py
```

Then open http://localhost:8080. Press Ctrl+C to stop.

## Put it online (Render)

1. Push the project to GitHub, including the two data files and two model files.
2. On render.com choose New > Web Service and connect the repository.
3. Build command: `pip install -r requirements.txt`
4. Start command: `python dashboard/app.py`
5. Choose the Free instance type and deploy.

The free service sleeps after 15 minutes without traffic and takes about a minute to wake, so open it before a demo.

## Results (fill in from `results/tables/`)

| Item | Result |
|---|---|
| Best model, next hour | TBD |
| Best model, 24 hours ahead | TBD |
| Baseline to beat | "same as last hour" / "same as yesterday" |
| Hypothesis tests | see `results/tables/test_results.csv` |

## Limitations

Data ends on 1 July 2020, so the dashboard is a replay on historical data, not a live feed. Pune is not in the dataset. Mumbai has valid AQI only from 2018. Weather values are reanalysis, not local sensor readings. A model trained on historical data cannot guarantee future air quality. Correlation does not prove causation.

## Acknowledgements

Air-quality data: Kaggle dataset above (CPCB source). Weather: Open-Meteo. AQI method: Central Pollution Control Board, India.
