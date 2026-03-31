# Overlay Tokens

Tokens are placeholders enclosed in curly braces (e.g. `{EXPOSURE}`) that are replaced with live values when text overlays are rendered. They allow overlays to display dynamic information about the camera, image, weather, and ML analysis without manual editing.

---

## How Tokens Work

- Tokens are matched using the pattern `{TOKEN_NAME}` in any text overlay content.
- Matching is **case-insensitive**: `{exposure}`, `{EXPOSURE}`, and `{Exposure}` all resolve to the same value.
- If a token cannot be resolved (missing data source, unavailable service), it displays `?` rather than an error or empty string.
- Tokens are substituted at render time for each frame — values update automatically as conditions change.

---

## Camera Tokens

These tokens are populated from camera metadata (ZWO Camera mode) or sidecar file data (Directory Watch mode).

| Token | Description | Example |
|-------|-------------|---------|
| `{CAMERA}` | Camera model name | ZWO ASI676MC |
| `{EXPOSURE}` | Exposure duration, formatted with units | 2.50s |
| `{GAIN}` | Gain value | 100 |
| `{TEMPERATURE}` | Sensor temperature | 22.5 |
| `{TEMP_C}` | Temperature in Celsius | 22.5°C |
| `{TEMP_F}` | Temperature in Fahrenheit | 72.5°F |
| `{RESOLUTION}` | Image dimensions | 3840x2160 |
| `{SESSION}` | Session identifier | Session_001 |
| `{DATETIME}` | Capture date and time | 2026-03-30 21:45:12 |
| `{FILENAME}` | Source filename | frame_00142.fits |

### Datetime Formatting

The `{DATETIME}` token uses a configurable format string (Python `strftime` syntax). The default format is `%Y-%m-%d %H:%M:%S`. Each overlay can use a different datetime format if configured independently.

Common format codes:

| Code | Output | Description |
|------|--------|-------------|
| `%Y-%m-%d` | 2026-03-30 | Date only |
| `%H:%M:%S` | 21:45:12 | Time only (24-hour) |
| `%I:%M %p` | 09:45 PM | Time only (12-hour) |
| `%d %b %Y` | 30 Mar 2026 | Day Month Year |
| `%A` | Monday | Day of week |

### Exposure Formatting

The `{EXPOSURE}` token applies special formatting: the raw value is parsed and displayed to 2 decimal places with a unit suffix (e.g. "2.50s", "0.01s", "120.00s").

---

## Image Statistics Tokens

These tokens are calculated from the processed image data for each frame.

| Token | Description | Example |
|-------|-------------|---------|
| `{BRIGHTNESS}` | Average pixel brightness | 127 |
| `{MEDIAN}` | Median pixel value | 42 |
| `{MIN}` | Minimum pixel value | 0 |
| `{MAX}` | Maximum pixel value | 255 |
| `{STD_DEV}` | Standard deviation of pixel values | 38.2 |
| `{P25}` | 25th percentile | 18 |
| `{P75}` | 75th percentile | 86 |
| `{P95}` | 95th percentile | 201 |

---

## Weather Tokens

Weather tokens are only available when the OpenWeatherMap API is configured in the [Settings](Settings) tab. Data is cached for 10 minutes to minimise API calls. If the weather service is not configured or a request fails, weather tokens silently resolve to `?`.

| Token | Description | Example |
|-------|-------------|---------|
| `{WEATHER_TEMP}` | Current temperature | 8°C |
| `{WEATHER_FEELS_LIKE}` | Feels-like temperature | 5°C |
| `{WEATHER_CONDITION}` | Short condition label | Clear |
| `{WEATHER_DESC}` | Detailed description | clear sky |
| `{WEATHER_HUMIDITY}` | Relative humidity | 72% |
| `{WEATHER_PRESSURE}` | Atmospheric pressure | 1013 hPa |
| `{WEATHER_WIND_SPEED}` | Wind speed | 3.2 m/s |
| `{WEATHER_WIND_DIR}` | Wind direction (16-point compass) | NNW |
| `{WEATHER_CLOUDS}` | Cloud cover percentage | 12% |
| `{WEATHER_VISIBILITY}` | Visibility distance | 10.0 km |
| `{WEATHER_SUNRISE}` | Sunrise time | 06:42 |
| `{WEATHER_SUNSET}` | Sunset time | 18:35 |
| `{WEATHER_CITY}` | Location name | London |

### Weather Icon

The weather icon is handled differently from text tokens. In the [Overlay Settings](Overlay-Settings) tab, when creating an **image overlay**, setting the image path to the special value `WEATHER_ICON` causes the overlay to automatically use the current weather condition icon downloaded from OpenWeatherMap. The icon is cached locally and refreshed with each weather update.

---

## ML Model Tokens

ML tokens are only available when ML Analysis is enabled in the [Image Processing](Image-Processing) tab. On the first frame after enabling ML, tokens may not be available until the models have initialised and processed at least one image.

| Token | Description | Example |
|-------|-------------|---------|
| `{ROOF_STATUS}` | Roof classifier result | Open |
| `{SKY_CONDITION}` | Sky condition classification | Clear |
| `{STARS_VISIBLE}` | Whether stars are detected | Yes |
| `{STAR_DENSITY}` | Relative star density | High |

---

## Star Detection Tokens

These tokens come from the star detection analysis, which runs independently of the ML models.

| Token | Description | Example |
|-------|-------------|---------|
| `{STAR_COUNT}` | Number of detected stars | 847 |
| `{FWHM}` | Full width at half maximum (arcseconds) | 3.2 |
| `{SEEING}` | Seeing quality assessment | Good |

---

## Token Availability by Mode

Not all tokens are available in every configuration:

| Token Group | Directory Watch | ZWO Camera | Additional Requirement |
|-------------|:-:|:-:|---|
| Camera | Partial (from sidecar) | Full | — |
| Image Statistics | Yes | Yes | — |
| Weather | Yes | Yes | API key + location configured |
| ML Models | Yes | Yes | ML Analysis enabled |
| Star Detection | Yes | Yes | — |

In Directory Watch mode, camera tokens depend on what metadata is available in sidecar files. Missing fields resolve to `?`.

---

## Usage Examples

**Simple camera info overlay:**
```
{CAMERA} | {EXPOSURE} | Gain: {GAIN}
```
Result: `ZWO ASI676MC | 2.50s | Gain: 100`

**Weather and conditions:**
```
{WEATHER_CITY}: {WEATHER_CONDITION} {WEATHER_TEMP}
Wind: {WEATHER_WIND_SPEED} {WEATHER_WIND_DIR}
```
Result:
```
London: Clear 8°C
Wind: 3.2 m/s NNW
```

**ML status line:**
```
Roof: {ROOF_STATUS} | Sky: {SKY_CONDITION} | Stars: {STAR_COUNT}
```
Result: `Roof: Open | Sky: Clear | Stars: 847`

**Timestamp only:**
```
{DATETIME}
```
Result: `2026-03-30 21:45:12`
