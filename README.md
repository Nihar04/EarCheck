# 🎧 EARCHECK

![License](https://img.shields.io/badge/License-MIT-34d399?style=for-the-badge)
![DSP](https://img.shields.io/badge/DSP-Web%20Audio%20API-f59e0b?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-Zero%20Server%20Cost-18181b?style=for-the-badge)
![Mode](https://img.shields.io/badge/Mode-24h%20Global%20Reset-a855f7?style=for-the-badge)

**Wordle meets a mastering console.** A 4-round daily audio engineering duel built 100% in the browser using real-time Web Audio API DSP—zero external audio files, zero API keys, and a global 24-hour reset.

## 🔊 The 4 Channels

| Channel | Challenge | DSP Under the Hood |
| :--- | :--- | :--- |
| **CH 01** | **Dynamics** | Spot the uncompressed mix vs. an 18:1 limiter + waveshaper crush |
| **CH 02** | **Parametric EQ** | Sweep a `+15 dB` boost fader to fill a hidden `-16 dB` notch |
| **CH 03** | **BPM & Key** | Tap-tempo pad (`Spacebar`) + 12-key chromatic pitch auditioner |
| **CH 04** | **Reverse Buffer** | Identify a track from its inverted Float32 audio samples |

## ✨ Features

- **24-Hour Daily Mode:** Deterministic date-seeded challenges that lock on completion with a live midnight countdown and streak tracker.
- **Practice & Custom Audio:** Drop any `.mp3`, `.wav`, or `.ogg` file locally (`AudioContext.decodeAudioData`) or share `?seed=` challenge URLs with friends.
- **9:16 IG Story Export:** One-click HTML5 Canvas generator for shareable scorecards.
- **Hardware-First UI:** Recessed OLED spectrum analyzer, dBFS L/R peak meters, and tactile channel strips.

## 🚀 Run or Deploy in 30 Seconds

No `npm install`, no build step, no server.

1. Fork or clone this repo.
2. Open `index.html` locally, or enable **Settings → Pages → Deploy from `main` (`/root`)** to host it free on GitHub Pages.

## 🤝 Contributing

PRs are welcome—especially new procedural synth tracks in `TRACK_CATALOG` or new DSP challenge channels.
