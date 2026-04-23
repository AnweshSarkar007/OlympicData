# Olympics Data Analyzer

Interactive Olympics analytics application built with Streamlit, Pandas, Plotly, Matplotlib, and Seaborn.

## Features

- Medal tally exploration by year and country
- Overall participation and event trends
- Country-wise medal analysis and sport heatmaps
- Athlete-level age, body metrics, and gender participation analysis

## Project Structure

- `app.py`: Streamlit entrypoint
- `preprocessor.py`: dataset merge and preprocessing
- `helper.py`: reusable analytics helpers
- `athlete_events.csv`, `athlete_events_2.csv`: source event datasets
- `noc_regions.csv`: country and NOC mapping

## Run Locally

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

## Notes

- The application expects the CSV files to be present in the project root.
- The current codebase uses a flat structure. For production growth, a modular split into `src/`, `data/`, and `components/` would be the next step.
