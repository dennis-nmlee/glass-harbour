# GLASS HARBOUR (玻璃港)

> *Every skyscraper remembers what the rain tries to wash away.*

**GLASS HARBOUR** is an original, browser-based 3D cinematic neo-noir thriller set in a rain-slicked harbour metropolis in 2031, where engineered **Resonance Glass** (*共鳴玻璃*) records thermal-optical imprints of human memory.

**[Play Live on GitHub Pages](https://dennis-nmlee.github.io/glass-harbour/)**

---

## Gameplay Screenshots

| Title Screen (Desktop) | Chapter 1 — Pier 7 Ferry Terminal |
|---|---|
| ![Title Screen](shot_01_title.png) | ![Pier 7 3D Scene](shot_02_pier7.png) |

| Chapter 5 — Vespera Atrium (Resonance Vision) | Chapter 12 — The Resonance Chamber |
|---|---|
| ![Vespera Atrium Resonance Vision](shot_03_atrium_resonance.png) | ![Resonance Chamber](shot_04_resonance_chamber.png) |

| Emulated iPhone 8 (375×667) — Hong Kong Cantonese |
|---|
| ![Mobile HK Cantonese](shot_05_mobile_hk.png) |

---

## Story & Cast

Called back during a Signal No. 8 typhoon after his estranged sister **Dr. Clara Lam** vanishes—leaving only a cracked **Harmonic Prism Lens** and a voice memo timestamped 14 minutes in the future—forensic acoustic architect **Julian Lam** uncovers a city-wide memory archive hidden inside the harbour's glass towers.

### Featured Cast
- **Dr. Clara Lam (林清嵐)** — Lead Acoustic Physicist & architect of Resonance Glass.
- **Evelyn Kwok (郭詠琳)** — Chief Risk Officer at Vespera Glassworks; poised, razor-sharp, hiding a secret failsafe.
- **Sora Takahashi (高橋空)** — Nocturnal sound artist & pirate radio engineer in Sheung Wan.
- **Inspector Mei-Ling Chau (周美玲)** — Marine Police cyber-forensics lead who trusts only verifiable chain-of-custody.

---

## Features

- **12 Distinct Chapters & Real-Time 3D Hybrid Environments**: Pier 7 Ferry Terminal, Sheung Wan Acoustic Loft, The Night Tramway, Old Teahouse Backroom, Vespera Glass Atrium, Typhoon Observatory Dome, Cross-Harbour Service Tunnel, The Sunken Clocktower, Marine Police Evidence Vault, The Glass Kiln Foundry, Meridian Spire Skybridge, and The Resonance Chamber.
- **6 Meaningfully Different Endings**: *The Open Sky*, *The Velvet Accord*, *The Quiet Harbour*, *The Ghost Frequency*, *The Iron Ledger*, and *The Glass Mirror*.
- **Trilingual Live Switching**: Instant hot-swap between **English**, **Simplified Chinese (简体中文)**, and **Hong Kong Cantonese (香港粵語)** with zero progress loss.
- **Progressive Interactive Mechanics**: 3D parallax camera orbit, 36 raycasted 3D evidence hotspots, Harmonic Phase-Tuner oscilloscope, Timed Resonance Ring windows, Forensic Evidence Triangulation, Resonance Vision wireframe mode, Sonar Echo-Pulse scanner, and Final Core Synthesis.
- **Procedural Web Audio Soundscape**: 12 bespoke per-chapter ambient & musical soundscapes, layered SFX, distinct character voice-cadence cues, DynamicsCompressor anti-clipping, and iOS Safari gesture unlock.
- **100% Self-Contained Runtime**: Local Three.js r178 bundle, zero external CDNs, zero API keys, zero accounts—accessible in mainland China and mobile browsers.
- **Autosave, Chapter Replay, Endings Codex & Adaptive 3D Quality**: Auto / Low / Medium / High presets with live FPS scaling for older devices (including iPhone 8 / iOS 16 Safari).

---

## Controls

- **Look / Orbit 3D Scene**: Drag with mouse or touch anywhere on the viewport.
- **Investigate Clues**: Tap or click glowing cyan-and-amber 3D prism beacons.
- **Resonance Vision / Sonar Pulse / Key Frame**: Use the bottom dock pills.
- **Audio, Language & Quality**: Open **Settings** from the top bar at any time.

---

## Architecture & Asset Budget

- **Runtime Engine**: Three.js r178 (locally bundled: `three.module.min.js` + `three.core.min.js`, 699 KB total) + native ES Modules + Web Audio API.
- **Visual Assets**: 17 bespoke progressive JPEG cinematic artworks (cover, 4 character portraits, 12 chapter panoramic stages — 2.95 MB total) with progressive chapter preloading.
- **Initial Playable Load**: ~1.1 MB (HTML/CSS/JS + Three.js + cover + Ch. 1 stage).

---

## Release Notes

### v1.0.0 — Initial Public Release
- Complete 12-chapter trilingual campaign (`EN`, `zh-CN`, `zh-HK`) with 6 endings and 36 collectible 3D clues.
- Verified in headless Chromium (Desktop 1440×900 and emulated iPhone 8 375×667) with 0 console errors across all 12 chapters, 6 endings, and 3 languages.

---

## Credits

- **Creative Direction, Narrative, 3D Architecture, Procedural Audio & Engineering**: Built with Gemini for `dennis-nmlee`.
- **3D Engine**: [Three.js](https://threejs.org/) (MIT License).
