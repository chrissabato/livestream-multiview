# Livestream Multiview

A browser-based dashboard for watching multiple live video streams side by side. No installation or server required — just open `index.html`.

![Supports HLS, YouTube, Boxcast, BlueFrame, Sidearm, Stretch, and Facebook streams](https://img.shields.io/badge/providers-7-blue)

## Features

- **Multi-source grid** — add as many streams as you want; they auto-arrange into a square grid
- **Native fullscreen** — one click to go full screen across all streams simultaneously
- **Smart reload prevention** — unchanged streams are not reloaded when you add or remove other sources
- **Multiple providers** — works with the major platforms used in collegiate and amateur sports broadcasting

## Supported Providers

| Provider | What to paste |
|---|---|
| **HLS** | Direct `.m3u8` stream URL |
| **BlueFrame / Hudl** | vCloud numeric broadcast ID |
| **YouTube** | Video ID or any YouTube URL (`watch?v=`, `youtu.be/`, `embed/`) |
| **Sidearm** | Full watch URL, e.g. `https://team.com/watch/?Live=1234` |
| **Boxcast** | Channel URL, e.g. `https://boxcast.tv/channel/abc123...` |
| **Stretch** | Event slug/user, e.g. `elms` |
| **Facebook** | Full Facebook video URL |

## Usage

1. Open `index.html` in a browser
2. Select a provider and paste the stream ID or URL for each source
3. Click **Generate Multi-View** — the grid appears and enters fullscreen automatically
4. Add or remove sources and click Generate again; only changed streams reload

## Bookmarklets

Two bookmarklets are built into the page to help you find stream IDs on third-party sites:

**BlueFrame ID from Hudl** — drag to your bookmarks bar, then click while on a Hudl broadcast page to copy the numeric BlueFrame ID to your clipboard.

**Boxcast Channel ID from Sidearm** — drag to your bookmarks bar, then click while viewing a Sidearm page that embeds a Boxcast player to copy the channel ID.

## Dependencies (CDN)

- [Tailwind CSS](https://tailwindcss.com/) — styling
- [Lucide](https://lucide.dev/) — icons
- [HLS.js](https://github.com/video-dev/hls.js/) — cross-browser HLS playback
- [Boxcast v3 SDK](https://js.boxcast.com/v3.min.js) — Boxcast embed player
