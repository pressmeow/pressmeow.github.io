---
title: One web app, two app stores
description: How tuttiday went from a band group chat problem to iOS, Android and the web, and the bugs that only showed up once it was in the stores.
tags: [tuttiday, devlog, capacitor]
---

I sing in a band, and at some point I also became the person who schedules rehearsals. The music is the easy part. Getting everyone into one room at the same time is not.

We planned everything in the group chat. Someone asks when people are free, answers trickle in, the thread fills up with memes, and three days later nobody is sure what we decided. So in September I started building tuttiday: everyone marks the times that work, the leader confirms one, and the details stay in one place.

## One app, three doors

A scheduling app only works if the whole band uses it, and every band has someone who won't install anything. So tuttiday is a Next.js + Supabase web app first, and the iOS and Android apps are Capacitor shells that load the live site. That person can just open a link.

It also means most fixes ship with a web deploy. No new build, no review queue.

## Things I decided not to build

**A band chat room.** It came up early, and I wrote out why not. Every Korean band already has a KakaoTalk group, and a chat room would compete with it and lose. What people actually want to talk about is a specific song, rehearsal or gig, and that's exactly what a group chat is bad at, because the message scrolls away. So the plan is comments attached to the song or rehearsal itself, where they're still there three weeks later.

**A shared metronome across everyone's phones.** The request was one click that plays in sync on every phone. I did the math before writing code: Bluetooth earbuds add 100 to 300 ms and drift, device output latency is 20 to 200 ms and the web can't read it, and your ears notice a flam at 10 to 20 ms. Phones clicking separately would pull players apart by exactly that error. One speaker in the room has zero error by definition. So it's a metronome on one device, scheduled on the audio clock 100 ms ahead, and it runs off the BPM each song already has saved.

## Things that broke

**A crash from a camera I never used.** App Review rejected a build because the app crashed when a reviewer tapped "upload photo" and picked Take Photo. I never call a camera API. The upload is a plain `<input type="file" accept="image/*">`, and iOS adds Take Photo to that sheet by itself. Without a camera usage description in Info.plist, iOS kills the app the moment the camera opens. Searching the code for "camera" found nothing. The lesson I wrote down: permissions come from buttons a user can reach, not only from APIs you call.

**Back never left the app.** An Android user told me the back button never exits. The cause was in the Capacitor app plugin: when there's no page left to go back to, it swallows the press and does nothing. Now the app handles back itself: close an open sheet, go back a page, and exit on a second press, with a small message telling you that's what the next press does.

**Links that opened nothing on iPhone.** After the App Store release I found that tapping a tuttiday.com link didn't open the app at all. The verification file was served correctly, but the app never claimed the domain, so iOS never read it. That fix needed a new iOS build, which went out as 1.0.1.

## Where it is now

The first band outside my own signed up in November, all six members in about an hour. They answered a poll together, added eleven songs and a gig. That was the first time someone I don't know used it end to end, and it was on the web, not in either store.

tuttiday is on the [App Store](https://apps.apple.com/kr/app/tuttiday/id6818943301), [Google Play](https://play.google.com/store/apps/details?id=com.tuttiday.app) and the [web](https://tuttiday.com). If your band also loses plans in the group chat, give it a try. 🎤
