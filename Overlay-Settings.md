# Overlay Settings

The Overlay Settings tab provides a visual editor for creating and managing text, image, and compass overlays that are composited onto each processed frame.

---

## Layout

The panel is divided into two columns:

- **Left**: Overlay list and live preview
- **Right**: Editor for the currently selected overlay

---

## Overlay List

The overlay list displays all configured overlays in a table with three columns: Name, Type, and a brief summary of the overlay content.

### Actions

| Button | Description |
|--------|-------------|
| Add | Opens a dropdown menu to create a new overlay of type Text, Image, or Compass. |
| Duplicate | Creates a copy of the currently selected overlay. |
| Delete | Removes the currently selected overlay. |

---

## Live Preview

Below the overlay list, a preview panel renders the selected overlay against a procedurally generated starry background (80 stars). Only the selected overlay is shown in the preview — all overlays are composited together on the actual output image.

The preview updates in real time as editor settings are changed. Tokens in text overlays are substituted with sample or actual values.

---

## Common Settings (All Overlay Types)

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Name | Up to 30 characters | — | Display name shown in the overlay list. |
| Anchor Position | 9 options | — | Determines which corner or edge the overlay is positioned relative to: Top-Left, Top-Center, Top-Right, Center (text only), Bottom-Left, Bottom-Center, Bottom-Right. |
| Offset X | 0–500 px | 15 | Horizontal offset from the anchor position. |
| Offset Y | 0–500 px | 15 | Vertical offset from the anchor position. |

---

## Text Overlays

Text overlays render one or more lines of text onto the image. Tokens enclosed in curly braces are replaced with live values at render time.

### Editor Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Text Content | Multi-line text area | — | The text to render. Supports multiple lines and token insertion. |
| Font Size | 8–100 | 24 | Text size in pixels. |
| Font Style | normal / bold / italic | normal | Text weight and style. |
| Color | 14 presets | white | Text colour. Presets: white, black, red, green, blue, cyan, magenta, yellow, orange, purple, pink, lime, lightgray, darkgray. |
| Alignment | left / center / right | left | Horizontal text alignment for multi-line content. |
| Enable Background | Toggle | Off | Draws a coloured rectangle behind the text for readability. |
| Background Color | Preset list | — | Colour of the background rectangle (only visible when background is enabled). |

### Token Insertion

A dropdown lists all available tokens organised by category. Selecting a token and clicking **Insert Token** adds it at the cursor position in the text content field.

---

## Available Tokens

### Camera

| Token | Description |
|-------|-------------|
| `{CAMERA}` | Camera name |
| `{EXPOSURE}` | Exposure duration |
| `{GAIN}` | Gain value |
| `{TEMPERATURE}` | Sensor temperature |
| `{TEMP_C}` | Temperature in Celsius |
| `{TEMP_F}` | Temperature in Fahrenheit |
| `{RESOLUTION}` | Image resolution |
| `{SESSION}` | Session identifier |
| `{DATETIME}` | Capture date and time |
| `{FILENAME}` | Source filename |

### Image Statistics

| Token | Description |
|-------|-------------|
| `{BRIGHTNESS}` | Average brightness |
| `{MEDIAN}` | Median pixel value |
| `{MIN}` | Minimum pixel value |
| `{MAX}` | Maximum pixel value |
| `{STD_DEV}` | Standard deviation |
| `{P25}` | 25th percentile |
| `{P75}` | 75th percentile |
| `{P95}` | 95th percentile |

### Weather (requires OpenWeatherMap API key)

| Token | Description |
|-------|-------------|
| `{WEATHER_TEMP}` | Current temperature |
| `{WEATHER_FEELS_LIKE}` | Feels-like temperature |
| `{WEATHER_CONDITION}` | Condition label (e.g. "Clear") |
| `{WEATHER_DESC}` | Detailed description |
| `{WEATHER_HUMIDITY}` | Relative humidity |
| `{WEATHER_PRESSURE}` | Atmospheric pressure |
| `{WEATHER_WIND_SPEED}` | Wind speed |
| `{WEATHER_WIND_DIR}` | Wind direction |
| `{WEATHER_CLOUDS}` | Cloud cover percentage |
| `{WEATHER_VISIBILITY}` | Visibility distance |
| `{WEATHER_SUNRISE}` | Sunrise time |
| `{WEATHER_SUNSET}` | Sunset time |
| `{WEATHER_CITY}` | Location name |

### ML Models (requires ML to be enabled)

| Token | Description |
|-------|-------------|
| `{ROOF_STATUS}` | Roof open/closed |
| `{SKY_CONDITION}` | Sky condition classification |
| `{STARS_VISIBLE}` | Whether stars are detected |
| `{STAR_DENSITY}` | Relative star density |

### Star Detection

| Token | Description |
|-------|-------------|
| `{STAR_COUNT}` | Number of detected stars |
| `{FWHM}` | Full width at half maximum (seeing metric) |
| `{SEEING}` | Seeing quality |

---

## Image Overlays

Image overlays composite an external image file (PNG, JPG, etc.) onto each frame. Useful for logos, watermarks, or static reference graphics.

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Image Path | — | — | Path to the overlay image file. Selected via a file picker. |
| Scale | 10–200% | 100% | Resize the overlay image as a percentage of its original dimensions. Aspect ratio is preserved. |
| Opacity | 0–100% | 100% | Transparency of the overlay. 0% is fully transparent, 100% is fully opaque. |

---

## Compass Overlays

Compass overlays render an 8-point compass rose with cardinal direction labels (N, E, S, W).

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Rotation | -180 to 180 degrees | 0 | Rotates the compass rose. Use this to align the compass with true north for your camera orientation. |
| Size | 40–200 | 80 | Diameter of the compass rose in pixels. |

---

## Notes

- Changes to any overlay setting auto-save to the configuration file.
- Text overlays support multi-line content, with alignment applied per line.
- All overlays are composited in list order — overlays lower in the list render on top.
