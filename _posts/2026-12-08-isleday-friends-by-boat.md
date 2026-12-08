---
title: Friends come by boat
description: Isleday 1.1 adds friend islands, a real soundscape and snow that follows the weather outside. Plus how I ship features to people who haven't updated yet.
tags: [isleday, devlog, swiftui, supabase]
---

Two weeks ago I wrote about how [Isleday's island grew]({% post_url 2026-11-25-isleday-same-island %}). Since then it got three updates: 1.0.9, 1.1.0 and 1.1.1, which went out yesterday. This is what changed and a few things I learned shipping them.

## Visiting, not competing

The most requested feature was friends. The easy version is a leaderboard, and I didn't want that. Isleday has one rule I keep: nothing in the app tells you that you missed. A streak ranking against your friends breaks that rule in one screen.

So friends don't compare. They visit.

- Your friends' islands sit along the edge of the map as little boats.
- Tap one and your Podo sails over. The boat lands at the dock with a splash, your Podo walks up to theirs and says hi, and your pet tags along.
- Once a day you can leave one gift and one stamp. The gift sits by their dock for a day.
- Next time they open the app, a paper plane in the mailbox tells them who came by and what they left.

![Sailing to a friend's island, the mailbox, and leaving a gift](/img/posts/isleday-friends-store.png)

The arrival is a short steps-only animation, with no tweening: waves, foam, a few gulls and a splash.

![The boat arriving at a friend's dock](/img/posts/isleday-boat-arrival.gif)

Their island shows up in *your* time and *your* weather, and it never shows their habits. What gets shared is a snapshot of the island itself, nothing about what anyone checked or skipped. If they're resting that day, their Podo is just sitting on a sun lounger.

One thing I fixed late: visits only appeared when you reopened the app. Now, while the app is open, it checks for visits every minute and refreshes right away when a visit notification comes in.

## An island that sounds like one

Funny one. The ambience player has been in the app since October 16. It had no sound files, so for six weeks it was faithfully playing nothing.

1.1.0 finally filled it. There are 21 seamless ambience loops, one for each of the 14 islands plus day, night, the map, rain, snow, fireflies and the campfire. The physical sounds (footsteps on sand and wood, small waves, the pond, the mailbox) are now real recordings. Rewards, UI and Podo's voice stay 8-bit on purpose, so the island sounds real and the game still sounds like a game. Every pet also got its own tap sound, 15 of them.

## Snow that matches your window

The winter islands used to snow every day from December to February. Now snow follows the actual weather where you are. It snows when it's snowing or 2°C or colder. Cloudy or foggy days get snow one day in three. Clear or rainy days get none. If the app can't get the weather, it falls back to the calendar.

It's a small thing, but looking at your island and then out of the window and seeing the same sky is exactly the feeling I want.

![Snow on the island on a cold day](/img/posts/isleday-real-weather.png)

## Shipping to people who haven't updated

This is the part I'm most proud of, even though nobody will ever see it.

Isleday keeps its items (outfits, props, pets) in the database, not in the app. That's great for adding things without a release. But an older app that gets an item it can't draw is a broken screen.

So every new item row carries a minimum app build, and the app sends its build number with every request. A row-level security policy reads that header: an app without it sees 0 new items, and build 117 sees all 26. I can ship the rows ahead of time and switch whole features on with one flag after the update has spread.

The other side is telling those people to update. Notices and push campaigns can now target "anyone below version X". When I set it up, 25 people were still on something older than 1.1.0.

That also turned up a bug. A device's app version was saved when it registered for push, and the registration key didn't include the version. So after an update the record never changed, and people who had already updated would still get told to update. Now the app re-registers when its version changes, and the server tracks the last build it actually saw.

## Also in there

- 3/4-view houses and castles on all 14 islands, and pond creatures with sensible limits
- A new calendar with seasonal stamps for perfect days, ribbons for streaks, and marks for friend visits
- Six body colors for Podo, shown everywhere: island, widgets, watch and on friends' islands
- A cuteness pass on the art: softer outlines, rounded corners, and blush on everyone who has cheeks

![The new calendar: stamps for all-done days, ribbons for runs, and a boat on days a friend visited](/img/posts/isleday-calendar-v2.png)

## Where it is now

1.1.1 is live in 174 regions in Korean, English and Japanese. Next up is a new shell shop with a weekly rotation. It's already in the app, waiting for its switch.

If you'd like a friend to visit, Isleday is on the [App Store](https://apps.apple.com/app/isleday/id6816646663). Leave your island link in the comments and I'll come by. 🏝️
