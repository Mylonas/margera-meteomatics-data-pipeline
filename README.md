# margera-meteomatics-data-pipeline

A Python pipeline that fetches 6-day weather forecast data (temperature, precipitation, wind speed) for Larnaca, Athens, and Cardiff via the [Meteomatics API](https://www.meteomatics.com/en/api/getting-started/), then stores the results in a local SQLite database.

## Contents

| File | Description |
|------|-------------|
| `main.py` | Pipeline script — fetch, process, and store forecast data |

## Prerequisites

- Python 3.8+
- A [Meteomatics API](https://www.meteomatics.com/en/weather-api/#form) account

## Installation

```bash
git clone https://github.com/Mylonas/margera-meteomatics-data-pipeline.git
cd margera-meteomatics-data-pipeline
pip install -r requirements.txt
```

## Configuration

Set your Meteomatics credentials as environment variables:

```bash
export METEOMATICS_USERNAME=your_username
export METEOMATICS_PASSWORD=your_password
```

## Usage

```bash
python main.py
```

The script fetches a 6-day forecast at 24-hour intervals for three cities and writes the results to `mydatabase.db`.

## Functions

| Function | Description |
|----------|-------------|
| `request_data(coordinates, ...)` | Fetches time-series data from the Meteomatics API |
| `weekly_forecast_per_city(df, city)` | Filters the combined DataFrame by city |
| `average_temp_of_last_week(df, city)` | Calculates and prints the mean temperature for a city |

## Database

Results are stored in a SQLite file (`mydatabase.db`) in the `users` table with columns: `quote_hour`, `temp`, `precip`, `wind_speed`, `city`.
