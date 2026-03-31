# Weather Setup

PFR Sentinel integrates with the OpenWeatherMap API to provide live weather data for overlays and Discord embeds. Weather data is also used by the Timelapse tab for sunset/sunrise window calculations.

---

## Getting an API Key

1. Create a free account at [openweathermap.org](https://openweathermap.org/api)
2. Navigate to **API keys** in your account dashboard
3. Copy the default key or generate a new one
4. Paste it into the **API Key** field in PFR Sentinel's [Settings](Settings) tab

The free tier allows 1,000 API calls per day. PFR Sentinel caches responses for 10 minutes, which works out to a maximum of 144 calls per day — well within the free limit.

---

## Location Configuration

Weather data requires a location. Two methods are available:

### Option 1: Coordinates (recommended)

Enter latitude and longitude directly. This is the most precise method and avoids an extra geocoding step.

| Field | Range | Example |
|-------|-------|---------|
| Latitude | -90 to 90 | 51.5074 |
| Longitude | -180 to 180 | -0.1278 |

### Option 2: City Name

Enter a city name (optionally with country code) in the **Location** field.

| Format | Example |
|--------|---------|
| City | London |
| City, Country | London, UK |
| City, State, Country | Portland, OR, US |

If both coordinates and a city name are provided, coordinates take priority.

---

## Testing

Click the **Test** button to send a test request. A successful result shows the resolved location and current temperature:

```
London, UK 15°C
```

If the test fails, the error message is displayed (invalid key, network error, location not found, etc.).

---

## Data Caching

Weather data is cached for 10 minutes after each successful API call. During the cache window, all token lookups and Discord embeds use the cached data without making additional API requests.

If a request fails (network error, API downtime), the previous cached data continues to be used until it expires. After expiry, weather tokens resolve to `?` until the next successful fetch.

---

## Units

| Setting | Temperature | Wind Speed |
|---------|-------------|------------|
| Metric | °C | m/s |
| Imperial | °F | mph |

Units are applied at the API level — the raw response already contains values in the selected unit system. No additional conversion is performed.

---

## Weather Icons

Weather condition icons (sun, clouds, rain, etc.) are downloaded from OpenWeatherMap and cached locally in the application data directory. Icons are refreshed when the weather data cache expires.

To use the weather icon in an overlay:

1. In the [Overlay Settings](Overlay-Settings) tab, create a new **Image** overlay
2. Set the image path to the special value `WEATHER_ICON`
3. Position and scale the overlay as needed

The icon updates automatically as weather conditions change.

---

## Available Weather Tokens

Once weather is configured, the following tokens become available for use in text overlays. See the [Overlay Tokens](Overlay-Tokens) page for the complete token reference.

| Token | Example |
|-------|---------|
| `{WEATHER_TEMP}` | 8°C |
| `{WEATHER_FEELS_LIKE}` | 5°C |
| `{WEATHER_CONDITION}` | Clear |
| `{WEATHER_DESC}` | clear sky |
| `{WEATHER_HUMIDITY}` | 72% |
| `{WEATHER_PRESSURE}` | 1013 hPa |
| `{WEATHER_WIND_SPEED}` | 3.2 m/s |
| `{WEATHER_WIND_DIR}` | NNW |
| `{WEATHER_CLOUDS}` | 12% |
| `{WEATHER_VISIBILITY}` | 10.0 km |
| `{WEATHER_SUNRISE}` | 06:42 |
| `{WEATHER_SUNSET}` | 18:35 |
| `{WEATHER_CITY}` | London |

Wind direction is converted from degrees to a 16-point compass (N, NNE, NE, ENE, E, etc.). Visibility is converted from metres to kilometres for display.

---

## Timelapse Integration

The coordinates configured for weather are also used by the [Timelapse](Timelapse) tab to calculate sunset and sunrise times for the "Sunset / Sunrise" recording window mode. If weather is not configured but timelapse needs coordinates, you can enter latitude and longitude in the Settings tab without providing an API key.

---

## Troubleshooting

| Symptom | Cause | Solution |
|---------|-------|----------|
| Weather tokens show `?` | Weather service not configured | Add API key and location in Settings |
| Test button shows "401 Unauthorized" | Invalid API key | Check the key in your OpenWeatherMap dashboard |
| Test button shows "404 Not Found" | Location not recognised | Try coordinates instead of city name |
| Tokens work intermittently | Network issues | Cached data covers brief outages; check network stability for persistent failures |
| Wrong temperature units | Units mismatch | Change the Units setting in Settings and verify with the Test button |
