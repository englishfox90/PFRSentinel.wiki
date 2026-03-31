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

### Processing Time

The top-right corner of the preview card shows the processing time for the current frame (e.g. "297ms"). This measures the total time from raw frame to finished output, including resize, stretch, overlay compositing, and output delivery.

### Progress Bar

A thin progress bar appears below the "Preview" header during capture. This indicates exposure progress for long-exposure frames.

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

A footer bar at the bottom of the window shows disk space available in the configured output directory:

```
Disk: 280.9 GB free
```

---

## Navigation Rail

The left-side navigation rail lists all application tabs with icons. The currently selected tab is highlighted with the accent colour. Badges appear on tabs when relevant:

- **Timelapse**: blue dot when recording is active
- **Settings**: badge when an update is available

The navigation rail includes: Live Monitoring, Capture, Output, Image Processing, Overlays, Timelapse, Logs, and Settings.
