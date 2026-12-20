# 🦥 Later.

> **The anti-productivity app.** Dump what you're avoiding, hear it as a rap or a qawwali, spin a globe, and avoid things together. No Done button, only snoozing.

**Live demo:** https://maryamfarhan.github.io/later/  | 
**Demo video:** https://youtu.be/zn0cCjEnjCo

Productivity apps turn unfinished tasks into shame. **Later.** flips that: laugh at your list, take a side quest around the planet, and hang out with other avoiders so you don't feel alone.

Built from scratch for the Banao buildathon (20 Dec 2026).

---

## Features

### 🌀 Chaos Pit
- **Dump it all:** add To do or private "Bugging me" tasks, snooze them ("Not now"), and watch your Avoidance Energy meter climb. A one-click demo button loads 3 relatable tasks.
- **Hear your failures:** turns your avoided tasks into a song in 4 vibes: old-school boom bap, trap, dramatic ballad, and qawwali (with Urdu script and a "Huss huss!" chorus).
- **Audio Studio:** voice selector, separate beat and huss volume sliders, record your own huss, or upload your own huss or beat.

### 🎪 Side Quest Circus
- **3D globe:** drag it or spin to land on 25 destinations (including Pakistan / K2), with passport stamps, fun facts, and cheeky avoidance tips.
- **Procrastivities:** silly quests, Avoidance Points, and ranks from Casual Dodger to Grandmaster of Later.
- **Memories:** make Polaroid cards with stickers and stamps, and download them as PNG.

### 🛋️ Couch Club
- **The Lounge:** live presence, nudges, and venting, with a labeled demo crowd as a fallback.
- **Later Wrapped:** your anti-productivity archetype and stats, as a shareable 1080×1350 poster.

---

## Tech

Single-file HTML, CSS and vanilla JavaScript. No build step, no framework.
Web Audio API (synthesized beats and chants), Web Speech API, HTML Canvas, IndexedDB / localStorage, and ntfy.sh (live Lounge).

## Privacy and limitations

- **Local-first:** tasks, photos, stickers, and audio clips stay in your browser.
- **Private tasks stay private:** "Bugging me" tasks are never shared in the Lounge.
- **Public Lounge:** the demo uses a public ntfy.sh topic, with only a client-side profanity filter. A production version would use authentication and server-side moderation.
- **Urdu voice:** the Urdu text always shows. Spoken Urdu needs an Urdu voice installed on the device, and otherwise it sings the romanized lines.

## Run locally

Open `index.html` in any modern browser (Chrome or Edge recommended).
