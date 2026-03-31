# Output Settings

The Output Settings tab configures where processed images are delivered. All three output channels can run simultaneously.

---

## File Output

| Setting | Default | Description |
|---------|---------|-------------|
| Output Directory | — | Destination folder for processed images. Selected via a browse dialog. |
| Filename | latestImage | Base filename for output files. The configured format extension is appended automatically. |
| Format | jpg | Output image format: `jpg` or `png`. |
| JPG Quality | 85 | JPEG compression quality (1–100). Only applicable when format is set to JPG. |

---

## Web Server

An HTTP server that serves the latest processed image and session metadata.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Web Server | Off | Starts or stops the built-in HTTP server. |
| Host | 127.0.0.1 | IP address to bind the server to. Use `0.0.0.0` to accept connections from other machines on the network. |
| Port | 8080 | TCP port for the server. |
| Image Path | /latest | URL path that serves the most recent processed image. |

The server also exposes a `/status` endpoint that returns JSON metadata about the current session (camera info, exposure, gain, timestamps, image count, etc.).

---

## Discord Integration

Posts images and status updates to a Discord channel via webhook.

### Core Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Discord Alerts | Off | Activates the Discord integration. |
| Webhook URL | — | Discord webhook URL. Displayed as a password field with a show/hide toggle. Obtained from Discord Server Settings > Integrations. |

### Notification Options

| Setting | Default | Description |
|---------|---------|-------------|
| Post Errors | Off | Send error messages to the Discord channel. |
| Post Start/Stop | Off | Send a message when capture starts or stops. |
| Post Timelapse Video | Off | Upload the completed timelapse video (up to 8 MB, camera mode only). |

### Periodic Updates

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Periodic Updates | Off | Post a status update at regular intervals. |
| Interval | 60 min | Time between updates (30–1440 minutes). A random offset of up to 5 minutes is applied each cycle to avoid exact scheduling. |
| Include Latest Image | Off | Attach the most recent processed image to periodic update posts. |

### Appearance

| Setting | Default | Description |
|---------|---------|-------------|
| Embed Color | #0EA5E9 (cyan) | Colour used for Discord embed borders. Selected via a colour picker. |

### Testing

The **Test Webhook** button sends a test message to the configured webhook URL and reports success or failure with a status label.

---

## Storage Cleanup

Automatic disk space management for the output directory.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Auto Cleanup | Off | Activates automatic file deletion when storage exceeds the configured limit. |
| Max Size | 10 GB | Maximum total size of files in the output directory (0.1–1000 GB). |
| Strategy | oldest | Deletion priority: `oldest` removes the oldest files first; `largest` removes the largest files first. |

Only files are deleted — folders are never removed by the cleanup process.

---

## Notes

- All settings save immediately on change.
- The web server starts and stops automatically when the toggle is changed.
- Discord webhook tests run asynchronously and update the status label when complete.
