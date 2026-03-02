<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PFR Sentinel</h1>
<p>PFR Sentinel is a live camera monitoring and overlay system for observatories. It watches for new images — either from a folder or directly from a ZWO ASI camera — applies overlays and auto-stretch, then distributes the result through any combination of output channels.</p>
<hr>
<h2>How It Works</h2>
<p>Every capture cycle follows the same loop:</p>
<ol>
<li>A new frame arrives (from disk or directly from the camera sensor)</li>
<li>Auto-stretch is applied to normalize the histogram</li>
<li>Text and image overlays are composited onto the frame</li>
<li>The result is pushed to whichever outputs are active</li>
</ol>
<p>All four outputs can run simultaneously, and the loop runs unattended for days at a time.</p>
<hr>
<h2>Capture Modes</h2>
<p><strong>Directory Watch</strong> monitors a folder for new images written by any capture software — NINA, SharpCap, or anything else. PFR Sentinel picks up each file as it lands, processes it, and moves on.</p>
<p><strong>ZWO Camera</strong> captures directly from a connected ZWO ASI camera. Auto-exposure, scheduled capture windows, and per-camera settings profiles are all handled internally.</p>
<hr>
<h2>Output Channels</h2>

Channel | What it does
-- | --
File | Saves each processed frame to a configured output directory
Web Server | Serves the latest frame at /latest and metadata at /status (JSON)
Discord | Posts periodic images with weather embeds to a webhook channel
RTSP Stream | Streams live H.264 video via ffmpeg — compatible with VLC, OBS, and NINA

</body>
</html>