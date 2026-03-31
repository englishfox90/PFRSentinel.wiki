# Web Server

PFR Sentinel includes a built-in HTTP server that serves the latest processed image and session metadata. This is useful for integrating with other software (OBS, NINA, custom dashboards) or viewing the camera feed from another device on the local network.

The web server is configured in the [Output Settings](Output-Settings) tab.

---

## Endpoints

### Image Endpoint

| | |
|---|---|
| **Default path** | `/latest` |
| **Method** | GET |
| **Content-Type** | image/jpeg (or image/png, depending on output format) |
| **Response** | The most recently processed image |

The image updates each time a new frame is captured and processed. If no image has been captured yet, the server returns an empty response.

**Query parameter cache-busting** is supported: appending `?t=123456` (or any query string) to the URL is ignored during path matching, allowing clients to force a fresh fetch by varying the parameter.

### Status Endpoint

| | |
|---|---|
| **Default path** | `/status` |
| **Method** | GET |
| **Content-Type** | application/json |
| **Response** | JSON object with session metadata |

The status response includes:

| Field | Type | Description |
|-------|------|-------------|
| `server` | string | Application name |
| `status` | string | Current server status |
| `uptime_seconds` | number | Seconds since the web server started |
| `images_served` | number | Total number of image updates received |
| `latest_image` | string | Path to the latest image file |
| `metadata` | object | Camera metadata (exposure, gain, temperature, etc.) |
| `timestamp` | string | Current server time |

The `metadata` object contains the same fields available as overlay tokens — exposure, gain, camera name, and any other metadata from the current frame.

---

## Caching (ETag)

The server supports conditional requests using ETags to reduce bandwidth:

1. Each image response includes an `ETag` header containing an MD5 hash of the image data
2. If the client sends an `If-None-Match` header matching the current ETag, the server returns `304 Not Modified` with no body
3. If the image has changed, the full image is returned with a new ETag

The `Cache-Control` header is set to `no-cache, must-revalidate`, which tells clients to always check for a new version rather than using a locally cached copy.

This is particularly useful for browser-based dashboards that poll the image endpoint — after the initial load, unchanged frames transfer only the HTTP headers rather than the full image.

---

## CORS

The server includes `Access-Control-Allow-Origin: *` on all responses, allowing the image and status endpoints to be accessed from web pages hosted on any domain. This enables embedding the live image in custom web dashboards without cross-origin restrictions.

---

## Network Access

| Host Setting | Access |
|--------------|--------|
| `127.0.0.1` (default) | Localhost only — accessible from the same machine |
| `0.0.0.0` | All network interfaces — accessible from other devices on the local network |

To access the server from another device, set the host to `0.0.0.0` and ensure the configured port is not blocked by the Windows firewall.

There is no built-in authentication. Anyone with network access to the host and port can view the image and status data.

---

## Settings Reference

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Web Server | Off | Starts or stops the HTTP server. |
| Host | 127.0.0.1 | IP address to bind to. |
| Port | 8080 | TCP port number (1–65535). |
| Image Path | /latest | URL path for the latest image. |

---

## Integration Examples

**OBS Browser Source:**
Add a browser source with the URL `http://localhost:8080/latest`. Set the refresh interval to match your capture cadence.

**NINA Web Dashboard:**
Point any HTTP image viewer at `http://<ip>:8080/latest` to display the processed all-sky image alongside your NINA session.

**Custom Dashboard:**
Fetch status data from `/status` to display session metadata, then use the image endpoint for the live view. Use the `?t=` query parameter or ETag headers to manage caching.

**curl:**
```
curl http://localhost:8080/latest -o latest.jpg
curl http://localhost:8080/status | python -m json.tool
```
