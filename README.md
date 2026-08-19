# youtube-radio

Bash CLI player for YouTube live streams and videos.

## Dependencies

- `bash`
- `curl`
- `mpv`
- `grep`, `sed`

No package managers, Python, Node, or `yt-dlp` required.

## Usage

```bash
./youtube-radio [-listen|-watch] <youtube_url>
```

| Mode | Flag | Behavior |
|------|------|----------|
| Audio (default) | `-listen` or no flag | `mpv --no-video` |
| Video | `-watch` | `mpv` with video window |

The YouTube URL must be the **last argument**.

Supported URL formats:

- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://www.youtube.com/live/VIDEO_ID`
- bare 11-character video ID

## Examples

Audio-only (default):

```bash
./youtube-radio https://www.youtube.com/watch?v=4xDzrJKXOOY
./youtube-radio -listen 'https://www.youtube.com/watch?v=0muHFBSiybw'
```

Video:

```bash
./youtube-radio -watch 'https://www.youtube.com/watch?v=4xDzrJKXOOY'
```

Stop playback with `Ctrl+C`.

## How it works

1. Fetch the watch page and extract the InnerTube API key.
2. Request stream metadata via the YouTube InnerTube player API (`ANDROID` client, with `ANDROID_VR` fallback).
3. Pick the best stream URL (audio format for `-listen`, HLS/video for `-watch`).
4. Launch `mpv` to play the stream.

## Limitations

- Age-restricted and private videos without cookies are not supported.
- Stream extraction depends on YouTube's InnerTube API and may break if YouTube changes it.
- The script streams only; it does not download files.
