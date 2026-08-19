# youtube-radio

Bash CLI player for YouTube live streams and videos.

## Dependencies

- `bash`
- `curl`
- `mpv`
- `grep`, `sed`, `awk`

No package managers, Python, Node, or `yt-dlp` required.

On startup the script checks that all required commands are available.

## Usage

```bash
./youtube-radio [-l|--listen|-w|--watch] [-q|--quality LEVEL] [-d|--debug] <youtube_url>
```

| Option | Description |
|--------|-------------|
| `-l`, `--listen` | Audio only (default) |
| `-w`, `--watch` | Video playback via mpv |
| `-q`, `--quality` | HLS quality preset (default: `compromise`) |
| `-d`, `--debug` | Debug logging to stderr |
| `-h`, `--help` | Show help |

### Quality levels (`-q`, `--quality`)

Applies to HLS streams only (`--vid` / `--aid` in mpv).

| Level | Video / Audio track |
|-------|---------------------|
| `low` | 2 |
| `compromise` | 4 (default) |
| `best` | 6 |
| `custom` | Interactive selection from available tracks |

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
./youtube-radio -l 'https://www.youtube.com/watch?v=0muHFBSiybw'
```

Video:

```bash
./youtube-radio -w 'https://www.youtube.com/watch?v=4xDzrJKXOOY'
./youtube-radio -w -q low 'https://www.youtube.com/watch?v=4xDzrJKXOOY'
./youtube-radio -w --quality best 'https://www.youtube.com/watch?v=4xDzrJKXOOY'
./youtube-radio -w -q custom 'https://www.youtube.com/watch?v=4xDzrJKXOOY'
```

Debug:

```bash
./youtube-radio -d -l 'https://www.youtube.com/watch?v=4xDzrJKXOOY'
```

Stop playback with `Ctrl+C`.

## How it works

1. Verify required system commands.
2. Fetch the watch page and extract the InnerTube API key.
3. Request stream metadata via the YouTube InnerTube player API (`ANDROID` client, with `ANDROID_VR` fallback).
4. Select a stream URL:
   - **Live + listen**: HLS manifest (audio)
   - **Live + watch**: HLS manifest (video)
   - **VOD + listen**: best audio format, HLS fallback
   - **VOD + watch**: HLS or best video format
5. Apply mpv track selection for HLS quality presets.
6. Launch `mpv` with live-stream options when needed.

## Limitations

- Quality selection works for HLS streams only.
- Age-restricted and private videos without cookies are not supported.
- Stream extraction depends on YouTube's InnerTube API and may break if YouTube changes it.
- The script streams only; it does not download files.
