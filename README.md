# Karasub

Add karaoke-style subtitles to a video. Each word is highlighted as it is spoken, and you choose the colors, font, size, and position.

A command-line version is also available: https://github.com/nvn0x33/karasub

## How it works

1. Audio is extracted from the video with ffmpeg.
2. faster-whisper transcribes it and gives a timestamp for every word.
3. An `.ass` subtitle file is generated from those timestamps and your style settings.
4. ffmpeg burns the subtitles into the video.

Each upload becomes a job with its own folder. The page checks the job's status and shows a download link when it is done.

## Requirements

-   Python 3.9 or newer
-   Node.js (current LTS)
-   ffmpeg, installed and available on your PATH

## Setup

Backend:

```
cd server
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

On macOS or Linux, activate the environment with `source .venv/bin/activate` instead.

Frontend:

```
cd client
npm install
npm run dev
```

Open the address printed by the dev server.

The first run downloads the Whisper speech model (about 500 MB for the small model). It is saved locally and reused after that.

## Usage

1. Upload a video.
2. Choose the subtitle colors, font (or upload your own `.ttf`, `.otf`, or `.ttc` file), size, text effects, and position. The preview shows how it will look.
3. Click Generate Video and wait for processing to finish.
4. Download the result.

## Notes

-   It runs locally only and is not hosted. Processing time depends on your CPU and the video length.
-   Word timing can be off by a second or two inside a sentence. The error does not carry over to the next sentence.
-   The video needs an audio track. A video with no audio cannot be transcribed.
-   `av` is pinned to 18.1.0 in `requirements.txt` because newer versions break faster-whisper's audio decoding.
