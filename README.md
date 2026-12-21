# sonora-ai-lyrics

Patches for [Sonora](https://github.com/sonorahq/sonora) that fill in missing lyrics by
transcribing the song with Whisper, on demand. When no lyrics source has a song, the lyrics pane
shows a **Transcribe with AI** button. Press it and a progress bar runs while the audio downloads
and Whisper works, then the lyrics show up time-synced, credited to "Whisper AI". Next time the
song plays they load straight from the cache.

Built against Sonora **0.55.1** (`8bd8042`). macOS only for now.

| Patch | What it does |
| --- | --- |
| `0001` | Compiles Metal shaders at runtime. Only needed if you have no full Xcode. |
| `0002` | Adds `LyricsProvider::fallback()`. Fallback sources run only when nothing else found lyrics. |
| `0003` | The Whisper source. Gets audio from the local file, YouTube by video id, or a YouTube search, then runs `whisper-cli`. |
| `0004` | Makes it on demand: the button and progress bar in the lyrics pane, plus `LyricsProvider::on_demand()` / `generate()`. |

## Apply

```sh
git clone https://github.com/sonorahq/sonora && cd sonora
git checkout 8bd8042
git am /path/to/sonora-ai-lyrics/patches/*.patch   # skip 0001 if you have Xcode
cargo build --release --package sonora
```

## Runtime deps

```sh
brew install whisper-cpp yt-dlp ffmpeg
mkdir -p ~/.cache/whisper-models && curl -L -o ~/.cache/whisper-models/ggml-large-v3-turbo-q5_0.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin
```

## Put it in the installed app

macOS won't let a terminal write inside an app in `/Applications` (App Management), so build a
patched copy next to it and swap the two. Quit Sonora first.

```sh
mkdir -p ~/Applications
ditto /Applications/Sonora.app ~/Applications/Sonora-patched.app
cp target/release/sonora ~/Applications/Sonora-patched.app/Contents/MacOS/sonora
codesign -d --entitlements :- /Applications/Sonora.app > /tmp/sonora.entitlements
codesign --force --sign - --entitlements /tmp/sonora.entitlements ~/Applications/Sonora-patched.app
mv /Applications/Sonora.app ~/Applications/Sonora-stock.app        # backup
mv ~/Applications/Sonora-patched.app /Applications/Sonora.app
```

To undo, move `~/Applications/Sonora-stock.app` back to `/Applications/Sonora.app`.

## Knobs

- `SONORA_AI_LYRICS=0` turns the source off.
- `SONORA_WHISPER_MODEL=/path/to/ggml-model.bin` uses a different model.
- `SONORA_WHISPER_LANGUAGE=ru` skips language detection (`auto` by default).
- Transcripts are cached in `~/Library/Caches/sonora-ai-lyrics/`. Delete a file to redo a song.
  An empty file means Whisper heard fewer than 20 words, which is treated as an instrumental.

## Notes

- A transcription takes about 15 to 25 s on an M3 Max. It keeps going if you skip the song, and
  only one runs at a time.
- Accuracy is what you'd expect from Whisper on music: close, not exact.
- Sonora is GPL-3.0-or-later and so are these patches.
