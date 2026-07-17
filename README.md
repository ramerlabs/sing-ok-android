# Sing-OK: The Free Online Karaoke App That Turns Any Phone Into a Party Mic

![Sing-OK product](assets/sing-ok-product.png)

If you have ever tried to run karaoke at home, you already know the pattern. One laptop becomes the “stage.” Someone sits next to it all night as the unofficial DJ. Friends shout song titles across the room. Links get lost in group chat. Ads interrupt the chorus. By the third song, half the group is on their phones instead of waiting for a turn.

We built **Sing-OK** because karaoke should feel like a party, not a tech support session.

**Sing-OK** is a free online karaoke app built around shared rooms: one host controls the big screen, everyone else joins from their phones, and the queue keeps moving. No cluttered storefronts. No “premium unlock” wall just to search a song. Open [sing-ok.com](https://sing-ok.com), create a room, and pass the mic.

This repository is the **public Android App Bundle** drop for Sing-OK — the Google Play–ready package you can upload when publishing the mobile app.

---

## The Problem With Most Karaoke Setups

Traditional karaoke nights usually fail for the same reasons:

- **One device, many egos.** Everyone wants the next song, but only one person has the keyboard.
- **App store friction.** Many karaoke apps bury tracks behind subscriptions, coins, or ads.
- **Hardware theater.** Dedicated machines are fun until you move — or the library feels stuck in 2009.
- **YouTube-only chaos.** Karaoke videos work, but a fair queue across ten friends is messy without a shared system.

We wanted a middle path: YouTube’s catalog, a fair queue, and the phones people already carry.

---

## What Is Sing-OK?

**Sing-OK** is a browser-first karaoke room system with an Android app wrapper for a full-screen, app-like host experience.

Here is the core loop:

1. The **host** creates a room and gets a short room code plus QR invite.
2. **Singers** join on their phones — type the code or scan the QR.
3. Anyone in the room can search songs and add them to the shared queue.
4. The host plays on the main screen (TV, laptop, or tablet) with play, pause, next, and fullscreen.
5. The queue advances so the night does not stall between tracks.

Accounts are optional for casual play. When you sign in — including with **Google Sign-In** — you can save favorites for the next room.

---

## Why a Free Online Karaoke App Still Matters

People do not need another complicated social-audio platform. They need something that works when guests are already at the door.

A good **free online karaoke app** should:

- Start in under a minute
- Work on phones without forcing every guest to install something
- Keep the host in control of the main speaker or TV
- Stay readable in a dark living room
- Avoid turning every chorus into an ad break

That is the bar we set for Sing-OK. The website is the fastest path for guests. The Android package in this repo is for publishing through Google Play when you are ready.

---

## Features Worth Showing Off

### Room codes and QR join

Hosts should not spell a long URL over loud music. Sing-OK generates a compact room code and QR so friends can join from across the couch.

### Shared queue that feels fair

Karaoke dies when one person monopolizes the playlist. Singers add from their own devices while the host sees what is playing, what is next, and what can be skipped.

### Host TV controls that stay usable

Play, pause, next, and fullscreen are built for the person running the screen. Pause means pause — until you hit play again.

### YouTube search inside the product

Guests search without leaving the room UI, which reduces the “I’ll just open YouTube in another tab” habit that breaks shared sessions.

### Favorites and Google login

Regular hosts can save songs and sign in quickly with Google instead of rebuilding the same list from memory.

### Solo mode when you are warming up

Solo karaoke on the homepage is there for practice, late-night warmups, or testing a song before it hits the queue.

---

## Android App Bundle in This Repo

### Download

**[releases/sing-ok.aab](releases/sing-ok.aab)** — Sing-OK Android App Bundle (Play-ready)

| Detail | Value |
|--------|--------|
| Package ID | `com.singok.app` |
| App name | Sing-OK |
| Format | `.aab` (Android App Bundle) |
| Content | Loads the live app at [sing-ok.com](https://sing-ok.com) |

### How `.aab` files work

An **Android App Bundle** is what Google Play asks you to upload. Play then builds optimized install packages for each device.

- Upload `sing-ok.aab` in [Google Play Console](https://play.google.com/console) → your app → **Internal testing** or **Production** → **Create release**.
- You generally **cannot** sideload an `.aab` the way you install an `.apk`.
- Guests who want to sing tonight can use **[sing-ok.com](https://sing-ok.com)** in Chrome — no store listing required.

Start with **Internal testing**, add trusted testers, then promote when your listing, privacy policy, and content rating are ready. Sing-OK’s privacy and terms pages are on the main site for that checklist.

---

## How a Typical Night Runs

**Scene 1 — Setup (2 minutes).** Host opens Sing-OK on the TV browser or Android app, creates a room, and shows the QR. Someone drops the code in group chat as backup.

**Scene 2 — The pile-on.** Friends join and each queue a couple of songs. The list fills without the host typing every title.

**Scene 3 — The spotlight.** Host hits play. The room hears the track; the singer follows the shared video. When it ends, the next song is ready.

**Scene 4 — The comeback.** Someone logs in, grabs a favorite from last week, and jumps back into the queue.

That rhythm — join, queue, sing, repeat — is the whole product.

---

## Who Sing-OK Is For

- **House party hosts** who want a fair queue without becoming full-time DJs
- **Friend groups** tired of ad-heavy karaoke apps
- **Community nights** that need a quick shared-screen workflow
- **Publishers** who need a Play-ready Android bundle for Sing-OK

If you need a full venue rack with wired mics and DSP, that is a different category. If you need “everyone is singing in five minutes,” you are in the right place.

---

## Getting Started Tonight

1. Open **[https://sing-ok.com](https://sing-ok.com)** on the host screen.
2. Tap **Create a Room** and share the QR or code.
3. Let guests join on their phones and queue songs.
4. Use the host controls to keep the night moving.
5. Optional: sign in with Google to save favorites.

**Publishers / testers:** download [`releases/sing-ok.aab`](releases/sing-ok.aab) and upload it to Google Play Console.

---

## Closing Notes

Karaoke is social glue. The tech should disappear so the room can get loud. We built Sing-OK to remove the awkward setup layer — and this public repo exists so the Android App Bundle is easy to grab when you put Sing-OK on Google Play.

Create a room. Pass the mic. Keep the queue fair. If it makes your next night easier, tell a friend.

**Try it live:** [sing-ok.com](https://sing-ok.com)  
**Android App Bundle:** [releases/sing-ok.aab](releases/sing-ok.aab)

---

### Tags

`free online karaoke app`, `karaoke party app`, `online karaoke room`, `YouTube karaoke queue`, `QR karaoke join`, `Sing-OK`, `Android App Bundle`, `Google Play karaoke`
