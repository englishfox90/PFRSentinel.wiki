# Capture Settings

The Capture Settings tab configures the image source. A segmented control at the top switches between two modes: **Directory Watch** and **ZWO Camera**. The settings below the selector change depending on the selected mode.

---

## Directory Watch

Directory Watch mode monitors a folder for new image files written by external capture software (NINA, SharpCap, etc.).

| Setting | Description |
|---------|-------------|
| Watch Directory | Path to the folder to monitor. Selected via a browse dialog. |
| Include Subfolders | When enabled, subdirectories are monitored recursively. |

When a new file is detected and stable (no longer being written to), PFR Sentinel reads any associated sidecar metadata, processes the image, and pushes it to all active outputs.

---

## ZWO Camera

ZWO Camera mode captures directly from a connected ZWO ASI camera using the ASI SDK.

### Connection

| Setting | Description |
|---------|-------------|
| SDK Path | Path to `ASICamera2.dll`. Selected via a file picker filtered to DLL files. |
| Camera Selection | Dropdown of detected cameras, formatted as "ZWO ASI676MC (Index: 2)". |
| Detect | Triggers background camera detection. A spinner indicates progress. |

### Exposure

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Exposure | 0.001–3600 s | 1.0 s | Exposure duration per frame. Displayed with 3 decimal places. |
| Gain | 0–600 | 100 | Camera gain (sensitivity). |
| Interval | 0.1–3600 s | 5.0 s | Time between consecutive frames. |

### Auto Exposure

When enabled, PFR Sentinel adjusts exposure automatically to reach a target brightness level.

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Enable Auto Exposure | Toggle | Off | Enables the auto-exposure algorithm. |
| Target Brightness | 20–200 | 100 | Desired average brightness. 20 = dark, 200 = bright. |
| Max Exposure | 0.1–3600 s | 30 s | Upper limit the algorithm will not exceed. |

### Scheduled Capture

When enabled, capture only runs during a defined time window.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Scheduled Capture | Off | Restricts capture to the specified window. |
| Start Time | 17:00 | Start of the capture window (24-hour format). |
| End Time | 09:00 | End of the capture window. Overnight spans (e.g. 17:00–09:00) are supported. |

### White Balance

Three white balance modes are available:

| Mode | Description |
|------|-------------|
| ASI Auto | Uses the camera SDK's built-in automatic white balance. |
| Manual | User sets Red (1–99, default 75) and Blue (1–99, default 99) channel multipliers via sliders. |
| Gray World | Software algorithm that balances channels using mid-tone pixel values. Configurable Low % (0–49, default 5) and High % (51–100, default 95) to mask extreme pixels. |

### Advanced

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Offset | 0–255 | 20 | Black level offset to prevent shadow clipping. |
| Flip | None / Horizontal / Vertical / Both | None | Image orientation control. |
| Bayer Pattern | BGGR / RGGB / GRBG / GBRG | BGGR | Debayer pattern. Most ZWO cameras use BGGR. Using the wrong pattern causes a red/blue colour swap. |
| RAW16 Mode | Toggle | Off | Captures at full sensor bit depth (e.g. 12-bit) instead of 8-bit. Only available if the connected camera supports it — the label shows capability status. |

---

## Notes

- All settings save to the configuration file immediately on change.
- Each camera has its own stored profile, so switching cameras restores that camera's previous settings.
- Camera detection runs in a background thread to avoid blocking the UI.
