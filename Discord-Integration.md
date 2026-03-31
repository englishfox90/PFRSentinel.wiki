# Discord Integration

PFR Sentinel can post images, status updates, and notifications to a Discord channel using webhooks. All Discord functionality is configured in the [Output Settings](Output-Settings) tab.

---

## Setup

1. In Discord, open **Server Settings > Integrations > Webhooks**
2. Create a new webhook and assign it to the desired channel
3. Copy the webhook URL
4. Paste it into the **Webhook URL** field in PFR Sentinel's Output Settings
5. Click **Test Webhook** to verify the connection

The webhook URL is sensitive — anyone with the URL can post to your channel. PFR Sentinel stores it in the local configuration file and displays it as a password field in the UI.

---

## Message Types

### Event Notifications

Event-driven messages are posted when specific things happen during a session.

| Event | Setting | When It Posts |
|-------|---------|---------------|
| Capture started | Post Start/Stop | When the user starts a capture session |
| Capture stopped | Post Start/Stop | When capture is stopped (manually or by schedule) |
| Application startup | Post Start/Stop | When PFR Sentinel launches with Discord enabled |
| Application shutdown | Post Start/Stop | When PFR Sentinel exits |
| Error | Post Errors | When an error occurs during capture or processing. Message text is truncated to 1000 characters. |
| Timelapse complete | Post Timelapse Video | When a timelapse video finishes encoding (camera mode only) |

### Periodic Updates

When enabled, periodic updates post a status message at a configurable interval (30–1440 minutes, default 60). A random offset of up to 5 minutes is applied to each cycle to avoid posting at exact intervals.

If **Include Latest Image** is enabled, the most recent processed image is attached to the periodic update.

---

## Image Handling

When an image is attached to a message (periodic update or other), PFR Sentinel processes it before uploading:

1. The image is opened and its dimensions are checked
2. If the height exceeds 750 pixels, the image is resized proportionally (aspect ratio preserved)
3. The image is converted to JPEG at quality 85
4. If the resulting file exceeds 1 MB, the image is skipped and a text-only message is posted instead with a note about the file size

Images are embedded inline in the Discord message using the `attachment://` URL scheme, so they appear directly in the channel rather than as a download link.

---

## Video Handling

When a timelapse video is posted, it is uploaded as a multipart form attachment:

- Maximum file size: 8 MB (Discord free tier limit for webhook uploads)
- Format: MP4 (H.264)
- Upload timeout: 120 seconds (longer than the standard 10-second timeout for text messages)
- Discord renders the video as an inline player in the channel

If the video exceeds 8 MB, a text-only message is posted with the file size noted. The video file remains in the output directory for manual sharing.

---

## Embed Formatting

All messages use Discord's embed format:

| Element | Description |
|---------|-------------|
| Title | Message summary |
| Description | Detailed content |
| Colour | Configurable embed border colour (default: cyan #0EA5E9) |
| Footer | Severity icon and level (INFO, WARNING, ERROR, SUCCESS) |
| Timestamp | UTC time in ISO format |

The bot username defaults to the application name and can be overridden in configuration. A custom avatar URL can also be set (must be HTTPS).

---

## Rate Limiting

Discord applies rate limits to webhook requests. PFR Sentinel handles this automatically:

- If a 429 (Too Many Requests) response is received, the `retry_after` value from the response is respected
- Failed requests are retried with exponential backoff: 1 second, 4 seconds, 16 seconds
- If all retries fail, the message is dropped and an error is logged

The periodic update jitter (up to 5 minutes) also helps distribute requests and avoid rate limit issues.

---

## Settings Reference

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Discord Alerts | Off | Master toggle for all Discord functionality. |
| Webhook URL | — | Discord webhook URL (required). |
| Post Errors | Off | Post error messages to the channel. |
| Post Start/Stop | Off | Post capture start/stop and app startup/shutdown messages. |
| Post Timelapse Video | Off | Upload completed timelapse videos (up to 8 MB, camera mode only). |
| Enable Periodic Updates | Off | Post status updates at regular intervals. |
| Interval | 60 min | Time between periodic updates (30–1440 minutes). |
| Include Latest Image | Off | Attach the latest processed image to periodic updates. |
| Embed Color | #0EA5E9 | Colour for Discord embed borders. |

---

## Tips

- Set the periodic update interval based on your session length. For an 8-hour overnight session, 60-minute intervals produce 8 updates — enough to monitor progress without flooding the channel.
- If images are consistently skipped due to the 1 MB limit, reduce the output image scale in the [Image Processing](Image-Processing) tab or use JPG format with lower quality.
- Keep timelapse videos under 8 MB by using the "Balanced" or "Efficient" quality preset and reducing the output resolution in the [Timelapse](Timelapse) tab.
- Error posting is useful for remote monitoring — if the camera disconnects or disk fills up overnight, the error appears in Discord immediately.
