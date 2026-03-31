# Logs

The Logs tab provides a real-time view of application log messages from all services and the image processing pipeline.

---

## Controls

A control bar at the top of the panel contains the following:

| Control | Description |
|---------|-------------|
| Level Filter | Dropdown to filter by log severity: All, INFO, WARN, ERROR, or DEBUG. |
| Search | Text field for case-insensitive keyword filtering. Filters are combined with the level filter (both conditions must match). |
| Auto-scroll | Toggle switch. When enabled, the log view scrolls to the bottom automatically when new messages arrive. Enabled by default. |
| Clear | Removes all messages from the log display. Does not affect the log file on disk. |
| Open Folder | Opens the log file directory in the system file explorer. |

---

## Log Display

Messages are shown in a read-only, monospace text area with horizontal scrolling enabled for long lines. The display retains up to 1000 lines — older messages are trimmed as new ones arrive.

### Colour Coding

| Level | Colour |
|-------|--------|
| ERROR | Red |
| WARN | Orange |
| DEBUG | Muted grey |
| INFO | Grey |

---

## Log File Location

The footer shows the path to the current log file on disk:

```
%APPDATA%\PFRSentinel\logs\app.log
```

Log files persist between sessions. The application uses a thread-safe, queue-based logging system — all components write to the same `app_logger` singleton, which serialises output to avoid race conditions.
