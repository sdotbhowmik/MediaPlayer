# Drop & Play - Sequential Media Player

A browser-based sequential media player. Drop a folder (or pick files) and play all videos/audio in a clean playlist — no upload, everything runs locally in the browser.

**Live:** [mediaplayer.subrata.tech](https://mediaplayer.subrata.tech/)  
**Portfolio:** [subrata.tech](https://subrata.tech/)

## Features

- **Folder or file picker:** choose a folder, choose multiple files, or drag and drop a folder/files (recursive folder scan).
- **Sequential playlist:** auto-plays the next file when the current one ends; previous/next controls and folder-grouped collapsible playlist.
- **Playlist search:** filter the playlist by filename.
- **Video and audio support:** MP4, WebM, OGG, MOV, M4V, MKV and common audio formats (depends on browser codecs).
- **Custom player controls:** play/pause, seek bar with hover time and drag-to-seek, buffered progress, volume/mute, playback speed (0.25x-3x), rotate 90°, fullscreen.
- **Keyboard shortcuts:** Space/K play-pause, arrows seek/volume, M mute, F fullscreen, R rotate, N/P next/previous, `[`/`]` or `-`/`+` speed.
- **Settings memory:** playback speed, volume/mute and rotation are saved in `localStorage`.
- **Responsive UI:** works on desktop and mobile with touch-friendly controls.
- **Error handling:** unsupported files show a clear toast and skip to the next item when available.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` / `K` | Play or pause |
| `←` / `→` | Seek backward/forward 5 seconds (hold to repeat; `Shift` = 15 seconds) |
| `↑` / `↓` | Volume up/down |
| `M` | Mute/unmute |
| `F` / double-click video | Fullscreen |
| `R` | Rotate 90° |
| `N` / `P` | Next / previous file |
| `]` / `[` or `+` / `-` | Increase/decrease playback speed |

## Run locally

Single static `index.html` page with no build step:

```bash
python -m http.server 8080
# visit http://localhost:8080/
```

Or simply open `index.html` in Chrome/Edge. Folder picker uses the File System Access API when available and falls back to a folder input.

## Project structure

```text
index.html       Static app (UI + styles + logic)
assets/logo.png  Brand logo
README.md        Project documentation
```

## Recent refinements

- Added folder picker, multi-file picker and drag-and-drop for both folders and individual files.
- Added audio support and recursive folder scanning with natural sorting.
- Fixed object URL memory leak, duration/progress edge cases, and rotation/fullscreen handling.
- Added previous/next controls, searchable collapsible playlist, drag-to-seek progress bar, speed reset, and keyboard shortcuts outside fullscreen.
- Added playlist completion and playback-error handling with clear toasts.
- Added saved speed/volume/rotation preferences and responsive mobile layout.

## Developer

**Subrata Kumar Bhowmik**

- Website: [subrata.tech](https://subrata.tech/)
- GitHub: [github.com/sdotbhowmik](https://github.com/sdotbhowmik)
- Email: [sdotbhowmik@gmail.com](mailto:sdotbhowmik@gmail.com)
