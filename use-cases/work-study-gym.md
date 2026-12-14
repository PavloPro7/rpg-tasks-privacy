---
layout: guide
nav: guides
permalink: /use-cases/work-study-gym/
title: "One app for work, study and gym"
full_title: "Work, study and gym in one app: see where your week went | RPG Tasks"
description: "Put work, study and training into RPG Tasks as areas, projects and skills, and the stats show which of them got your hours this week. With the setup, an example week in XP, and what the app cannot track."
eyebrow: Use case · Balance
heading: "Which app shows where my week went: work, study or the gym?"
parent_title: Use cases
parent_url: /use-cases/
updated: 2026-12-14
model_version: "1.7.6"
related:
  - title: "One project, many skills: how session credit works"
    url: /blog/one-project-many-skills/
  - title: "Compare RPG Tasks with other apps"
    url: /compare/
  - title: "RPG Tasks in numbers: XP, levels, rust"
    url: /numbers/
---

RPG Tasks can, if you run its timer while you work, study and train. You put each part of your life in as projects, start Flow on the one you are doing, and the stats compare the focus time each project got by day, week or month. Each skill behind them, such as Coding, English or Strength, gets its own level. The app only knows what you time or tick off. It does not track anything automatically.
{: .answer}

## How do I set it up?

1. **Create the skills you want to grow.** For example Coding (type Knowledge), English (Language) and Strength (Body). The type decides how fast a skill rusts when you neglect it.
2. **Create projects for what you actually do:** "Client app", "English course", "Gym". Link each to its skill. A project can feed more than one skill.
3. **Group them into three areas:** Work, Study, Fitness.
4. **Run Flow on whatever you are doing now.** One timer, and you only change the project.
5. **Use quests for things that are done, not timed.** "Gym" repeating on Monday, Wednesday and Friday at difficulty 3 earns 18 XP each time, without a timer.
6. **On Sunday, open the stats.** Compare the projects for the week and see which one got the time.

## What does a week look like in numbers?

An example week. Flow pays 30 XP per hour, and a quest pays 6 XP for each point of difficulty.

| What | How it was logged | Skill | XP earned |
| --- | --- | --- | --- |
| Client app | 12 hours of Flow | Coding | 360 |
| English course | 5 hours of Flow | English | 150 |
| Gym | 3 quests at difficulty 3 | Strength | 54 |

The stats for that week show 12 hours against 5, which is the honest answer to "where did the week go?" The gym does not appear in focus time because it was logged as quests. Time your workouts with Flow instead if you want them in the same chart: three one-hour sessions would be 90 XP.

Your Hero level adds everything together. It uses all the XP you ever earned in every skill, 564 in this week, and rust does not lower it.

## What happens to the part I neglect?

It rusts, and fitness goes first. Strength is a Body skill, and Body skills rust fastest. Coding is a Knowledge skill and rusts at a normal pace. English is a Language skill and rusts slowly.

| Time without it | Strength | Coding | English |
| --- | --- | --- | --- |
| 2 weeks | 20.5% | 11.9% | 2.6% |
| 1 month | 44.7% | 33.3% | 10% |
| 3 months | 63.2% | 60% | 34.6% |
| The most, ever | 66.7% | 66.7% | 50% |

The numbers are the share of a skill's XP hidden by rust. A skill with rust is the app's way of pointing at the part of your life you dropped. It comes back at double speed: while rust is left, every XP you earn also removes one XP of rust.

These are game rules, not sports science. [See the formula and try your own numbers]({{ '/tools/skill-rust/' | relative_url }}).

## Where does RPG Tasks fall short here?

- **Nothing is automatic.** It does not read your calendar, count steps or connect to a health app. A week you did not log looks like a week you did nothing.
- **It is not a workout tracker.** It records that you trained and for how long, not sets, reps or weights.
- **It is not for teams.** Work projects in it are your own list; you cannot share or assign tasks.
- **The free version limits Flow sessions and active skills.** Timing three parts of your life every day needs Premium.
- **It runs on phones only,** so at a desk you start the timer on your phone.

## Is this better than a plain time tracker?

Not if you bill clients by the hour: a time tracker with reports and exports is the right tool for that. RPG Tasks fits when the question is about you and not about an invoice: am I actually putting time into the things I said mattered?
