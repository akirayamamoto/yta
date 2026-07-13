# yta

Stream audio-only from YouTube videos and live streams using `mpv`.

## Install

```bash
brew install akirayamamoto/tap/yta
```

## Usage

```bash
yta <youtube-url>
```

Examples:

```bash
yta https://www.youtube.com/watch?v=VIDEO_ID
yta "https://youtu.be/VIDEO_ID"
```

Plays audio only (no video), works with regular videos and live streams, and uses the best
available audio quality via `mpv`'s `yt-dlp` integration.

## Dependencies

- [`mpv`](https://mpv.io)
- [`yt-dlp`](https://github.com/yt-dlp/yt-dlp)

Both are installed automatically via Homebrew.

## License

MIT
