# flicker-quilt
lord help me this is an app 2 build a quilt 
# Flicker Quilt — My Quilt Companion

A personal, mobile-friendly quilt companion designed to simplify fabric organization, pattern reference, and quilt block completion tracking.

Built specifically for the Flicker Quilt, this application provides an interactive digital reference for constructing a modified version because i messed up the original ones and cut my blocks all the wrongsize!!!

so now its 100 blocks instead of 64! 

## Features

### Interactive Quilt Pattern
- Complete color-coded quilt visualization.
- Pinch-to-zoom and panning.
- Individual block selection.
- Original HEX color, fabric photograph, and numbered pattern views.
- Fabric placement highlighting.

### Block Tracker
- 100 unique blocks organized into 50 A/B pairs.
- Original 10-row snake-order arrangement.
- Independent fabric gathering and sewing completion tracking.
- Real-time completion statistics and progress indicators.
- Completed and incomplete block filtering.

### Block Workspace
- Enlarged individual block patterns.
- Required fabric identification.
- Fabric gathering checklists.
- Actual fabric photograph references.
- A/B block navigation.
- Full-screen sewing reference mode.

### Fabric Library
- 50 numbered fabrics and one background fabric.
- Original HEX color swatches.
- Custom fabric photographs.
- Camera and photo library uploads.
- Photograph cropping and replacement.
- Fabric names and notes.
- Associated block references.

### Data Management
- Local data storage.
- IndexedDB photograph storage.
- Progress backup and restoration.
- Fabric photograph import.
- Excel pattern import using SheetJS.
- Offline-first application architecture.

## Installation

### iPhone and iPad

1. Open the published GitHub Pages website in Safari.
2. Tap the Share button.
3. Select **Add to Home Screen**.
4. Enable **Open as Web App**, if displayed.
5. Tap **Add**.
6. Launch Flicker Quilt directly from your Home Screen.

After the initial online load and successful caching, the application is designed to operate offline.

### Desktop

Open the published GitHub Pages website using a compatible web browser.

## Technology

The application is built using:

- HTML5
- CSS3
- Vanilla JavaScript
- HTML Canvas
- IndexedDB
- LocalStorage
- SheetJS
- Progressive Web App (PWA) architecture
- Service Worker API
- GitHub Pages

No backend server, user account, subscription, or external database is required.

## Repository Structure

| File | Purpose |
|---|---|
| `index.html` | Main application, interface, and bundled quilt data |
| `manifest.webmanifest` | Progressive Web App configuration |
| `sw.js` | Offline caching and service worker |
| `xlsx.full.min.js` | Local Excel processing library |
| `icon-192.png` | Application icon |
| `icon-512.png` | High-resolution application icon |
| `README.md` | Application documentation |

## Data Privacy

Fabric photographs, completion records, gathering checklists, and user preferences are stored locally on the device.

Personal application data is not intentionally transmitted to GitHub or an external database.

Because browser storage may be cleared by the device or operating system, regular backups are recommended. Data does not automatically synchronize between devices.

## Quilt Pattern Integrity

The bundled quilt pattern preserves the original fabric identifiers, HEX color assignments, A/B block relationships, and quilt arrangement.

Uploaded fabric photographs provide an additional visual reference without changing the underlying pattern or original color assignments.

## Deployment

The application is designed for static hosting through GitHub Pages.

All required application files must be included in the repository. Relative file paths are used to support deployment within a GitHub Pages project directory.

Offline operation and persistent storage should be verified on the intended device before regular use.

## Project Status

Personal project — actively maintained and improved as the quilt progresses.

## Acknowledgments

Developed using Forge with assistance from ChatGPT.

Excel workbook processing is supported by the SheetJS library.

---

**Made for the joy of quilting,
