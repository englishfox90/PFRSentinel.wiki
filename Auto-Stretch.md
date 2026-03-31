# Auto Stretch (MTF)

The auto-stretch feature applies a Midtone Transfer Function to normalise the histogram of each captured frame. This is the primary tool for making faint astronomical detail visible in images that have a narrow dynamic range — typical of short-exposure all-sky camera frames.

The stretch pipeline runs after resize and brightness/saturation adjustments but before overlays are composited.

---

## Pipeline Steps

The stretch runs in a fixed order. Each step can be independently configured.

### 1. Input Normalisation

The image is converted from 8-bit or 16-bit integer to 32-bit float in the 0.0–1.0 range. All subsequent calculations operate in this normalised space. The final output is converted back to 8-bit for saving.

### 2. Brightness Check

The current median brightness is measured using a luminance formula:

```
luminance = 0.299 * R + 0.587 * G + 0.114 * B
```

If the median already exceeds `target_median + 0.1`, the stretch is skipped entirely. This prevents daytime or already-bright images from being over-processed.

### 3. Dark Scene Channel Normalisation

For very dark frames (median below the **Dark Threshold**), the R, G, and B channel medians are equalised using a luminance-weighted approach. This corrects the purple or magenta colour cast that commonly appears in dark exposures.

The correction is applied at 50% strength — full equalisation would over-correct and introduce new colour casts.

This step only runs when **Dark Scene Color Fix** is enabled and the image median falls below the configured threshold.

### 4. Shadow Clipping (MAD)

Shadow clipping determines where the black point should be set. It uses the Median Absolute Deviation (MAD), which is more robust than standard deviation for astrophotography because it is less affected by outliers like hot pixels and bright stars.

The shadow clip point is calculated as:

```
shadow_clip = median - shadow_aggressiveness * MAD
```

A safety clamp prevents clipping more than 80% of the median value. The MAD is floored at 0.001 to prevent division by zero on uniform images.

| Aggressiveness | Behaviour |
|----------------|-----------|
| 1.5 | Aggressive — clips more shadow noise, but may lose faint detail |
| 2.8 (default) | Balanced — standard for most all-sky images |
| 4.0 | Gentle — preserves more shadow detail, but retains more noise |

In **linked channel mode**, the same clip point is applied to all three channels. In **per-channel mode**, each channel is clipped independently using its own median and MAD — this can cause frame-to-frame colour shifts and is generally not recommended for time-lapse sequences.

### 5. Black Preservation

When **Preserve Blacks** is enabled, the clipping step uses a three-zone approach instead of a hard cutoff:

| Zone | Range | Behaviour |
|------|-------|-----------|
| True black | Below the 1st percentile | Mapped to 0.0 (pure black) |
| Transition | Between true black and the clip point | Blended smoothly using a smoothstep function: `t = t * t * (3 - 2 * t)` |
| Normal | Above the clip point | Standard clipping and rescaling |

This prevents the washed-out blacks that a simple linear clip produces, while still allowing the stretch to lift faint detail in the transition zone.

When disabled, a hard clip is applied: everything below the clip point becomes black, everything above is rescaled linearly.

### 6. Midtone Transfer Function

The MTF is the core of the stretch. It remaps pixel values using a non-linear curve that lifts midtones while preserving highlights and shadows:

```
MTF(x, m) = (m - 1) * x / ((2 * m - 1) * x - m)
```

Where `x` is the pixel value (0.0–1.0) and `m` is the midtone balance parameter. The algorithm solves for `m` by comparing the current image median to the **Target Median** setting.

| Target Median | Result |
|---------------|--------|
| 0.10 | Dark — only the brightest features are visible |
| 0.25 (default) | Balanced — good visibility of detail without blown highlights |
| 0.50 | Bright — strong lift, may desaturate colours and wash out faint structure |

If the midtone calculation would require dividing by near-zero, the function returns the identity (m = 0.5) and the image passes through unchanged.

### 7. SCNR (Green Removal)

Subtractive Chromatic Noise Reduction removes green colour cast caused by airglow or light pollution. For each pixel:

```
corrected_G = min(G, (R + B) / 2)
```

The original and corrected green channels are then blended according to the **Green Removal** percentage. At 0% (default), no correction is applied. At 100%, the full SCNR formula is used.

SCNR runs after the MTF stretch, where colour casts are most visible.

### 8. Saturation Boost

The stretch process tends to dilute colour saturation. The **Saturation Boost** setting applies a post-stretch saturation multiplier to compensate:

| Value | Effect |
|-------|--------|
| 1.0x | No boost (colours may appear muted after stretch) |
| 1.5x (default) | Moderate compensation — restores natural colour appearance |
| 2.0x | Strong boost — vivid colours, risk of oversaturation |

---

## Settings Reference

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Enable Auto Stretch | Toggle | Off | Master toggle for the entire MTF pipeline. |
| Target Median | 0.1–0.5 | 0.25 | Desired brightness after stretch. |
| Linked Channels | Toggle | On | Apply the same stretch to all RGB channels. Per-channel mode stretches each independently. |
| Preserve Blacks | Toggle | On | Use smoothstep transition instead of hard black clipping. |
| Dark Scene Color Fix | Toggle | On | Equalise channel medians in dark frames to prevent colour casts. |
| Dark Threshold | 0.01–0.15 | 0.05 | Median brightness below which the dark scene fix activates. |
| Shadow Aggressiveness | 1.5–4.0 | 2.8 | MAD multiplier for shadow clip point. Lower values clip more aggressively. |
| Saturation Boost | 1.0x–2.0x | 1.5x | Post-stretch saturation multiplier. |
| Green Removal (SCNR) | 0–100% | 0% | Strength of green cast removal. |

---

## Tips

- **Linked channels** is strongly recommended for timelapse sequences. Per-channel mode can produce visible colour shifts between frames as sky conditions change.
- If dark frames appear purple or magenta, enable **Dark Scene Color Fix** and lower the **Dark Threshold** if needed.
- **Shadow Aggressiveness** is the most impactful parameter for noise control. Start at 2.8 and adjust based on your camera's noise characteristics.
- **SCNR** is most effective on Bortle 5+ skies where sodium and LED light pollution produce a green tint. It has no effect on images without green excess.
- A **Target Median** above 0.4 will lift nearly everything into the upper half of the histogram. This makes faint structure visible but at the cost of contrast and colour fidelity.
