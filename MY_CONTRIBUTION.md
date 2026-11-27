# My Contribution

This was a team graduation project in the Digital Egypt Pioneers Initiative (DEPI), Round 4, Microsoft Data Engineer track, under Ministry of Communications and Information Technology (repository NHA-4-019). Below is the part I worked on. (repository NHA-4-019). Below is the part I worked on.

## Data sourcing and Bronze layer
- Researched data sources and chose the dataset together with the team (NYC flight delays).
- Downloaded the raw flight data from the BTS website (US Bureau of Transportation Statistics). The airports and weather data came from other sources.
- Uploaded the raw data to the Bronze layer.

## Silver layer: data cleaning (PySpark)
- Read the raw data back from Bronze and cleaned the flights, airports and weather datasets.
- Removed duplicate rows.
- Filled missing values (for example delay columns).
- Converted dates and times to proper formats.
- Saved the cleaned data back to the Silver layer.

Related scripts: `Scribts/02_process_flights.py`, `03_process_weather.py`, `04_process_airports.py`


## Team
The rest of the project was built by other team members:
- Gold layer and Snowflake
- Workflow orchestration (Airflow DAG)
- Machine learning model
- Power BI dashboard and business analytics

The original repository is nhahub/NHA-4-019.
