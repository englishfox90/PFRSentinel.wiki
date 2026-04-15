# Meteor Detection

The Meteor Detection feature automatically identifies meteor trails in all-sky camera frames using frame differencing and line detection. When a meteor is detected, PFR Sentinel logs the event, saves an annotated thumbnail, and displays it in the Recent Detections gallery. This feature is only active during ZWO Camera capture mode.

---

## How It Works

Each incoming frame is compared against the previous frame. Static features (stars, equipment, clouds) cancel out in the difference image, leaving only transient events like meteors. The detector then searches for straight-line trails in the difference image using a multi-stage pipeline:

1. **Frame differencing** — subtracts consecutive frames to isolate moving objects
2. **Sky circle masking** — restricts detection to the circular sky region of the fisheye lens, ignoring equipment and frame edges
3. **Edge detection and cleanup** — Canny edge detection with morphological operations to sharpen candidate trails
4. **Cloud masking** — large bright blobs (clouds, nebulae) are identified and excluded
5. **Exclusion zones** — user-marked false positive regions are blacked out
6. **Line detection** — Hough transform identifies straight-line segments meeting the minimum length
7. **Validation** — optional strict mode rejects axis-aligned artifacts and checks trail brightness
8. **Speed filtering** — angular velocity is checked to distinguish meteors from slower-moving planes and satellites

---

## Enabling Detection

Open the **Meteor Detection** tab from the navigation rail. Toggle **Enable Detection** to start analysing frames. Detection runs on every captured frame in the background without affecting capture performance.

---

## Detection Settings

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Min Trail Length | 100 px | 10–500 | Minimum pixel length for a line to count as a meteor. Higher values reduce false positives but may miss faint or distant meteors. |
| Adaptive Sensitivity | On | — | Automatically computes the difference threshold from the sky noise level in each frame. Recommended for most conditions. |
| Fixed Diff Threshold | 25 | 5–100 | Manual pixel brightness threshold for frame differencing. Only used when Adaptive Sensitivity is turned off. Lower values are more sensitive but noisier. |
| Detection Cooldown | 30 sec | 0–300 | Minimum time between detection events. Prevents the log from being flooded during meteor showers or periods of high activity. |

---

## Multi-Frame Confirmation

When enabled, the detector requires a trail to appear consistently across multiple consecutive frames before reporting it. This significantly reduces false positives at the cost of potentially missing very brief events.

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Multi-Frame Confirmation | Off | — | Require trail consistency across frames before confirming a detection. |
| Min Confirm Frames | 2 | 2–10 | Number of frames the trail must appear in before it is reported. |

**Important:** Multi-frame confirmation works best with short exposures (under 2 seconds). With long exposures, a meteor may only appear in a single frame and be discarded by the confirmation requirement.

---

## Logging Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Save Detection Log | On | Appends each detection event to a JSONL log file with timestamp, filename, detection count, and trail coordinates. |
| Log File | *(auto)* | Path to the log file. Leave blank to use the default location (`%LOCALAPPDATA%\PFRSentinel\meteor_detections.jsonl`). |
| Save Annotated Images | Off | Saves a full-frame copy of each detection with green lines highlighting the detected trails. |
| Annotated Image Dir | *(blank)* | Directory for annotated full-frame images. Leave blank to disable. |

Detection thumbnails (300 x 300 pixel crops centred on each trail) are always saved to `%LOCALAPPDATA%\PFRSentinel\meteor_thumbnails` regardless of the logging settings above.

---

## Session Status

The bottom of the Detection Settings section shows live session counters:

| Counter | Description |
|---------|-------------|
| Frames Analysed | Total frames processed since capture started |
| Meteors Detected | Total confirmed detections this session |
| Last Detection | Timestamp of the most recent detection event |

These counters reset when capture is stopped.

---

## Recent Detections

Up to 10 recent detection events are displayed as thumbnail cards. Each card shows:

- A 300 x 300 pixel annotated crop of the trail
- The detection timestamp
- The number of trails detected and the length of the longest trail

### Rejecting False Positives

Each detection card has a **Not a Meteor** button. Clicking it:

1. Creates a permanent **exclusion zone** around the detection coordinates (with 80 px padding)
2. Removes the detection from the gallery and deletes its thumbnail
3. Saves the exclusion zone to your configuration

All future frames will skip detection in that region. This is useful for masking fixed sources of false positives such as telescope mounts, antenna masts, or tree branches that move in the wind.

Exclusion zones persist across sessions and are stored in your configuration file. To clear all exclusion zones, reset the meteor configuration from Settings.

---

## Roof Gate

If ML Models are enabled and the roof classifier reports the roof as **Closed**, meteor detection is automatically paused. This prevents false detections caused by the roof surface or indoor lighting. Detection resumes when the roof is reported as open or when the ML status is unknown.

---

## Tips

- **Start with the defaults.** The out-of-the-box settings (100 px min length, adaptive sensitivity, 30 sec cooldown) work well for most all-sky setups.
- **Increase min trail length** if you see frequent false positives from equipment edges or tree branches. A value of 150 px eliminates most mount-related artifacts.
- **Use exclusion zones** for persistent trouble spots rather than raising the detection threshold globally.
- **Check annotated images** after your first few sessions to verify detection quality before relying on the log for science.
- **Short exposures help** if you enable multi-frame confirmation. Exposures under 2 seconds give the best chance of catching a trail across multiple frames.
