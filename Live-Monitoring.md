# Live Monitoring

The Live Monitoring tab is the primary operational view. It displays the latest processed image at full size with capture metadata below, giving a clear picture of what the camera is seeing and how the system is performing.

---

## App Bar

The top bar is visible across all tabs and provides at-a-glance session status:

| Element | Description |
|---------|-------------|
| Connection status | Colour-coded chip: green "Connected" when camera is active |
| Output indicators | Chips showing active outputs: "Web On", "Discord On", etc. |
| Session date | Current session date (e.g. 2026-03-30) |
| Image count | Running total of frames captured this session, highlighted in accent colour |
| Notifications | Bell icon with badge count for alerts |
| Start/Stop | Primary action button to begin or end capture |

---

## Preview

The main area displays the most recently captured and processed image, scaled to fill the available space while maintaining aspect ratio. All configured overlays are visible on the image as they appear in the final output.

### Progress Bar

A thin progress bar appears below the "Preview" header during capture. This indicates exposure progress for long-exposure frames. A countdown timer in the top-right of the preview header shows remaining exposure time for long exposures.

Processing time (e.g. "297ms") is shown in the performance status bar at the bottom of the window (see [Status Bar](#status-bar) below).

---

## Metadata

Below the preview image, a metadata section displays key information about the current frame in a two-column layout:

| Field | Description | Example |
|-------|-------------|---------|
| File | Output filename | capture_222147.jpg |
| Time | Capture time (HH:MM:SS) | 22:21:47 |
| Exp | Exposure duration | 7.91s |
| Gain | Camera gain value | 180 |

### ML Status

When ML models are enabled, two additional rows appear below the camera metadata:

| Field | Description | Example |
|-------|-------------|---------|
| Roof | Roof classifier result with confidence | Open (100%) |
| Sky | Sky condition with confidence | Mostly Clear (82%) |

Values are colour-coded:
- **Roof**: green for Open, red for Closed
- **Sky**: green for Clear/Mostly Clear, yellow for Cloudy, red for Poor

---

## Status Bar

A footer bar at the bottom of the window shows performance metrics, updated every 5 seconds:

```
Proc: 0.30s  |  Mem: 245 MB  |  Disk: 280.9 GB free
```

| Metric | Description |
|--------|-------------|
| Proc | Processing time for the most recent frame |
| Mem | Current application memory usage |
| Disk | Free space in the configured output directory |

---

## Navigation Rail

The left-side navigation rail lists all application tabs with icons. The currently selected tab is highlighted with the accent colour. Badges appear on tabs when relevant:

- **Timelapse**: blue dot when recording is active
- **Settings**: badge when an update is available

The navigation rail includes: Live Monitoring, Capture, Output, Image Processing, Overlays, Timelapse, Logs, and Settings.
