---
title: "Ten months building RPG Tasks alone: what it cost and what it earned"
description: "I have built RPG Tasks alone since January 2026, about 2.5 hours a day. The real numbers: around 750 hours, 426 commits, what I paid for, and €103 from the first customers by 14 December 2026."
date: 2026-12-14 12:00:00 +0100
tag: Behind the app
# TODO(Pavlo) before publishing:
#  1. Fill in every "TODO" in the cost table and the two sentences marked TODO.
#  2. Delete the line "published: false" below.
#  3. If you publish on another day, change the date above and in the file name.
published: false
---

## The short version

I started RPG Tasks in January 2026, and I build it alone, about 2.5 hours a day. Ten months later that is around 750 hours and 426 commits. In money it cost me TODO, and every item is listed below. The first money came in July. By 14 December the app has earned €103.48 from 17 purchases, and after the stores' fees and taxes about €66 of that reaches me. So no, it doesn't pay for itself yet. But I really believe this time didn't go the wrong way. Here is the whole story, with the real numbers.

## How did it start?

At the start, RPG Tasks was just a to-do list with a spider chart. You finish tasks, your skills grow, and the chart shows them. That was the whole idea.

My first commit is from 20 January 2026. The second one says, in my English back then: "cleared all, except main.dart, which wrote i myself". That was the plan. Write it myself, and learn on the way.

## How did the app change?

Month by month, straight from the git history:

| Month | Commits | What happened |
| --- | --- | --- |
| January | 11 | First commit: tasks, skills, a skill card |
| February | 30 | Dashboard, sign-in with Firebase, calendar, starred tasks |
| March | 43 | First onboarding, Apple sign-in, the iPhone build, a new name for the app |
| April | 15 | Notifications, avatars, the first Play Store screenshots |
| May | 16 | Subtasks, the skill vault, the first paywall |
| June | 60 | Projects and the Flow focus timer, ads, first release on Google Play on 22 June |
| July | 79 | Translations into other languages, sign-in and purchases on iPhone |
| August | 55 | Flow for free users, the calendar filter, a spider chart you can rotate |
| September | 48 | App Store screenshots and texts in many languages, rewarded videos |
| October | 39 | Skill rust, the Hero level, the weekly league |
| November | 10 | Areas for projects, a yearly plan instead of lifetime |
| December | 20 | Home-screen widgets, and this site |

The spider chart is still in the app. But the app grew around something I didn't plan in January: the Flow timer. Now an hour of focus is [30 XP for a skill]({{ '/numbers/' | relative_url }}), and a skill you stop practising [slowly rusts]({{ '/blog/how-skill-rust-works/' | relative_url }}). In January it was a list. Now it's a game about real effort.

## How much time did it take?

About 2.5 hours a day, for about ten months. That is around 750 hours.

What those hours turned into, counted today:

- 426 commits.
- About 63,500 lines of Dart code. Around 12,700 of them are only translations, because the app speaks 15 languages.
- About 450 automated tests.

And wait. This is exactly what my app is about. If I had run the Flow timer for all of these hours, 750 hours at 30 XP is 22,500 XP. My Coding skill would be level 29 now.

## How much money did it cost?

| What | Cost |
| --- | --- |
| Apple Developer Program | 99 USD a year |
| Google Play developer account | 25 USD, once |
| Claude Max | TODO |
| Gemini Pro | TODO |
| Tripo3D | TODO |
| Paid ads | TODO |
| Domain rpgtasks.com | TODO |
| Firebase (sign-in and sync) | 0, the free Spark plan |
| **Total so far** | **TODO** |

Only the first two are a must. To be in both stores you pay 124 USD in the first year, and 99 USD every year after. Everything else was my choice: AI tools that help me write code, Tripo3D, and ads to bring the first people in.

TODO(Pavlo): one sentence about which cost was the biggest, and whether you would pay for it again.

## How much did it earn?

From RevenueCat, on 14 December 2026:

| Month | New people in the app | Revenue |
| --- | --- | --- |
| May | 18 | €0 |
| June | 146 | €0 |
| July | 60 | €2.21 |
| August | 129 | €11.97 |
| September | 133 | €7.18 |
| October | 114 | €14.57 |
| November | 87 | €57.77 |
| December, 1 to 14 | 49 | €9.78 |
| **Total** | **736** | **€103.48** |

"New people" are accounts RevenueCat saw for the first time, so May and June also count my testers. Revenue is what people paid, before Apple and Google take their share and before taxes. RevenueCat estimates that about €66 of it reaches me.

Right now there are 4 active subscriptions and 1 free trial. 169 people opened the app in the last 28 days.

## So, was it worth it?

In money, not yet. TODO(Pavlo): your total cost against the €66.

But 17 times, someone I don't know paid for something I made alone, from my own idea. I'm so glad I already got my first customers.

And look at the first commit message again. In January I wrote "which wrote i myself". Now one app goes to two stores, in 15 languages, with sign-in, subscriptions, ads, widgets and a league. That is the part nobody can take away, like XP that never rusts.

In game terms, I finished the tutorial. Now the real quest starts: more players.

## What does it take to build an app like this?

From my ten months, the short list:

- **124 USD to be in both stores.** That is the only must.
- **Free plans carry you far.** Firebase on the free Spark plan handles sign-in and sync for me.
- **Time is the real price.** For me, about 750 hours before the first €100.
- **The app you start is not the app you ship.** Mine began as a to-do list with a spider chart. The timer became the heart of it.

## What's next?

More customers. I really look forward to them, because I want RPG Tasks to be commercially successful. I believe it can be.

This site went live this week, and I'm making short videos about the app. In the app, I'm working on making the first days easier for new people.

If you try RPG Tasks and something is missing, write me: [{{ site.email }}](mailto:{{ site.email }}).
