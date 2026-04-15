# All-Sky Overlay

The All-Sky Overlay annotates your fisheye camera frames with real-time astronomical labels — constellation lines and names, Messier and NGC deep-sky objects, planets, and the Moon. All positions are computed locally with no internet connection required. The overlay uses a fisheye lens calibration model to project sky coordinates onto your specific camera's image, so labels land accurately on the objects they identify.

---

## How It Works

Each frame passes through a rendering pipeline that projects catalogue positions onto the image:

1. **Calibration model** — a polynomial fisheye model maps altitude/azimuth coordinates to pixel positions for your specific camera and lens
2. **Coordinate conversion** — catalogue RA/Dec positions are converted to local altitude/azimuth using your observatory's latitude, longitude, and the frame timestamp
3. **Equipment avoidance** — a detection mask identifies open sky versus equipment shadows, preventing labels from being placed on obstructed areas
4. **Layer rendering** — each overlay layer (grid, constellations, deep-sky objects, planets) is composited in order with collision-free label placement
5. **Edge fading** — constellation lines fade smoothly near the edge of the sky circle rather than cutting off abruptly

The overlay never modifies your original image data — it composites annotations on top of the processed frame.

---

## Calibration

Before the overlay can place labels accurately, PFR Sentinel needs to learn how your fisheye lens maps the sky onto the sensor. This is handled by an automatic calibration system that improves over time.

### How Calibration Works

The calibrator detects stars in your camera frames and matches them against the Yale Bright Star Catalogue (~9,100 stars). By comparing where stars appear in the image with where they should be based on the time and your location, it solves for eight lens parameters including the optical centre, polynomial distortion coefficients, camera rotation, and axis tilt.

### Quality Levels

Calibration improves automatically as more frames are collected:

| Level | Requirements | Typical Accuracy | Description |
|-------|-------------|------------------|-------------|
| None | — | — | No calibration available. Overlay is disabled. |
| Preliminary | 1 clear frame, 8+ star matches | ~15–20 px | First usable calibration from a single image. Labels may be slightly offset. |
| Acceptable | 3+ frames over 5+ minutes, 30+ matches | ~12 px | Multi-image refinement. Good for general use. |
| Good | 10+ frames over 30+ minutes, 100+ matches | ~10 px | Extended refinement. Accurate label placement. |
| Excellent | 20+ frames over 60+ minutes | ~8 px | Best achievable accuracy for your setup. |

The current quality level is shown as a coloured badge at the top of the All-Sky tab.

### Calibrate Now

Click **Calibrate Now** to trigger an immediate calibration attempt using the most recent frame. This is useful when you first set up the overlay or after repositioning the camera. Under normal operation, calibration runs automatically in the background and you do not need to trigger it manually.

### Requirements for Good Calibration

- **Clear skies** — the calibrator needs to see stars. Cloudy frames are skipped automatically.
- **Correct location** — your observatory latitude and longitude must be set in the Weather settings. These are used for the coordinate conversion.
- **Correct time** — the frame timestamp must be accurate. If your capture software writes local time to image headers, set the **UTC Offset** to convert it (e.g. UTC-6 for CST, UTC+1 for CET).

The calibration model is saved to `%LOCALAPPDATA%\PFRSentinel\allsky_calibration.json` and loaded automatically on startup.

---

## Enabling the Overlay

Open the **All-Sky** tab from the navigation rail. Toggle the master **Enable** switch to activate the overlay. Individual layers can be enabled or disabled independently below.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable | Off | Master toggle for the entire all-sky overlay. |
| Max Objects | 15 | Maximum number of labelled objects across all layers combined. Set to 0 for unlimited. Keeps the overlay readable on crowded fields. |

---

## Constellations

Draws the 88 IAU constellation patterns as connected line figures with abbreviation labels (e.g. UMa, Ori, Cyg).

| Setting | Default | Description |
|---------|---------|-------------|
| Enable | On | Show constellation overlays. |
| Lines | On | Draw the stick-figure line patterns connecting stars. |
| Labels | On | Show the three-letter IAU abbreviation at the constellation centre. |
| Color | Blue (#4488FF) | Line and label colour. Choose from 10 preset colours. |

Constellations are only drawn when all of their line endpoints fall in clear sky — if any part of a constellation is behind equipment (mount, pier, building edge), the entire figure is hidden to avoid confusing partial drawings.

Lines that approach the edge of the fisheye sky circle fade out smoothly over the last 250 pixels.

---

## Messier Objects

Labels the 110 Messier catalogue objects (galaxies, nebulae, and star clusters) by their M-number (e.g. M31, M42, M45).

| Setting | Default | Description |
|---------|---------|-------------|
| Enable | On | Show Messier object labels. |
| Color | Orange (#FF8844) | Label colour. |

Only objects currently above 10 degrees altitude are shown.

---

## NGC / IC Objects

Labels objects from the NGC and IC deep-sky catalogues. This is a much larger catalogue (~14,000 objects) so a magnitude filter is provided to control density.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable | Off | Show NGC/IC object labels. |
| Max Magnitude | 8.0 | Only show objects brighter than this visual magnitude. Lower values show fewer, brighter objects. Range: 5–12. |
| Color | Green (#88FF44) | Label colour. |

Objects that also have a Messier designation are automatically skipped to avoid duplicate labels.

---

## Planets and Moon

Labels the positions of the visible planets and the Moon. Each body is drawn in a distinct colour.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable | On | Show planet and Moon labels. |
| Color | Per-body defaults | Each planet has its own colour (e.g. Mars is red, Jupiter is amber, Neptune is blue). |

Planet positions are computed using truncated VSOP87 orbital elements (Meeus Astronomical Algorithms). Accuracy is 1–5 arcminutes depending on the body, which is more than sufficient for overlay placement. No internet connection or external ephemeris is needed.

### Default Planet Colours

| Body | Colour |
|------|--------|
| Mercury | Grey |
| Venus | Pale yellow |
| Mars | Red-orange |
| Jupiter | Amber |
| Saturn | Light amber |
| Uranus | Cyan |
| Neptune | Deep blue |
| Moon | Warm white |

---

## Coordinate Grid

An optional altitude/azimuth reference grid for orientation. All grid elements are disabled by default.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable | Off | Master toggle for the coordinate grid. |
| Horizon Circle | Off | Draw the horizon ring at 0 degrees altitude. |
| Altitude Rings | Off | Draw concentric rings at regular altitude intervals. |
| Altitude Step | 30 degrees | Spacing between altitude rings. |
| Azimuth Lines | Off | Draw radial lines from zenith to horizon at compass bearings. |
| Cardinal Labels | Off | Label the cardinal directions (N, E, S, W) at the horizon. |
| Color | Dark green (#336633) | Grid line and label colour. |

---

## Label Placement

All layers share a collision avoidance system. When two labels would overlap, the dimmer or lower-priority object is hidden. Priority order from highest to lowest: planets, Messier, NGC. Combined with the **Max Objects** limit, this keeps the overlay legible even when many objects are above the horizon.

Labels are never placed on areas identified as equipment shadow (mount, pier, building edge). This is determined automatically from the brightness pattern in the frame.

---

## Tips

- **Start with defaults and calibrate first.** Enable the overlay, ensure your location is set in Weather settings, and let a few minutes of clear-sky frames run. The calibration badge will progress from None through Preliminary to Acceptable.
- **Use Max Objects to control clutter.** The default of 15 works well for most setups. Increase it on nights with minimal equipment obstruction, or reduce it if labels overlap too much.
- **Enable NGC cautiously.** The NGC catalogue is large. Start with a low max magnitude (6 or 7) and increase only if you want a denser overlay.
- **Check UTC Offset** if labels appear offset from their actual positions by a consistent amount. A wrong UTC offset shifts all positions east or west.
- **Reposition and recalibrate** if you physically move the camera. The saved calibration model is specific to the camera's exact position and orientation. Click Calibrate Now after any physical adjustment.
