# Polli Pitch & Speak

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Frontend-only **AI Singing Pitch & Speaking Coach** — track your pitch live on a real-time musical staff, hear reference melodies or native pronunciation, record your take, and get specific timestamped feedback & 60-second practice drills via [Pollinations.ai](https://pollinations.ai) with **Bring Your Own Pollen** (`<polli-connect>`).

![Polli Pitch & Speak Preview](preview.png)

## Features
- **Live Pitch & Intonation Tracker (Web Audio):** Real-time autocorrelation pitch detection plots your vocal curve across target notes, color-coding on-key (`±14¢`) vs. sharp/flat drift in real time.
- **Singing & Speaking Dual Modes:** Practise vocal scales & arpeggios with synthesized reference guide tones, or practise speeches, language phrases, and diction drills with neural reference playback (`openai/tts-1`).
- **Audio-Native AI Coaching:** Sends your recording + pitch telemetry directly to Pollinations audio models (`openai/gpt-audio-mini`, `openai/gpt-audio-1.5`) + `openai/whisper-large-v3` transcription for exact off-key / pronunciation callouts and a personalized 60-second drill.
- **Pollinations Pay (`<polli-connect>`):** 100% frontend-only with Bring Your Own Pollen — no backend server and no raw API keys pasted.

## Live App
- Try live now: **https://oberoiraz-svg.github.io/polli-pitch-speak/**

## Local Usage
Open `index.html` in any modern browser (or serve with `python -m http.server 8080`).

## License
MIT
