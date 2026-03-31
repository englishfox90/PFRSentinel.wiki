# Live Monitoring

The Live Monitoring panel is the primary operational view. It occupies the left side of the window and remains visible regardless of which tab is selected on the right. When the Live Monitoring tab is active in the navigation rail, the right-side inspector is hidden to give the preview maximum space.

---

## Preview

The main preview area displays the most recently captured and processed image, scaled to fit the available space while maintaining aspect ratio. Before the first capture, a placeholder message is shown.

During long exposures, a progress bar and countdown timer appear below the preview. The timer displays remaining time in an appropriate unit (e.g. "45.3s", "2.1m", "850ms").

---

## RGB Histogram

Below the preview, an RGB histogram shows the tonal distribution of the current frame across all three colour channels (red, green, blue). The histogram uses smooth cubic Bezier interpolation and normalises to 90% of the peak value for consistent scaling.

When auto-exposure is active, two reference lines appear on the histogram:

| Marker | Colour | Meaning |
|--------|--------|---------|
| Target brightness | Yellow dashed | The brightness level the auto-exposure algorithm is targeting (e.g. "Target: 100") |
| Clipping threshold | Red dashed | Fixed at pixel value 245 — highlights approaching sensor saturation |

---

## Metadata

A 2x2 grid below the histogram displays key information about the current frame:

| Field | Description |
|-------|-------------|
| Filename | Name of the source file or camera frame identifier |
| Timestamp | Date and time of capture |
| Exposure | Formatted duration (e.g. "20s", "0.5s", "125ms") |
| Gain | Camera gain value |

When ML models are enabled, a third row appears:

| Field | Description |
|-------|-------------|
| Roof status | Open or Closed, with confidence percentage. Colour-coded: green for Open, red for Closed |
| Sky condition | Clear, Cloudy, or Poor. Colour-coded: green, yellow, or red |

---

## Activity Log

A scrollable log at the bottom of the panel shows capture events, processing status messages, and errors in real time. Messages are displayed in a monospace font and the view auto-scrolls to the most recent entry. The log retains up to 100 lines, trimming the oldest messages as new ones arrive.

---

## Performance Status Bar

A footer bar updates every 5 seconds with three metrics:

| Metric | Format | Description |
|--------|--------|-------------|
| Memory | "Mem: XXX MB" | Current application memory usage |
| Disk | "Disk: X.X GB free" | Free space in the configured output directory |
| Processing | "Proc: X.XXs" | Time taken to process the most recent frame |
