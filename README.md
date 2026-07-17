# Sing-OK: The Free Online Karaoke App That Turns Any Phone Into a Party Mic

![Sing-OK product](assets/sing-ok-product.png)

If you have ever tried to run karaoke at home, you already know the pattern. One laptop becomes the “stage.” Someone sits next to it all night as the unofficial DJ. Friends shout song titles across the room. Links get lost in group chat. Ads interrupt the chorus. By the third song, half the group is watching TikTok instead of waiting for their turn.

We built **Sing-OK** because karaoke should feel like a party, not a tech support session.

**Sing-OK** is a free online karaoke app centered on shared rooms: one host controls the big screen, everyone else joins from their phones, and the queue keeps moving. No cluttered karaoke storefronts. No “premium unlock” wall just to search a song. Open [sing-ok.com](https://sing-ok.com), create a room, and pass the mic.

This repository is the **public Android App Bundle** drop for Sing-OK — the Google Play–ready package teams and testers can use when publishing the mobile app.

---

## The Problem With Most Karaoke Setups

Traditional karaoke nights usually fail for the same few reasons:

- **One device, many egos.** Everyone wants to pick the next song, but only one person has the keyboard.
- **App store friction.** Many karaoke apps bury the good tracks behind subscriptions, coins, or wall-to-wall ads.
- **Hardware theater.** Dedicated karaoke machines are fun until you move apartments — or until the disc library feels stuck in 2009.
- **YouTube-only chaos.** Playing karaoke videos from YouTube works, but managing a fair queue across ten friends is messy without a shared system.

We wanted a middle path: the power of YouTube’s catalog, the fairness of a real queue, and the convenience of phones people already carry.

---

## What Is Sing-OK?

**Sing-OK** is a browser-first karaoke room system with an Android app wrapper for people who want a full-screen, app-like experience.

Here is the core loop:

1. The **host** creates a room and gets a short room code plus QR invite.
2. **Singers** join on their phones — type the code or scan the QR.
3. Anyone in the room can search songs and add them to the shared queue.
4. The host plays on the main screen (TV, laptop, or tablet) with play, pause, next, and fullscreen controls.
5. The queue advances so the night does not stall between tracks.

Accounts are optional for casual play. When you do sign in — including with **Google Sign-In** — you can save favorites and carry your list into the next room.

---

## Why a Free Online Karaoke App Still Matters

People do not need another complicated “social audio platform.” They need something that works when guests are already at the door.

A good **free online karaoke app** should:

- Start in under a minute
- Work on phones without forcing every guest to install something
- Keep the host in control of the main speaker/TV
- Stay readable in a dark living room
- Avoid turning every chorus into an ad break

That is the bar we set for Sing-OK. The website remains the fastest path for guests. The Android package in this repo is for publishing and distributing the host/singer experience through Google Play when you are ready.

---

## Features Worth Showing Off

### Room codes and QR join

Hosts should not have to spell a 20-character URL over loud music. Sing-OK generates a compact room code and QR so friends can join from across the couch. It is the difference between “start the night” and “wait, what was the link again?”

### Shared queue that feels fair

Karaoke dies when one person monopolizes the playlist. With Sing-OK, singers add from their own devices while the host keeps a clean overview: what is playing, what is next, and what can be skipped if the room energy shifts.

### Host TV controls that stay usable

Play, pause, next, and fullscreen are built for the person running the screen. On phones, those controls stay reachable instead of hiding under the video. Pause means pause — until you hit play again.

### YouTube search inside the product

Guests search without leaving the room UI. That keeps the night flowing and reduces the “I’ll just open YouTube in another tab” fracture that breaks shared sessions.

### Favorites and Google login

Regulars can save songs and sign in quickly with Google. It is especially useful for hosts who run karaoke nights often and do not want to rebuild the same playlist from memory.

### Solo mode when you are warming up

Not every session needs a full party. Solo karaoke on the homepage is there for practice, late-night warmups, or testing a song before you put it in the queue.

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

### Important: how `.aab` files work

An **Android App Bundle** is what Google Play asks you to upload. Play then builds the optimized install packages for each device.

- Upload `sing-ok.aab` in [Google Play Console](https://play.google.com/console) → your app → **Internal testing** or **Production** → **Create release**.
- You generally **cannot** sideload an `.aab` onto a phone the way you install an `.apk`.
- Guests who just want to sing tonight can use **[sing-ok.com](https://sing-ok.com)** in Chrome — no store listing required.

If you are publishing Sing-OK for your community, start with **Internal testing**, add a few trusted testers, then promote the release when the listing, privacy policy, and content rating are complete. Sing-OK’s privacy and terms pages live on the main site for that store checklist.

---

## How a Typical Night Runs

We like to think in scenes, not feature lists.

**Scene 1 — Setup (2 minutes).** Host opens Sing-OK on the TV browser or Android app, creates a room, and shows the QR. Someone screenshots the code for the group chat as backup.

**Scene 2 — The pile-on.** Friends join and drop two or three songs each. The queue fills without the host typing every title.

**Scene 3 — The spotlight.** Host hits play. The room hears the track; the singer follows lyrics on the shared video. When the song ends, the next queued track is ready.

**Scene 4 — The comeback.** Someone remembers a favorite from last week, logs in, imports it, and jumps back into the queue.

That rhythm — join, queue, sing, repeat — is the whole product.

---

## Design Choices We Care About

We optimized for dim rooms and short attention spans:

- Dark UI with high-contrast accents so titles stay readable
- Big room codes and obvious host actions
- Mobile-first singer flows (search and queue without microscopic buttons)
- Session restore so a host who accidentally hits “home” can **Return to room** instead of rebuilding the night

We also treat security seriously for operators: admin access supports authenticator **2FA**, and Google login uses standard OAuth client configuration. The public site stays easy; the control panel stays locked down.

---

## Who Sing-OK Is For

- **House party hosts** who want a fair queue without becoming full-time DJs  
- **Friend groups** tired of ad-heavy karaoke apps  
- **Small venues / community nights** that need a quick shared screen workflow  
- **Builders and publishers** who want a Play-ready Android bundle for Sing-OK  

If you need a 40-track professional venue stack with wired mics and DSP racks, that is a different product category. If you need “everyone is singing in five minutes,” you are in the right place.

---

## Getting Started Tonight

1. Open **[https://sing-ok.com](https://sing-ok.com)** on the host screen.  
2. Tap **Create a Room** and share the QR or code.  
3. Let guests join on their phones and queue songs.  
4. Use the host controls to keep the night moving.  
5. Optional: sign in with Google to save favorites for the next party.

**Publishers / testers:** download [`releases/sing-ok.aab`](releases/sing-ok.aab) and upload it to Google Play Console for internal testing or production.

---

## Closing Notes

Karaoke is social glue. The tech should disappear so the room can get loud. We built Sing-OK to remove the awkward setup layer — and this public repo exists so the Android App Bundle is easy to grab when you are ready to put Sing-OK on Google Play.

Create a room. Pass the mic. Keep the queue fair. And if Sing-OK makes your next night easier, tell a friend — or open a second room and race the playlists.

**Try it live:** [sing-ok.com](https://sing-ok.com)  
**Android App Bundle:** [releases/sing-ok.aab](releases/sing-ok.aab)

---

### Tags

`free online karaoke app`, `karaoke party app`, `online karaoke room`, `YouTube karaoke queue`, `QR karaoke join`, `Sing-OK`, `Android App Bundle`, `Google Play karaoke`
