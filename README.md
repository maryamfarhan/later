# 🦥 Later.

> **The anti-productivity app.** Productivity apps make procrastinators feel worse. **Later.** gives you company, chaos, and a banger soundtrack instead — with **zero guilt and no Done button**.

- **Live demo:** https://YOUR-USERNAME.github.io/YOUR-REPO/ *(replace with your real GitHub Pages link)*
- **Demo video:** [Add 2–3 min demo video link here]
- **Screenshot:** [Add screenshot here]
- **Ticket / prompt nod:** [Add your 1-line overheard ticket reference here]

---

## Why Later.?

Every to-do app turns unfinished tasks into shame. **Later.** flips the script: dump what you're avoiding, laugh about it with a custom song, take a guilty side quest around the planet, and hang out with other avoiders so you don't feel alone.

No accounts. No API keys. No streaks. **No Done button — only snoozing.**

---

## Features (3 Tabs)

### 🌀 Chaos Pit
- **Dump it all:** Add `To do` or private `Bugging me` tasks, snooze them (`Not now`), and watch your **Avoidance Energy** meter climb. Includes a one-click **Load 3 relatable tasks** demo button for first-time visitors.
- **Hear your failures:** Turns your avoided tasks into a song across 4 vibes — **Old-school boom bap**, **Trap**, **Dramatic ballad**, and **Qawwali energy** — complete with the **Huss huss!** chorus.
- **Audio Studio & Fixer:** Collapsible studio with voice selector, separate **Beat** and **Huss** volume sliders, vibe-matched beat preview, **Record huss** (mic), and **Upload huss/beat** (saved locally via IndexedDB).
- **Zero-voice fallback:** If a browser has no speech synthesis voices, Later. automatically plays a soft synth melody + beat + **Huss huss** chant so the audio still feels alive.

### 🎪 Side Quest Circus
- **Interactive 3D Canvas Globe:** Drag with momentum (mouse or touch) or spin to land on **25 curated destinations** (including **Pakistan / K2**) with real lat/lon coordinates, region filters, passport stamps, fun facts, cheeky avoidance tips, and read-aloud audio.
- **Procrastivities:** Random silly quests, Avoidance Points, ranks (from *Casual Dodger* to *Grandmaster of Later*), photo proof gallery, and delete buttons.
- **Memories (Polaroid Studio):** Upload a photo — or skip the photo entirely, pick a colored Polaroid backdrop, and decorate with **24 emoji stickers + 10 funny stamps** (up to 25 per card), set optional browser reminders, and **download a PNG card**.

### 🛋️ Couch Club
- **The Lounge:** Real-time presence, nudges, and venting powered by public `ntfy.sh` SSE — with a clearly labeled **offline demo crowd** fallback and automatic background retries if the network is unreachable.
- **One-tap invite link:** Share the Lounge with friends to avoid work together.
- **Your Later Wrapped:** Generates your anti-productivity archetype and stats, with **Copy text** and a **downloadable 1080×1350 PNG poster**.

---

## Privacy, Limitations & Honesty

- **Local-first:** Your task list, photos, stickers, stamps, and custom audio clips stay in **your own browser** (`localStorage` / `IndexedDB`).
- **Private items stay private:** In the Lounge, `Bugging me` tasks are **never shared** — only your oldest `To do` (max 40 chars) is shown, and a checkbox turns sharing off completely.
- **Public Lounge moderation limit:** Because the demo uses a public `ntfy.sh` topic (no backend/auth), the topic name is visible in the source and only has client-side profanity filtering + a 1.5s vent cooldown. A production version would move to **Supabase Realtime** with authentication, rate limiting, and server-side moderation.

---

## Tech Stack
- Single-file **HTML5 + CSS3 + Vanilla JS** (zero build step, zero frameworks, zero external runtime dependencies except Google Fonts).
- **Web Audio API** (synthesized boom bap / qawwali / huss chorus / synth melody fallback) + **Web Speech API** + **HTML5 Canvas** (3D-projected globe, Polaroid & Wrapped PNG exports) + **IndexedDB / localStorage** + **ntfy.sh SSE**.

## Run Locally
Open `index.html` in any modern browser (Chrome or Edge recommended for built-in speech voices). No install needed.
