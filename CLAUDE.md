# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Activity Report Generator (ระบบสร้างรายงานกิจกรรม) for Bangkok Life Assurance. A client-side-only single-page web application that lets users fill in activity data (zone, branch, date, time), upload up to 9 photos, preview reports in real-time, and export as PNG/JPG/PDF or print directly. No data is sent to any server.

## Architecture

- **Single-file app**: Everything lives in `index.html` — HTML structure, CSS styles, and vanilla JavaScript logic are all inline.
- **No build step, no dependencies to install**: Open `index.html` directly in a browser or deploy as a static site.
- **External resources loaded via CDN**: Google Fonts (Sarabun) and html2canvas for image export.
- **Deployment**: Configured for Vercel static hosting via `vercel.json` (all routes rewrite to `/index.html`).

## Development

```bash
# Local development — just open the file in a browser
open index.html    # macOS
xdg-open index.html  # Linux

# Deploy to Vercel
vercel
```

There is no build, lint, or test tooling configured.

## Language

The UI and documentation are in Thai. Content strings and comments in `index.html` are in Thai.
