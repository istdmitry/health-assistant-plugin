# Oura Ring v2 — Wearables Adapter

## Access

REST API with Personal Access Token.
Get token: https://cloud.ouraring.com/personal-access-tokens
Store as `OURA_PERSONAL_TOKEN` in `~/.claude/settings.json`

Base URL: `https://api.ouraring.com/v2/usercollection`
Auth: `-H "Authorization: Bearer $OURA_PERSONAL_TOKEN"`

## API Reference

### Daily Sleep
```bash
curl -s -H "Authorization: Bearer $OURA_PERSONAL_TOKEN" \
  "https://api.ouraring.com/v2/usercollection/daily_sleep?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD"
```
Fields: `score`, `contributors.total_sleep` (sec), `contributors.deep_sleep` (sec), `contributors.rem_sleep` (sec), `contributors.latency` (sec), `contributors.efficiency` (0-100)

### Daily Readiness
```bash
curl -s -H "Authorization: Bearer $OURA_PERSONAL_TOKEN" \
  "https://api.ouraring.com/v2/usercollection/daily_readiness?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD"
```
Fields: `score`, `temperature_deviation`, `contributors.resting_heart_rate`, `contributors.hrv_balance`

### Daily Activity
```bash
curl -s -H "Authorization: Bearer $OURA_PERSONAL_TOKEN" \
  "https://api.ouraring.com/v2/usercollection/daily_activity?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD"
```
Fields: `score`, `steps`, `active_calories`, `total_calories`, `equivalent_walking_distance`

### Heart Rate
```bash
curl -s -H "Authorization: Bearer $OURA_PERSONAL_TOKEN" \
  "https://api.ouraring.com/v2/usercollection/heartrate?start_date=YYYY-MM-DDT00:00:00&end_date=YYYY-MM-DDT23:59:59"
```
5-minute intervals. Use minimum during sleep window as resting HR.

### Sleep HRV
```bash
curl -s -H "Authorization: Bearer $OURA_PERSONAL_TOKEN" \
  "https://api.ouraring.com/v2/usercollection/sleep?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD"
```
Fields: `average_hrv` (ms), `lowest_heart_rate`

## Caching

Cache as `data/oura-cache/YYYY-MM-DD.json`. Convert seconds→hours (÷3600), efficiency 0-100→0.0-1.0.

Trends: compare period average to previous period average.
- `declining`: >5% drop
- `stable`: ±5%
- `improving`: >5% increase

## Conventions

- UTC dates in API requests
- On Windows: `chcp 65001` before curl
