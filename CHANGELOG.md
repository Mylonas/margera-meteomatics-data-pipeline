# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [1.0.0] - 2026-06-29

### Added
- `main.py` — pipeline that fetches 6-day weather forecast data for Larnaca, Athens, and Cardiff via the Meteomatics API and stores results in SQLite
- Helper functions: `request_data`, `weekly_forecast_per_city`, `average_temp_of_last_week`
- Polished `README.md` with installation, configuration, and usage instructions

### Security
- Removed hardcoded API credentials from `main.py` and `README.md`; credentials are now read from `METEOMATICS_USERNAME` and `METEOMATICS_PASSWORD` environment variables

### Rollback
Revert to a previous commit via `git revert` and push to `main`.
