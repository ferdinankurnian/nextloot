# nextloot

Small GTK wrapper for `yt-dlp` and fxtwitter.

## Features

- Paste a URL and download it immediately.
- Supports single videos and playlists.
- Save folder defaults to `~/Downloads`.
- Output formats: `mp3`, `flac`, `wav`, `m4a`, `opus`, `mp4`, `mkv`, `webm`.
- Video downloads can pick `best`, `2160p`, `1440p`, `1080p`, `720p`, `480p`, or `360p`.
- Starts every download immediately; no queue or concurrency setting.
- Embeds artwork and metadata in audio files when the source provides it.
- Uses `ffmpeg` for audio conversion and video merging.

## Run

```sh
./nextloot
```

## Arch dependencies

```sh
sudo pacman -S gtk4 libadwaita python-gobject yt-dlp ffmpeg
```

Optional desktop entry:

```sh
cp nextloot.desktop ~/.local/share/applications/
chmod +x ./nextloot
```
