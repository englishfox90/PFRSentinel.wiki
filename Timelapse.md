# Timelapse

The Timelapse tab configures daily timelapse video recording. This feature is only available in ZWO Camera capture mode — when Directory Watch mode is active, the panel displays a notice and all controls are disabled.

Timelapse recording requires ffmpeg. If ffmpeg is not detected on the system, the panel shows an installation card instead of the recording settings.

---

## ffmpeg Installation

If ffmpeg is not found in the system PATH, the panel offers two installation options:

| Option | Description |
|--------|-------------|
| Install via winget | Installs ffmpeg using the Windows Package Manager. A progress bar is shown during installation. |
| Download manually | Opens the ffmpeg download page (ffmpeg.org) in the default browser. |

After installation, the panel refreshes automatically (checked every 5 seconds) and switches to the recording settings view.

---

## Enable Timelapse

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Timelapse | Off | Activates timelapse recording. All settings below are disabled until this is turned on. |

---

## Recording Window

The recording window determines when frames are captured for the timelapse video.

| Mode | Description |
|------|-------------|
| Sunset / Sunrise | Automatically records between twilight boundaries. The location used for calculation is taken from the weather settings (latitude/longitude). |
| Fixed Times | Records between user-specified start and end times. Overnight spans (e.g. 18:00 to 06:00) are supported. |
| Always On | Records every frame regardless of time. |
| Roof Open (Beta) | Records while the ML roof classifier reports the roof as open. Requires ML Models to be enabled in the Image Processing tab. Recording will not start if ML is disabled or no frame has been processed yet. |

### Sunset / Sunrise Options

| Setting | Default | Description |
|---------|---------|-------------|
| Twilight Depth | Astronomical (darkest) | Defines the twilight boundary: Astronomical, Nautical, Civil, or Sunset/Sunrise. Astronomical twilight gives the widest recording window. |

### Fixed Times Options

| Setting | Default | Description |
|---------|---------|-------------|
| Start Time | 18:00 | Start of the recording window (24-hour format). |
| End Time | 06:00 | End of the recording window. |

---

## Frame and Quality

| Setting | Options | Default | Description |
|---------|---------|---------|-------------|
| Playback Speed | 1–60 fps | 24 fps | Frame rate of the output video. Higher values produce faster playback. |
| Output Resolution | Original, 1920, 1440, 1280, 720 px | 1920 px | Longest side of the output video is scaled to this value. "Original" uses the full captured resolution. |
| Video Quality | Efficient / Balanced / High quality / Maximum | Balanced | H.264 encoding quality. Higher quality produces larger files. |
| Include Overlays in Video | Toggle | Off | When enabled, text and image overlays are baked into each timelapse frame. Note that overlay text will cycle visibly at the playback frame rate. |

---

## Playback Speed Calculator

A convenience tool for estimating the relationship between session length and output video duration. Adjusting the duration slider shows the calculated FPS required to achieve that video length for a given session duration.

---

## Output

Completed timelapse videos are saved to the configured output directory with a timestamped filename. If Discord posting of timelapse videos is enabled in Output Settings, the video is uploaded to the webhook (up to 8 MB file size limit).

Completed videos can also be uploaded to YouTube. See [YouTube Uploads](YouTube-Uploads) for setup.

---

## Notes

- Video encoding runs in a background thread after the recording window closes (or when capture is stopped).
- The timelapse writer uses ffmpeg's stdin pipe for frame input, avoiding temporary files on disk.
- The navigation rail shows a badge on the Timelapse tab when recording is active.
