# Output Filenames

PFR Sentinel uses a configurable filename pattern for saving processed images. The pattern supports token substitution, allowing filenames to include dynamic values like the session name, original filename, or a timestamp.

The filename pattern is configured in the [Output Settings](Output-Settings) tab under the **Filename** field.

---

## Tokens

Three tokens are available for use in filename patterns:

| Token | Description | Example Value |
|-------|-------------|---------------|
| `{filename}` | Original input filename (without extension) | capture_001 |
| `{session}` | Parent folder or capture session name | observation_20260330 |
| `{timestamp}` | Current date and time | 20260330_224530 |

Tokens are lowercase only: use `{filename}`, `{session}`, and `{timestamp}` exactly as shown.

The timestamp format is fixed as `YYYYMMDD_HHMMSS` (no spaces or colons, safe for all filesystems).

---

## How It Works

1. The configured pattern is read from the **Filename** field
2. Any tokens in the pattern are replaced with their current values
3. The file extension is appended based on the selected output format (JPG or PNG)
4. The file is written to the configured output directory

If a token references metadata that is not available (e.g. `{filename}` when using ZWO Camera mode with no source file), the token falls back to a default value:

| Token | Fallback |
|-------|----------|
| `{filename}` | image |
| `{session}` | unknown |
| `{timestamp}` | (always available) |

---

## Extension Handling

The output format determines the file extension:

| Format | Extension |
|--------|-----------|
| JPG | .jpg |
| PNG | .png |
| BMP | .bmp |
| TIFF | .tiff |

If the pattern already includes a recognised extension, it is not duplicated.

---

## Examples

### Static filename (default)

**Pattern:** `latestImage`
**Result:** `latestImage.jpg`

Each frame overwrites the same file. This is the default behaviour and is useful when only the most recent image matters (e.g. for the web server).

### Timestamped files

**Pattern:** `{timestamp}`
**Result:** `20260330_224530.jpg`

Each frame gets a unique filename. Files accumulate in the output directory.

### Session and timestamp

**Pattern:** `{session}_{timestamp}`
**Result:** `observation_20260330_20260330_224530.jpg`

Useful for identifying which session produced each image.

### Original filename preserved

**Pattern:** `{filename}_processed`
**Result:** `capture_001_processed.jpg`

Available in Directory Watch mode where the original filename is known from the source file.

### Plain text (no tokens)

**Pattern:** `allsky_latest`
**Result:** `allsky_latest.jpg`

A fixed name with no dynamic substitution. Like the default, each frame overwrites the previous one.

---

## Notes

- Files are written atomically (to a temporary file first, then renamed) to prevent other software from reading a partially written image.
- When using a static filename pattern without `{timestamp}`, each capture overwrites the previous file. Enable storage cleanup if using timestamped patterns to prevent the output directory from growing indefinitely.
- JPG quality (1–100, default 85) is configurable in the Output Settings tab and only applies when the format is set to JPG.
