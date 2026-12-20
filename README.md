# 🦥 Later.

> **The anti-productivity app.** Dump what you're avoiding, hear it as a rap or a qawwali, spin a globe, and avoid things together. No Done button, only snoozing.

**Live demo:** https://maryamfarhan.github.io/later/

**Demo Video:** https://youtu.be/zn0cCjEnjCo

Productivity apps turn unfinished tasks into shame. **Later.** flips that: laugh at your list, take a side quest around the planet, and hang out with other avoiders so you don't feel alone.

## Try it in 30 seconds
Tap **🎬 30-sec demo** at the top. It loads three relatable tasks, switches to **Qawwali energy** and plays your song, with Urdu lyrics and the "Huss huss!" chorus.

## Features

### 🌀 Chaos Pit
- **Dump it all:** add `To do` or private `Bugging me` items, snooze them with "Not now", and watch the Avoidance Energy meter climb.
- **Hear your failures:** your tasks become a song in four vibes: Old-school boom bap, Trap, Dramatic ballad, and **Qawwali energy**.
- **Urdu qawwali:** lyrics show in real Urdu script (Nastaliq) with a romanized line underneath. If your device has an Urdu voice (`ur-PK`), it sings the Urdu. Otherwise it sings the romanized version.
- **Audio Studio:** voice picker, separate beat and huss volume, record or upload your own huss and beat (stored in IndexedDB).
- **Zero-voice fallback:** with no speech voices, it plays a synth melody, beat and huss chant instead.

### 🎪 Side Quest Circus
- **Interactive globe:** drag it or spin for 25 destinations (including Pakistan/K2), with passport stamps, facts and avoidance tips. New stamps trigger confetti.
- **Procrastivities:** silly quests, points, ranks from *Casual Dodger* to *Grandmaster of Later*, and a photo gallery.
- **Memories:** Polaroid studio with 24 emoji stickers and 10 stamps, with or without a photo, and PNG export.

### 🛋️ Couch Club
- **The Lounge:** live presence, nudges and venting over public `ntfy.sh`, with a clearly labeled demo crowd when offline.
- **Later Wrapped:** your avoidance archetype and stats as text or a 1080×1350 PNG poster.

## Privacy and limits
- Tasks, photos, stickers, stamps and audio stay in **your browser** (`localStorage` / `IndexedDB`). Nothing is uploaded to a server.
- `Bugging me` items are **never** shared in the Lounge. Only your oldest `To do` (40 characters) is shown, and you can turn sharing off.
- The Lounge uses a public `ntfy.sh` topic with client-side profanity filtering and a 1.5 s vent cooldown. A production version would use authenticated realtime with server-side moderation.
- Spoken Urdu needs an Urdu voice installed on the device. Windows and Android can add one. Most Macs have none, so the romanized fallback is used.

## Tech
Single-file HTML, CSS and vanilla JS with no build step. Web Audio API (synthesized beats and huss), Web Speech API, Canvas (globe, Polaroid and Wrapped exports), IndexedDB, and `ntfy.sh` over SSE. Fonts from Google Fonts.

## Run locally
Open `index.html` in Chrome or Edge. No install needed.
