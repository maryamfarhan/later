# Later.

**The app that helps you avoid things, together.**

Every productivity app makes procrastinators feel worse. Later. does the opposite. You dump what you are avoiding, a sloth hangs around judging nobody, and you find out you are far from the only one stuck.

Live demo: add your GitHub Pages link here

## The one job

Later. gives procrastinators company. Put in the thing you are avoiding and you instantly see other people avoiding things right now, vent to them, and nudge them with reverse psychology ("Don't you dare start yet").

## What you can do

- **Dump it all.** Add tasks and things bugging you. There is no done button. Each one gets a Not now button, and the snooze count grows.
- **Live Lounge.** See who else is avoiding something right now, read the venting feed, and send a nudge. It runs in the browser with no sign up.
- **Hear your failures.** Your list becomes a rap or a qawwali with a huss huss chorus. Record your own huss huss, or drop a huss.mp3 and a beat.mp3 next to index.html for real audio.
- **Procrastivities.** Get a dumb thing to do instead, log it with a photo, and climb from Casual Dodger to Grandmaster of Later.
- **Memories.** A photos-app style card for the day you avoided something. Decorate it with stickers, save it as an image, or get a reminder.
- **Wrapped.** A recap of what you avoided, snoozes, and your procrastination personality.

## How it is built

- One HTML file with plain JavaScript. No framework and no build step.
- No AI calls and no API keys, so it cannot break on demo day.
- The Lounge uses the free public ntfy.sh pub/sub service over server-sent events. Presence, venting and nudges are small JSON messages.
- Your list, photos and stickers are stored in your own browser only. Photos are never sent to the Lounge.
- Audio is generated with the Web Audio API (dholak, claps, harmonium drone, huss huss bursts).

## Honest limitations

- The public Lounge relies on a free service with rate limits. If it is unreachable, the app falls back to a clearly labeled demo crowd.
- Anyone online can read the Lounge, so it is built for silly messages and nothing personal.
- A production version would move the Lounge to a small backend such as Supabase with moderation.

## Run it

Open index.html in a browser, or turn on GitHub Pages for this repo.
