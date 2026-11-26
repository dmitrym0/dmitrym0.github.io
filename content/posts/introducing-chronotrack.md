+++
title = "ChronoTrack: notice your days, not your timers"
author = ["Dmitry Markushevich"]
date = 2026-11-26
lastmod = 2026-11-26T11:05:30-07:00
tags = ["development", "chronotrack", "projects"]
draft = false
+++

[ChronoTrack](https://chronk.cc) asks what you've been doing, so you never have to "start tracking".

Some days just disappear. If you're like me, you're bouncing from work meeting, to household chores to kids activities. At the end of the day I know I've done tons of stuff, but I honestly can't tell you where the time went.

I tried traditional time trackers. They require you to start a timer before each activity. I quickly failed because I couldn't manage the cognitive load. So a year ago, I flipped it around and built ChronoTrack. The idea is simple. Every 10 minutes ChronoTrack asks you what you've been doing.


## How it works {#how-it-works}

You setup a short list of activities: work, meetings, family time, exercise -- whatever fits. Every 10 minutes you get a notification that asks what you've been doing. There are no timers to start, and you don't have to remember too much. Just last the 10 minutes.

It's a webapp so it works on the desktop and mobile. There's a native iOS app on the way as well.

The app is forgiving by design. If you miss an entry, it backs off. The goal is to get a shape of the day, not a per-second billing information. If things get hectic, simply hit "untracked" and move on.

I designed chronotrack for myself. It might be for you as well, if your days seem to slip away, if you're a parent juggling work and family, someones who loses track of time easily, and anyone who's tried a time tracker and given up because they kept forgetting to start the timer.


## Looking back {#looking-back}

Every week ChronoTrack generates a weekly summary using the timing data. It's really just a few bullet points. You can also attach a short note to any timing entry to remember something special. My "family" category covers pretty much everything I do with the family but special momemtns deserve more effort, like my son scoring his first hockey goal of the season. These notes get highlighted in the weekly summary so the weekly report is less like a timesheet. I can barely remember what happened yesterday so going over these reports and seeing highlights really brings back what matters.


## You are what you do {#you-are-what-you-do}

This year I set myself two goals: meditate and practice flying fpv drones. Chronotrack allows me to keep these two goals top of mind. Using Chronotrack's API I built two small menubar widgets that show how much time I've spent on both in the past two weeks. As I write this, my last meditation was 10 days ago and there are 0 minutes of fpv practice in the past 2 weeks.

{{< figure src="/ox-hugo/2026-11-26_11-00-09_screenshot.png" width="30%" >}}


## A vibe coding experiment {#a-vibe-coding-experiment}

ChronoTrack started as an experiment in November 2025 with Opus 4.5. I was able to get going very quickly and Chronotrack became my daily driver since then. More recently I've been using OpenCode with GLM5.x models to continue building additional feautres. It's been fascinating watching LLM models and their capabilities expand and evolve over the last year. As soon as ChronoTracker worked I used it to track the development time of ChronoTracker iself.

I spent roughly 80 hours on Chronotrack itself with over 300 different check ins.

{{< figure src="/ox-hugo/2026-11-26_10-41-28_screenshot.png" width="30%" >}}


## Try it {#try-it}

ChronoTrack is in public beta and completely free. Sign up at [chronk.cc](https://chronk.cc). It's a beta, so I'd love to hear what works for you and what doesn't.
