# PFR Sentinel

PFR Sentinel is a live camera monitoring and image overlay system designed for observatories. It captures images — either from a watched directory or directly from a ZWO ASI camera — applies processing, overlays, and auto-stretch, then distributes the result through multiple output channels simultaneously. Built for 24/7 unattended operation on Windows.

---

## How It Works

Every capture cycle follows the same pipeline:

1. A new frame arrives (from a watched folder or from the camera sensor)
2. Image processing is applied: resize, brightness/saturation adjustments, auto-stretch (MTF)
3. ML models optionally classify roof status and sky conditions
4. Text, image, and compass overlays are composited onto the frame
5. The processed image is pushed to all active output channels
6. If timelapse recording is enabled, the frame is fed to the video encoder

All outputs can run simultaneously, and the pipeline runs unattended for days at a time.

---

## Capture Modes

**Directory Watch** monitors a folder for new images written by any capture software (NINA, SharpCap, or anything else). PFR Sentinel detects each file as it lands, reads any associated sidecar metadata, processes the image, and moves on.

**ZWO Camera** captures directly from a connected ZWO ASI camera via the ASI SDK. This mode supports auto-exposure, gain control, white balance (auto, manual, or gray world), scheduled capture windows, RAW16 mode, and per-camera settings profiles.

---

## Output Channels

| Channel | Description |
|---------|-------------|
| File | Saves each processed frame to a configured output directory in JPG or PNG format |
| Web Server | Serves the latest frame at `/latest` and camera/session metadata at `/status` (JSON) |
| Discord | Posts periodic images with weather embeds to a webhook channel, with optional error and start/stop notifications |

---

## Application Layout

The interface is organised into ten tabs, accessible from the navigation rail on the left edge of the window:

| Tab | Purpose |
|-----|---------|
| [Live Monitoring](Live-Monitoring) | Real-time image preview, capture metadata, and ML status |
| [Capture](Capture-Settings) | Select capture mode and configure camera/directory parameters |
| [Output](Output-Settings) | Configure file output, web server, Discord integration, and storage cleanup |
| [Image Processing](Image-Processing) | Resize, brightness, saturation, auto-stretch (MTF), ML models, and data contribution |
| [Overlays](Overlay-Settings) | Create and edit text, image, and compass overlays with live preview |
| [All-Sky](All-Sky-Overlay) | Astronomical overlay with constellation lines, deep-sky objects, planets, and auto-calibration |
| [Timelapse](Timelapse) | Daily timelapse video recording with ffmpeg (camera mode only) |
| [Meteor Detection](Meteor-Detection) | Automatic meteor trail detection with logging, thumbnails, and exclusion zones |
| [Logs](Logs) | Application log viewer with level filtering and search |
| [Settings](Settings) | Theme, system tray, weather API, analytics, and update checking |

The top bar displays camera status, a start/stop capture button, and session indicators. The live monitoring panel remains visible on the left side while the right side shows the currently selected tab.

---

## Key Features

- **[Auto-stretch (MTF)](Auto-Stretch)**: Midtone transfer function with configurable target median, shadow handling, dark scene colour correction, and SCNR green removal
- **[Auto-exposure](Auto-Exposure)**: Two-phase algorithm with calibration, interpolation, and clipping prevention for hands-off brightness control
- **[ML scene classification](ML-Models)**: ONNX models for roof open/closed detection and sky condition analysis, with results available as overlay tokens
- **[Overlay token system](Overlay-Tokens)**: 40+ tokens for camera metadata, image statistics, weather data, ML predictions, and star detection metrics
- **Scheduled capture**: Time-based capture windows with support for overnight spans
- **[Weather integration](Weather-Setup)**: OpenWeatherMap data cached at 10-minute intervals, surfaced in overlays and Discord embeds
- **[Discord integration](Discord-Integration)**: Periodic image posts, event notifications, and timelapse video uploads via webhook
- **[All-sky overlay](All-Sky-Overlay)**: Real-time constellation lines, Messier/NGC labels, and planet positions projected onto fisheye frames with automatic lens calibration
- **[Meteor detection](Meteor-Detection)**: Automatic meteor trail detection using frame differencing, with thumbnails, JSONL logging, and user-trainable exclusion zones
- **Timelapse recording**: Daily H.264 video via ffmpeg with sunset/sunrise, fixed time, always-on, or roof-open window modes
- **[YouTube uploads](YouTube-Uploads)**: One-click upload of completed timelapse videos to a YouTube channel via the YouTube Data API
- **[Web server](Web-Server)**: HTTP endpoints for the latest image and session metadata, with ETag caching and CORS support
- **ASCOM integration**: ML roof status can be written to a file monitored by NINA's GenericFile safety monitor
- **Per-camera profiles**: Exposure, gain, white balance, and other settings stored independently for each connected camera
- **Auto cleanup**: Oldest-first or largest-first file deletion when output directory exceeds a configurable size limit

---

## System Requirements

- Windows 10 or later
- For ZWO camera mode: ASICamera2.dll (bundled or user-specified path)
- For timelapse: ffmpeg (installable via winget from the Timelapse tab)
- For weather overlays: free OpenWeatherMap API key

---

## Links

- [GitHub Repository](https://github.com/englishfox90/PFRSentinel)
- [Releases](https://github.com/englishfox90/PFRSentinel/releases)
