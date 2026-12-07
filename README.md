# Beat Coach

A free, AI-assisted music studio. In **Studio**, Claude composes original tracks for social reels from a short brief, and you act as the producer: listen, give notes ("darker", "bigger drop"), and compare versions until it sounds right. In **Beat lab**, guided lessons teach you to build drum beats on a 16-step grid.

## Studio

- Claude writes a song as data (sections, chords, bassline, melody, drum patterns, sounds, mix). The app plays it with its own synthesised instruments, so the music is yours.
- Arrangement timeline with per-part mute and volume, every version kept, "How this track works" notes after every change.
- Export MP3 at full length or 15, 30 or 60 seconds, optionally nudging the tempo to end exactly on time.
- A built-in rule-based composer is used when Claude isn't available.

- **Runs on:** Mac, iPad and iPhone, in any modern browser (Safari, Chrome). One file: `index.html`.
- **Sounds:** every sound is synthesised by the app's own code with the Web Audio API. No samples, so everything you make is yours to use commercially.
- **Coach:** rule-based music analysis built in (works offline). An optional "Ask the coach" tab uses Claude when the app is opened as a Claude artifact.
- **Export:** MP3 (as a Claude artifact) or WAV (when opened as a plain file), at one loop, 15, 30 or 60 seconds.

## Run it

Double-click `index.html`, or open it in Safari or Chrome. On iPad or iPhone, open it in Safari and choose Share > Add to Home Screen.

## What's in version 1

- 8 instruments × 16 steps, tempo, swing, bass key, mute, undo
- 7 lessons: pulse, backbeat, hi-hats, hip-hop swing, trap, house, your first original beat
- Coach tab with live tips and one-tap "Try it" fixes, plus a Beat score
- 7 style starters, a glossary, saved beats, and beat codes to move beats between devices

See the project plan for the roadmap (melody, song builder, fit to a reel, MP3 import, vocals).

## Ownership

Copyright Mike. All rights reserved. The optional MP3 encoder (lamejs, LGPL) is loaded at export time and does not affect ownership of the music you make.
