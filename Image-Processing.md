# Image Processing

The Image Processing tab controls how captured images are enhanced before overlays are applied. Processing steps run in the order listed below.

---

## Image Resize

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Scale | 10–100% | 85% | Scales the image down by the specified percentage. Reduces file size and processing time for downstream outputs. |

---

## Adjustments

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Auto Brightness | Toggle | Off | Automatically adjusts brightness based on image content. When enabled, the manual brightness slider is hidden. |
| Brightness | 0.5x–2.0x | 1.0x | Manual brightness multiplier. Only available when auto brightness is disabled. |
| Saturation | 0.0x–2.0x | 1.0x | Colour saturation multiplier. 0 produces a grayscale image, 1.0 is unchanged, 2.0 is heavily saturated. |

---

## Timestamp Overlay

| Setting | Default | Description |
|---------|---------|-------------|
| Show Timestamp | Off | Displays the capture time in a corner of the image. This is a simple built-in overlay, separate from the customisable overlays in the Overlay Settings tab. |

---

## Auto Stretch (MTF)

A midtone transfer function that normalises the histogram of each frame. This is the primary tool for making faint astronomical detail visible in images with a narrow dynamic range.

### Core Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Enable Auto Stretch | Toggle | Off | Enables the MTF stretch pipeline. |
| Target Median | 0.1–0.5 | 0.25 | Target brightness for the midtone transfer. Higher values produce a brighter result. |
| Linked Channels | Toggle | On | When enabled, the same stretch is applied to all RGB channels. When disabled, each channel is stretched independently (can shift colour balance). |

### Shadow and Dark Scene Handling

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Preserve Blacks | Toggle | On | Keeps true black pixels dark instead of lifting them to grey during the stretch. |
| Dark Scene Color Fix | Toggle | On | Equalises R/G/B medians before stretching. Corrects the purple or magenta colour cast that commonly appears in dark frames. |
| Dark Threshold | 0.01–0.15 | 0.05 | Image median below this value triggers the dark scene colour fix. |
| Shadow Aggressiveness | 1.5–4.0 | 2.8 | Controls how aggressively shadows are lifted. 1.5 = aggressive lifting, 4.0 = gentle. |

### Post-Stretch Enhancement

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Saturation Boost | 1.0x–2.0x | 1.5x | Additional saturation applied after the stretch to compensate for colour dilution. |
| Green Removal (SCNR) | 0–100% | 0% (off) | Subtractive Chromatic Noise Reduction. Removes green colour cast caused by airglow or light pollution. Applied per-frame as the final processing step before overlays. |

---

## ML Models (Beta)

ONNX-based machine learning models that classify scene conditions in each frame.

### Models

| Model | Output | Description |
|-------|--------|-------------|
| Roof Classifier | Open / Closed + confidence % | Detects whether the observatory roof is open or closed. 100% test accuracy. |
| Sky Classifier | Clear / Cloudy / Poor + confidence % | Classifies sky conditions. Also reports star visibility and star density. |

### Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Enable ML Analysis | Off | Runs both classifiers on each captured frame. Results appear in the Live Monitoring metadata display. |

### Overlay Tokens

When ML is enabled, the following tokens become available for use in text overlays:

| Token | Description |
|-------|-------------|
| `{ROOF_STATUS}` | "Open" or "Closed" |
| `{SKY_CONDITION}` | Sky condition label |
| `{STARS_VISIBLE}` | Whether stars are detected |
| `{STAR_DENSITY}` | Relative star density measure |

### ASCOM Safety File

For integration with NINA's GenericFile safety monitor, PFR Sentinel can write the ML roof status to a text file.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable ASCOM Safety File | Off | Writes roof status to a file that NINA monitors. |
| File Path | `%LOCALAPPDATA%\PFRSentinel\RoofStatusFile.txt` | Path to the safety status file. |

NINA GenericFile monitor configuration:
- Preamble: `Roof Status:`
- Safe trigger: `OPEN`
- Unsafe trigger: `CLOSED`

---

## Community Data Contribution

An opt-in programme to collect anonymous training samples that help improve ML model accuracy.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Data Contribution | Off | Collects one sample every 30 minutes during capture. |

### What Is Collected

Each sample includes:
- A downscaled image (256x256 pixels, approximately 80 KB)
- Camera settings and image statistics
- Time and moon phase context (no GPS coordinates)
- Roof and weather status at time of capture

### Controls

| Control | Description |
|---------|-------------|
| Status display | Shows current sample count, limit (500), and total size in MB. Updates every 5 seconds. |
| Export for Upload | Creates a ZIP archive of collected samples. |
| Open Upload Form | Opens the Google Form for submitting the exported archive. |
| Clear | Deletes all collected samples (intended for use after a successful upload). |

---

## Developer Mode

Available when dev mode is enabled in the application.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Dev Mode | Off | Saves raw (unprocessed) images to a `raw_debug` folder alongside normal output. |
| Log Channel Statistics | On | Logs per-channel histogram statistics (R/G/B medians, MAD values) for each processed frame. |
