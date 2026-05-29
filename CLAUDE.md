# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

This is a static, zero-build project. Open `index.html` directly in a browser — no server, no npm, no build step required. All dependencies are loaded from CDNs at runtime.

## Architecture

`index.html` is a self-contained single-page app. All HTML, CSS, and JS live in this one file. There is no module system, no bundler, and no separate JS files.

### Supported Video Providers

Each provider has a URL template in the `TEMPLATES` object and corresponding input parsing logic:

| Provider | Input | Embed method |
|---|---|---|
| HLS | `.m3u8` URL | `<video>` element via HLS.js |
| Boxcast | Channel URL or raw ID | Boxcast v3 SDK (`boxcast()`) |
| BlueFrame/Hudl | vCloud numeric ID | iframe |
| YouTube | Video ID or any YouTube URL | iframe |
| Sidearm | Full URL with `?Live=ID` param | iframe |
| Stretch | User/event slug | iframe |
| Facebook | Full video URL | iframe via `plugins/video.php` |

### Grid Layout

The video grid uses CSS `grid-template-columns` with `data-cols` attribute set dynamically. The number of columns is `Math.ceil(Math.sqrt(count))` — a square grid that fills empty cells with `GridPlaceholder` divs.

### Iframe / Player Reuse

On re-submission, existing `.video-container` elements are reused if `sourcesMatch()` returns true (same provider + feedId + sidearmUrl) AND the grid size hasn't changed. This avoids reloading unchanged streams. HLS instances are managed in `activeHlsInstances` (a `Map<videoElement, Hls>`) and destroyed before replacement.

### Boxcast Initialization

Boxcast players cannot be initialized until their container `div` is in the DOM. The code collects `{ elementId, channelId }` objects into `boxcastInitQueue`, then calls `initializeBoxcastPlayer()` after `videoPlayerOutput.appendChild()` completes.

### Fullscreen

Uses the native browser Fullscreen API (`requestFullscreen()`) on the `#results` div. A `fullscreenchange` event listener toggles visibility of the controls section and updates the button icon.

### Bookmarklets

Two bookmarklets are embedded in `index.html` for extracting provider IDs from third-party pages:
- **BlueFrame ID from Hudl**: Reads the `broadcast-embed-iframe` src and extracts the numeric ID from `/embed/(\d+)`.
- **Boxcast Channel ID from Sidearm**: Finds `div[id^="boxcast-widget-"]` and splits the trailing ID.

`bookmarklets.html` is an earlier standalone snippet; `box.html` is a minimal Boxcast test page. `index.old.html` is a prior version for reference.
