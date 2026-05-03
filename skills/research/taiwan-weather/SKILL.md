---
name: taiwan-weather
description: Fetch hourly weather forecast data (precipitation probability, temperature) for Taiwan cities and districts using the free Open-Meteo API. Use this whenever a user asks for weather info in Taiwan.
---

# Taiwan Weather Lookup

## Trigger

User asks for weather data in Taiwan — especially **hourly** precipitation probability, temperature, humidity, or any forecast data for a specific city/district.

## Quick Start

Use Open-Meteo's free API via `curl` + `python3 -m json.tool`. No API key needed.

```bash
# Hourly precipitation probability for today only
curl -s "https://api.open-meteo.com/v1/forecast?latitude=LAT&longitude=LON&hourly=precipitation_probability&timezone=Asia/Taipei&forecast_days=1" | python3 -m json.tool
```

For multi-day or multi-parameter:
```bash
curl -s "https://api.open-meteo.com/v1/forecast?latitude=LAT&longitude=LON&hourly=temperature_2m,precipitation_probability,relative_humidity_2m&timezone=Asia/Taipei&forecast_days=3" | python3 -m json.tool
```

## Common Taiwan Coordinates

See `references/taiwan-coordinates.md` for a list of major cities and districts.

## Pitfalls

### DO NOT attempt CWA (中央氣象署) website scraping for hourly data
- CWA's township forecast page loads data dynamically; internal APIs return 404 or require authorization keys
- CWA open data API (`opendata.cwa.gov.tw`) requires an authorization key
- The browser-based scraping approach is a time sink — skip it entirely

### CORS restrictions
- The Open-Meteo API can't be called from browser `fetch()` due to CORS
- Use `curl` in terminal instead, which is faster and bypasses CORS

## Response Format

When presenting hourly precipitation data to the user:
- Group into morning / afternoon / evening sections
- Use emoji for quick visual cues: ☀️ (0-20%), ⚠️ (20-50%), 🌧️ (50%+)
- Add a **summary** section with practical advice (e.g., "bring an umbrella after 2 PM")
- Prefer Telegram-compatible formatting (no tables — use list format)

## References

- `references/taiwan-coordinates.md` — Latitude/longitude for major Taiwan cities and districts
