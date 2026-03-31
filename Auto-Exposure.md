# Auto Exposure

The auto-exposure system adjusts camera exposure duration to maintain a target brightness level. It operates in two phases: an initial calibration when capture starts, followed by ongoing frame-by-frame adjustments during the session.

Auto-exposure only applies in ZWO Camera capture mode. Gain is set during calibration and remains fixed for the duration of the session.

---

## Phase 1: Calibration

When capture starts with auto-exposure enabled, a calibration loop runs before normal image processing begins. The loop takes up to 15 attempts to converge on the target brightness.

### Each Calibration Step

1. A frame is captured at the current exposure setting
2. The raw sensor data is read and converted to a numpy array
3. If the camera is in RAW16 mode, values are scaled to 8-bit range (divided by 256)
4. Brightness is measured using the configured algorithm (see below)
5. The exposure/brightness pair is recorded in a history table
6. A new exposure is calculated and the loop repeats

### Brightness Measurement

Three algorithms are available for measuring frame brightness:

| Algorithm | Method | Best For |
|-----------|--------|----------|
| Mean | Average of all pixel values | General use, but sensitive to outliers |
| Median | Middle value of all pixels | More robust to hot pixels and bright stars |
| Percentile (default) | 75th percentile of pixel values | Most robust — ignores both hot pixels and large dark regions |

The percentile algorithm (default, 75th percentile) is preferred for astrophotography because it is least affected by the bimodal brightness distribution typical of star field images (mostly dark sky with scattered bright stars).

### Exposure Calculation

The algorithm uses two strategies to determine the next exposure:

**Direct scaling** — If no prior history is available, the new exposure is estimated proportionally:

```
new_exposure = current_exposure * (target_brightness / actual_brightness)
```

**Interpolation** — If multiple exposure/brightness pairs have been recorded, the algorithm interpolates between known data points to calculate the exact exposure needed for the target brightness. This converges faster than direct scaling because it accounts for the camera's non-linear response.

Exposure changes are step-limited using exponential stepping to prevent large overshoots, particularly when transitioning from very dark to very bright scenes.

### Stall Detection

If brightness changes by less than 0.5 between consecutive frames, the calibration loop exits early. This prevents infinite looping on uniform scenes (e.g. a closed dome or lens cap) where no exposure adjustment will produce the target brightness.

### Exposure Limits

The calculated exposure is clamped to the **Max Exposure** setting. If the algorithm determines that the required exposure exceeds this limit, calibration stops and the image will be underexposed. There is no automatic gain increase to compensate — gain remains at the configured value.

---

## Phase 2: Ongoing Adjustment

After calibration completes, the system establishes a baseline brightness from the calibrated frame. During normal capture, each frame's brightness is compared against this baseline.

If the measured brightness drifts from the baseline, the exposure is adjusted using the same proportional scaling as the calibration phase. Adjustments are conservative to avoid oscillation between frames.

### Scene Change Detection

If brightness changes by more than 20% between consecutive frames, the system treats this as a scene change (e.g. clouds rolling in, dome rotation, sunrise). This may trigger a faster adjustment response rather than the gradual convergence used for slow drift.

---

## Clipping Prevention

When **Clipping Prevention** is enabled, the system monitors the proportion of pixels near the sensor maximum (above the **Clipping Threshold**, default 245 out of 255).

If significant clipping is detected, the exposure is reduced even if the overall brightness is below target. This prevents highlight blowout on bright stars and the moon.

The clipping threshold is shown as a red dashed line on the Live Monitoring histogram when auto-exposure is active.

---

## Settings Reference

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Enable Auto Exposure | Toggle | Off | Activates the auto-exposure system. |
| Target Brightness | 20–200 | 100 | Target pixel brightness (8-bit scale, 0–255). 100 is roughly middle grey. |
| Max Exposure | 0.1–3600 s | 30 s | Upper limit for exposure duration. The algorithm will not exceed this value. |

### Advanced (internal defaults, not exposed in UI)

| Parameter | Default | Description |
|-----------|---------|-------------|
| Brightness algorithm | Percentile (75th) | Method used to measure frame brightness. |
| Clipping threshold | 245 | Pixel value above which a pixel is considered clipped. |
| Scene change threshold | 20% | Brightness change that triggers scene change handling. |
| Max calibration attempts | 15 | Maximum iterations in the calibration loop. |

---

## Interaction With Other Features

- **Histogram indicators**: When auto-exposure is active, the Live Monitoring histogram shows the target brightness (yellow dashed line) and clipping threshold (red dashed line).
- **Scheduled capture**: Auto-exposure calibration runs each time capture starts or resumes after a scheduled pause.
- **RAW16 mode**: Brightness measurement accounts for the wider bit depth by scaling to 8-bit before comparison.
- **Timelapse**: Exposure changes between frames are visible in timelapse playback as gradual brightness shifts. The step-limiting prevents jarring jumps.

---

## Tips

- A **Target Brightness** of 100 works well for most all-sky cameras. Lower values (50–80) are better for preserving star colour and avoiding sky glow washout.
- Set **Max Exposure** based on your image cadence requirements. For a 5-second capture interval, a max exposure of 4 seconds leaves time for readout and processing.
- If calibration consistently hits the max exposure limit without reaching target brightness, either increase the limit, increase gain, or accept a darker image.
- Auto-exposure works best with consistent framing. Dome rotations or large obstructions entering the field of view will trigger scene change adjustments.
