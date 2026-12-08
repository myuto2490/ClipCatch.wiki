# ClipCatch (English)

**ClipCatch** is a desktop app for macOS and Windows that saves video and audio from a URL, powered by
[yt-dlp](https://github.com/yt-dlp/yt-dlp). Most pages in this wiki are written in Japanese; this page summarizes them.

## Getting started

1. Download the file for your computer from [Releases](https://github.com/myuto2490/ClipCatch/releases/latest)
   - macOS: `…-macOS-arm64.dmg` (Apple silicon) or `…-macOS-x64.dmg` (Intel). Drag ClipCatch to Applications
   - Windows: `…-Windows-x64-Setup.exe` (installer, no admin rights needed) or `…-Windows-x64.zip` (portable)
2. On first launch, unsigned builds show a warning
   - macOS: **System Settings › Privacy & Security › Open Anyway**
   - Windows: **More info › Run anyway**
3. Copy a video URL, switch to ClipCatch (the URL is pasted automatically), pick a format, and click **Download**

### Downloading several videos (queue)

Since 0.2.0, ClipCatch downloads URLs one after another from a queue shown below the URL field.

- Paste several URLs at once (separated by line breaks or spaces), or drop several links, to add them all to the queue
- While a download is running, enter another URL and click **Add to Queue** (or press Enter); it starts when the current one finishes
- Each item is saved with the format, resolution and folder selected when it was added
- Remove waiting items, retry failed ones, or clear finished ones from the list
- A failed item doesn't stop the queue; a summary such as "1 of 3 failed" is shown at the end
- **Cancel** stops the current item and pauses the queue; click **Download** again to resume

The interface follows your system language (Japanese or English); you can also pick one in
**Settings › Language** (takes effect after a restart).

ClipCatch downloads yt-dlp, ffmpeg and Deno from their official releases on first launch and keeps them in
`~/Library/Application Support/ClipCatch/bin/` (macOS) or `%LOCALAPPDATA%\ClipCatch\bin\` (Windows).

## Formats

| Format | Description |
| --- | --- |
| MP4 | H.264 MP4 that plays almost anywhere |
| Best | Best available video and audio (may be VP9/AV1) |
| MP3 | Audio converted to MP3 (192 kbps) |
| M4A | Original audio track, no re-encoding (fastest) |

## Troubleshooting

- **Downloads suddenly fail** — update yt-dlp from the menu in the top-right corner
- **Video requires sign-in** — Settings › *Use cookies from browser*
- **Missing YouTube formats** — make sure Deno is ready (top-right menu)
- **Slow downloads** — enable *Faster downloads with aria2c* and install aria2c
- **"The video track ends early"** — download again; if it repeats, turn off aria2c

Still stuck? [Open an issue](https://github.com/myuto2490/ClipCatch/issues/new/choose) with the contents of the **Log** panel.

## For developers

```sh
git clone https://github.com/myuto2490/ClipCatch.git && cd ClipCatch && git switch develop
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python -m clipcatch          # run
pytest && ruff check .       # test and lint
python packaging/build.py --self-test   # build a .dmg / installer for this OS
```

Releases are built and published by GitHub Actions when a `vX.Y.Z` tag is pushed (as the owner when the `RELEASE_TOKEN` secret is valid, otherwise as github-actions[bot]).
See the Japanese pages [[アーキテクチャ]], [[ビルドとリリース]] and [[ブランチ運用]] for details.

ClipCatch is released under the [MIT License](https://github.com/myuto2490/ClipCatch/blob/main/LICENSE).
Use it for personal purposes only and respect copyright and each site's terms of service.
