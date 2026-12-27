# YTMediaForge

**English** · [Русский](README.ru.md)

A dark Python/tkinter front end for [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/): download video and audio from YouTube, VK and any other site yt-dlp supports, watch in a built-in player, and process the results — cut, extract mp3 and frames, merge, loop, tag playlists. A single file, `YTMediaForge.py`, with an English and Russian interface, made for Windows. Before v62 the program was called GrabberCombine.

<p align="center">
  <img src="screenshots/main-en.png" width="48%" alt="Main window">
  <img src="screenshots/settings-en.png" width="44%" alt="Settings">
</p>
<p align="center">
  <img src="screenshots/playlist-one.png" width="48%" alt="Playlist in a separate window, «One by one» mode">
  <img src="screenshots/playlist-player.png" width="48%" alt="Playlist and player in separate windows">
</p>

*The two playlist screenshots show the Russian interface.*

## Features

### Download
- **Link analysis:** preview, description, list of video and audio formats with sizes; HLS formats are marked.
- **Video or audio:** «Auto» or a specific format, codec (H.264, VP9, AV1), audio (AAC, Opus), container; audio to mp3, m4a, opus, flac, wav or as is.
- **Fragment:** download only part of a video; set the start and end from the player with `[` and `]`.
- **Chapters:** split into files by chapters; thumbnail, metadata and chapters are embedded in the file.
- **Subtitles and thumbnails** with separate buttons.
- **Playlists and channels:** a sortable video table, pick individual videos; YouTube channels get «Videos», «Streams» and «Releases» sections (albums go to subfolders with track numbers).
- **Lists from files** (txt, md, m3u): sections from headings, a channel column decoded from the legend, original video titles, the list's own description in a tooltip.
- **«🎬 One by one»:** in a playlist, clicking a row opens that video with its own formats, fragment and chapters.
- **«For merging»:** all videos strictly as H.264 + AAC, so they can be merged later without re-encoding.
- **Task queue** with progress, speed, pause and stop; identical titles are saved as «Title (2)».
- **Assembly repair:** if yt-dlp fails to join video and audio («Conversion failed»), the program assembles the file itself from the downloaded parts.
- **Download history** with search.

### Built-in player (VLC)
- Requires **VLC 64-bit** installed (or `libvlc.dll`, `libvlccore.dll` and the `plugins` folder next to the program); without it everything else works, only the player is disabled.
- Stream a video right in the card, in a separate window or full screen; choose the quality.
- Save the current frame as PNG (`S` key).

### File tools
- **File:** cut a fragment (fast or frame-accurate), extract mp3, extract frames, cut by chapters or by a timecode list.
- **Merge:** join several files into one, with a codec check (ffprobe), re-encoding of the differing ones and chapters per file.
- **Loop:** loop video to the length of an audio track, with speed and fragment.
- **Playlist:** track titles from video descriptions, renaming and mp3 tags.

### Interface
- Collapsible areas; Tasks, Log, the video list and the player can be detached into separate windows.
- The window height follows the content; the screen work area is respected (taskbar on any side).
- Hotkeys: Ctrl+1…7 — sections, Esc — «Download», Enter — analyze the link.
- Event sounds, dark title bar, «always on top».
- Interface language — English or Russian: *Settings → Interface → Язык / Language* (default — by the Windows language).

## Requirements

**Python 3.8+** (standard library; tkinter is included in the Python installer for Windows).

**Programs** — next to the script, in `PATH` or at a path set in Settings; *Settings → Programs* can download them with a button:
- `yt-dlp.exe`
- `ffmpeg.exe`, `ffprobe.exe`
- `deno.exe` — for YouTube (yt-dlp uses it to solve JavaScript challenges).

**Python packages** — all optional; without one only its feature is disabled:

```
pip install -r requirements.txt
```

| Package | For |
|---|---|
| `python-vlc` | the built-in player (VLC 64-bit is also needed: installed, or `libvlc.dll`, `libvlccore.dll` and the `plugins` folder next to the script) |
| `mutagen` | mp3 tags in the «Playlist» section |
| `psutil` | pausing downloads |
| `pillow` | faster previews (without it ffmpeg makes them) |

## Ready-made exe

1. Download `YTMediaForge_v68.exe` from [Releases](https://github.com/merzrom/YTMediaForge/releases) and put it in its own folder — settings, history and downloads are kept next to it.
2. On first run open **Settings → Programs** and press **⬇ Download** for yt-dlp, ffmpeg and Deno (or put `yt-dlp.exe`, `ffmpeg.exe`, `ffprobe.exe`, `deno.exe` next to the exe). Python is not needed.
3. For the built-in player install **VLC 64-bit**.

The exe is not code-signed, so Windows SmartScreen or an antivirus may warn about it: **More info → Run anyway**, or build it yourself (see below). The SHA-256 is given in the release description.

## Running from source

```
python YTMediaForge.py
```

Paste a link into the field at the top and press Enter (or 🔍), then «Download». Right-click the 📃 button to open a video list from a file.

## Building an exe

PyInstaller:
```
pip install pyinstaller
pyinstaller --onefile --noconsole --name YTMediaForge --icon icon.ico YTMediaForge.py
```

Nuitka (`--standalone` instead of `--onefile` — a folder, instant start):
```
pip install nuitka
python -m nuitka --onefile --enable-plugin=tk-inter --windows-console-mode=disable --windows-icon-from-ico=icon.ico --output-filename=YTMediaForge.exe YTMediaForge.py
```

`--icon` / `--windows-icon-from-ico` embeds the icon in the exe; the program puts it into the window title and taskbar itself. When run from source, the icon is taken from `icon.ico` next to the script. Settings, history, sounds and programs (yt-dlp, ffmpeg, deno) are looked for next to the exe, not in the onefile temporary folder.

## Files next to the program

| File / folder | Contents |
|---|---|
| `ytmediaforge_config.json` | Settings and window sizes |
| `history.txt` | Download history |
| `sounds/start.wav`, `end.wav`, `error.wav` | Sounds: download start, success, error (optional) |
| `Video/`, `Audio/` | Downloads (the folder can be changed in Settings) |
| `Cuts/`, `Merged/`, `Loops/` | Results of «File», «Merge», «Loop» |

## Version history

See [CHANGELOG.md](CHANGELOG.md) (in Russian).

## License

© 2026 merzrom. Distributed under the [GNU GPL v3](LICENSE).

You may freely use, modify and distribute the code, including in your own programs, provided that modified versions and programs based on it are also distributed openly under GPL v3, keeping the authorship.

yt-dlp, FFmpeg, Deno and VLC are separate projects with their own licenses; they are not included in this repository.
