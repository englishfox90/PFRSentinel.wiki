# Settings

The Settings tab contains application-level configuration that applies across all capture and output modes.

---

## Appearance

| Setting | Description |
|---------|-------------|
| Accent Color | Twelve colour presets displayed as swatches. The selected colour is applied to buttons, toggles, navigation highlights, and other UI accents throughout the application. The dark theme is always used. |

Available presets: Iris (default), Violet, Indigo, Blue, Peacock, Teal, Green, Lime, Yellow, Orange, Red, Rose.

---

## System

| Setting | Default | Description |
|---------|---------|-------------|
| Enable System Tray | Off | When enabled, closing the main window minimises the application to the system tray instead of the taskbar. The tray icon provides quick access to start/stop capture and restore the window. |
| Send Anonymous Usage Data | Off | Opt-in to share anonymous feature usage and error reports via PostHog. No image data or personal information is collected. |

---

## Weather API

Weather data is used in overlay tokens and Discord embed posts. PFR Sentinel uses the OpenWeatherMap API with a 10-minute cache to minimise API calls.

| Setting | Description |
|---------|-------------|
| API Key | OpenWeatherMap API key. The free tier is sufficient. Displayed as a password field with a show/hide toggle. |
| Test | Sends a test request and displays the result (e.g. "London, UK 15C") or an error message. |
| Location | City name for weather lookup (e.g. "London, UK"). Alternative to coordinates. |
| Latitude | Latitude for precise location lookup. |
| Longitude | Longitude for precise location lookup. |
| Units | Metric (C, m/s) or Imperial (F, mph). |

A link to obtain a free API key is provided at the top of the card.

Coordinates are also used by the Timelapse tab for sunset/sunrise window calculations.

---

## About and Updates

| Control | Description |
|---------|-------------|
| Version display | Shows the current application version. The application checks for updates automatically every 24 hours. |
| Check for Updates | Manually triggers an update check. If an update is available, an info bar appears with release details and a badge is added to the Settings navigation button. |
| GitHub Releases | Opens the releases page on GitHub. |

---

## Notes

- Accent colour changes take effect immediately without restart.
- The system tray toggle applies immediately, though a full restart may be needed for all tray behaviours to initialise.
- All settings persist in the configuration file between sessions.
