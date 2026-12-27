<div align="center">
  <img src="assets/preview.png" width="100%" alt="✦" />
</div>

# ✦  README Gallery

A lightweight GitHub Action that automatically scans your repository for images and builds a clean, responsive HTML table gallery inside `README.md`.

---

## Features

- **Zero dependencies** — Pure Bash + `awk` composite action
- **Auto or custom scan** — Scan a specific folder (e.g., `Namecards`) or your entire repo (`.`)
- **Clean GitHub-native layout** — HTML `<table>` grid with even spacing, collapsible `<details open>` sections, and `✦` headings
- **Safe updates** — Only replaces content between `<!-- GALLERY-START -->` and `<!-- GALLERY-END -->` (creates `README.md` or appends markers if missing)
- **URL-safe links** — Automatically URL-encodes spaces and special characters
- **Smart exclusions** — Skip specific folders or filenames (e.g., banners, logos)

---

## Usage

Create `.github/workflows/gallery.yml` in any repository:

```yaml
name: Update README Gallery

on:
  push:
    branches: [main]
    paths:
      - '**.png'
      - '**.jpg'
      - '**.jpeg'
      - '**.gif'
      - '**.webp'
      - '**.svg'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  gallery:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ryokr/gallery@v4
        with:
          scan_dir: '.'          # Folder to scan ('.' for entire repo)
          columns: '3'           # Images per row
          img_width: '260'       # Display width per image (px)
          exclude_files: ''      # Comma-separated filenames to skip

```

---

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `scan_dir` | `.` | Folder to scan (`.` scans the entire repo) |
| `columns` | `3` | Number of images per row |
| `img_width` | `260` | Image width in pixels |
| `use_details` | `true` | Wrap each folder section in collapsible `<details open>` |
| `exclude_dirs` | `.git,.github,node_modules,dist,build,target` | Comma-separated folders to ignore |
| `exclude_files` | `''` | Comma-separated filenames to ignore |
| `commit` | `true` | Auto-commit and push changes to `README.md` |

---

## Supported Formats

`.png` · `.jpg` · `.jpeg` · `.gif` · `.webp` · `.svg`

---

## Custom Placement

By default, the gallery is appended to the bottom of `README.md`. To place it in a specific spot (e.g., below a banner), add these two markers where you want it to appear:

```markdown
<!-- GALLERY-START -->
<!-- GALLERY-END -->

```

Everything outside those markers is never modified.

---
