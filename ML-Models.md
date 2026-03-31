# ML Models

PFR Sentinel includes two machine learning models that analyse pier camera images in real time: a **Roof Classifier** that detects whether the observatory roof is open or closed, and a **Sky Classifier** that assesses sky conditions when the roof is open.

Both models run locally using ONNX Runtime. No cloud services or internet connection are required for inference.

---

## Models

### Roof Classifier

Determines whether the observatory roof is open or closed by analysing the pier camera image.

| Property | Value |
|----------|-------|
| Input | 128x128 grayscale image + 4 metadata features |
| Output | Open/Closed with confidence (0–100%) |
| Accuracy | 100% on validation set |
| File | `ml/models/roof_classifier_v1.onnx` (8.25 MB) |

The model uses a 5-layer CNN backbone with batch normalisation, fused with metadata features before the final classification layer. The metadata features help the model account for time-of-day and lighting conditions:

| Feature | Description | Why It Helps |
|---------|-------------|--------------|
| Corner-to-center ratio | Brightness ratio of corners vs centre | Closed roof is uniformly dark (~1.0), open sky has a gradient (< 0.95) |
| Median luminance | Overall image brightness (normalised) | Closed roof is consistently dark |
| Is astronomical night | Binary flag derived from hour | Distinguishes dark sky from dark enclosure |
| Hour | Hour of day (0–23, normalised to 0.0–1.0) | Accounts for twilight and daytime conditions |

### Sky Classifier

Analyses sky conditions when the roof is open. This model only produces meaningful results when the roof classifier reports Open — when the roof is closed, the pier camera cannot see the sky.

| Property | Value |
|----------|-------|
| Input | 256x256 grayscale image + 6 metadata features |
| Output | Sky condition, star visibility, star density, moon visibility |
| Accuracy | Sky condition: 85.3%, Stars visible: 91.2%, Moon visible: 100% |
| File | `ml/models/sky_classifier_v1.onnx` (20.8 MB) |

The sky classifier uses four output heads:

| Output | Type | Values |
|--------|------|--------|
| Sky condition | 5-class softmax | Clear, Mostly Clear, Partly Cloudy, Mostly Cloudy, Overcast |
| Stars visible | Binary (sigmoid) | Yes / No |
| Star density | Continuous (sigmoid) | 0.0 (none) to 1.0 (dense star field) |
| Moon visible | Binary (sigmoid) | Yes / No |

Additional metadata features beyond those used by the roof classifier:

| Feature | Description |
|---------|-------------|
| Moon illumination | Moon phase (0–100%) |
| Moon is up | Whether the moon is above the horizon |

---

## Overlay Tokens

When ML analysis is enabled, the following tokens become available for use in text overlays (see [Overlay Tokens](Overlay-Tokens)):

| Token | Example Value |
|-------|---------------|
| `{ROOF_STATUS}` | Open (95%) |
| `{SKY_CONDITION}` | Clear (87%) |
| `{STARS_VISIBLE}` | Yes |
| `{STAR_DENSITY}` | High (0.85) |

If the roof is closed, sky-related tokens display "N/A" since the sky is not visible.

---

## Integration Points

The ML models feed into several other features:

### Live Monitoring Metadata

When ML is enabled, the Live Monitoring tab shows roof status and sky condition below the standard camera metadata, colour-coded by result (green for Open/Clear, red for Closed/Poor).

### ASCOM Safety File (NINA Integration)

PFR Sentinel can write the roof status to a text file that NINA's GenericFile safety monitor watches. This allows NINA to automatically pause or abort a sequence when the roof closes.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable ASCOM Safety File | Off | Write roof status to file |
| File Path | `%LOCALAPPDATA%\PFRSentinel\RoofStatusFile.txt` | Location NINA monitors |
| Min Confidence | 0.7 (70%) | Only write if model confidence meets this threshold |

File format:

```
Roof Status: OPEN
Confidence: 95%
Sky Condition: Clear (87%)
Updated: 2026-03-30 22:45:30
```

NINA GenericFile monitor configuration:
- Preamble: `Roof Status:`
- Safe trigger: `OPEN`
- Unsafe trigger: `CLOSED`

If confidence is below the minimum threshold, the file is not updated — the previous status remains until a confident prediction is available.

### Timelapse Roof-Open Mode

The [Timelapse](Timelapse) tab includes a "Roof Open (Beta)" recording window mode that uses the roof classifier to start and stop recording:

- Recording begins when the roof is detected as Open
- Recording pauses when the roof is detected as Closed
- The video file continues across multiple open/closed transitions within a session (no separate files)
- ML Models must be enabled for this mode to function

---

## Runtime

Models are stored in ONNX format and loaded by ONNX Runtime at startup. If ONNX Runtime is not available, the system falls back to PyTorch (`.pth` files in the same directory).

ONNX Runtime is the preferred backend for production because it has a smaller footprint than a full PyTorch installation and provides consistent inference performance.

Model initialisation is lazy — the first frame after enabling ML may not have predictions available while the models load. Subsequent frames process immediately.

---

## Training Data

The models were trained on a dataset of 11,494 files (2,664 JPG images, 5,792 FITS calibration frames, 3,038 JSON metadata files) collected from the pier camera and all-sky camera. Of the 3,038 calibration files, 1,948 have been manually labelled.

### Label Breakdown

**Roof Status** (1,948 labelled samples):

| Label | Count |
|-------|------:|
| Closed | 1,092 |
| Open | 856 |

**Sky Condition** (1,948 labelled samples):

| Condition | Count |
|-----------|------:|
| Clear | 1,128 |
| Partly Cloudy | 288 |
| Mostly Clear | 243 |
| Mostly Cloudy | 101 |
| Unknown | 97 |
| Overcast | 91 |

**Stars Visible** (1,948 labelled samples):

| Label | Count |
|-------|------:|
| Visible | 988 |
| Not visible | 960 |

**Moon Visible** (1,948 labelled samples):

| Label | Count |
|-------|------:|
| Not visible | 1,532 |
| Visible | 416 |

**Time Period** (1,948 labelled samples):

| Period | Count |
|--------|------:|
| Night | 1,343 |
| Morning | 263 |
| Evening | 136 |
| Afternoon | 126 |
| Dawn | 56 |
| Dusk | 24 |

### Ground Truth Sources

Each calibration JSON records labels alongside automated metadata from multiple sources:

- NINA API for roof state (open/closed)
- OpenWeatherMap API for cloud cover, humidity, pressure, and conditions
- All-sky camera snapshots for independent visual verification
- Moon phase and position (calculated via astral)
- Manual labelling for sky condition, star visibility, star density, and moon visibility

The sky classifier was trained on both pier camera and all-sky camera images for a larger and more diverse dataset, but validated exclusively on pier camera images to ensure real-world accuracy on the target hardware.

---

## Community Data Contribution

An opt-in programme allows users to contribute anonymous training data to improve model accuracy across different camera setups and observatories.

### How It Works

1. Enable "ML Data Contribution" in the [Image Processing](Image-Processing) tab
2. PFR Sentinel automatically collects one sample every 30 minutes during capture
3. Samples are stored locally in `%LOCALAPPDATA%\PFRSentinel\ml_contribution\`
4. When ready, export a ZIP archive and upload via the provided Google Form
5. Collection pauses automatically at 500 samples (~42 MB)

### What Each Sample Contains (~85 KB)

- **FITS image**: 256x256 luminance-only, float32 (~80 KB)
- **Calibration JSON**: Metadata and statistics (~5 KB)

### Calibration Data Collected

| Field | Description |
|-------|-------------|
| Camera name | Model identifier (e.g. ZWO ASI676MC) |
| Exposure, gain, bit depth | Capture parameters |
| Luminance statistics | Median, percentiles, standard deviation |
| Spatial analysis | Corner-to-center brightness ratio |
| Time context | Time period (no GPS coordinates) |
| Moon phase and visibility | Lunar context |
| Roof state | From NINA if available |
| Weather conditions | From OpenWeatherMap if configured |

### What Is Not Collected

- GPS coordinates or precise location
- File paths or directory names
- All-sky camera URLs
- Any personally identifiable information

All data is anonymised before storage. The anonymisation step removes paths, coordinates, and location names from the calibration JSON.

---

## Development Phases

| Phase | Status | Description |
|-------|--------|-------------|
| Phase 1 | Complete | Roof open/closed classifier (100% accuracy) |
| Phase 2 | Complete | Sky conditions classifier (85.3% sky, 91.2% stars, 100% moon) |
| Phase 3 | Complete | Integration into application with dev mode, calibration data collection |
| Phase 4 | Future | Stretch recipe prediction — automatic MTF parameter selection based on scene classification |
