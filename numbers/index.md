---
layout: guide
nav: guides
permalink: /numbers/
title: "RPG Tasks in numbers"
full_title: "RPG Tasks in numbers: XP per hour, level table, skill rust and league rules"
description: "Every number RPG Tasks uses to turn effort into progress: 30 XP per hour of focus, 6 to 30 XP per quest, the XP and hours behind each level up to 50, how fast each skill type rusts, and the weekly league rules."
eyebrow: The rules of the game
heading: "RPG Tasks in numbers"
updated: 2026-12-14
model_version: "1.7.6"
cta_title: "See the numbers work on your own goals"
related:
  - title: "Skill rust calculator"
    url: /tools/skill-rust/
  - title: "Use cases: language, study, music, work and gym"
    url: /use-cases/
  - title: "Which app should I use? Direct answers"
    url: /answers/
---

An hour of focus in RPG Tasks is 30 XP. A finished quest is 6 to 30 XP, depending on its difficulty. A skill reaches level 10 at 2,700 XP, which is 90 hours of focus, and level 20 at 10,450 XP. A skill you stop practising rusts, but never by more than two thirds of what you earned. These numbers are the same for every player and come straight from the app, version 1.7.6.
{: .answer}

## How much XP do you earn?

| Action | XP |
| --- | --- |
| 1 hour of Flow (focus timer) | 30 |
| 1 minute of Flow | 0.5 |
| Quest, difficulty 1 | 6 |
| Quest, difficulty 2 | 12 |
| Quest, difficulty 3 | 18 |
| Quest, difficulty 4 | 24 |
| Quest, difficulty 5 | 30 |

A quest at the highest difficulty is worth the same as one hour of focus. Subtasks earn XP the same way, by their own difficulty.

Where the XP goes:

- **Flow XP** follows the project you ran the timer on. If the project feeds several skills, the XP is split by the percentages you set. You can also give one session to a single skill.
- **Quest XP** goes to the skill linked to the quest. If the quest has its own skill and also sits in a project that feeds several skills, 80% goes to the quest's skill and 20% is shared across the project's skills.
- **A quest with no skill, in a project with no skills, earns no XP.** It is still a normal to-do item.

## How much XP does each level need? {#levels}

Every skill starts at level 1. Going from level 1 to level 2 takes 100 XP, and each next level takes 50 XP more than the one before:

<p class="formula">XP from level n to level n + 1 = 100 + 50 × (n − 1)</p>

| Level | XP for this level | Total XP to reach it | The same in focus time |
| --- | --- | --- | --- |
| 2 | 100 | 100 | 3 h 20 min |
| 3 | 150 | 250 | 8 h 20 min |
| 4 | 200 | 450 | 15 h |
| 5 | 250 | 700 | 23 h 20 min |
| 10 | 500 | 2,700 | 90 h |
| 15 | 750 | 5,950 | 198 h 20 min |
| 20 | 1,000 | 10,450 | 348 h 20 min |
| 25 | 1,250 | 16,200 | 540 h |
| 30 | 1,500 | 23,200 | 773 h 20 min |
| 40 | 2,000 | 40,950 | 1,365 h |
| 50 | 2,500 | 63,700 | 2,123 h 20 min |

Focus time assumes all the XP comes from the timer. Quests shorten it.

At one hour of focus a day, a skill reaches level 10 in about 13 weeks, level 20 in just under a year and level 30 in a little over two years. There is no highest level.

## How is the Hero level calculated?

Your Hero level uses the same table. Hero XP is all the XP you ever earned in every skill, including skills you archived, plus bonus Hero XP.

- **Rust does not lower the Hero level.** Rust hides XP on a skill; the Hero counts what you earned.
- **Bonus Hero XP:** winning a week in the league adds 150 Hero XP, if 10 or more players took part in your group that week.

## How fast do skills rust?

A skill you stop earning XP in shows less XP over time. How fast depends on the skill type you chose.

| Skill type | Half of the rust after | Hidden after 1 month | Hidden after 1 year | Rust can hide at most |
| --- | --- | --- | --- | --- |
| Body (gym, yoga, running) | 21 days | 44.7% | 66.4% | two thirds |
| Knowledge (programming, studying) | 30 days | 33.3% | 66.2% | two thirds |
| Language (English, Spanish) | 60 days | 10% | 48.7% | half |
| Motor (guitar, cooking, driving) | 120 days | 2% | 30.1% | one third |

<p class="formula">rust share = max share × d² ÷ (d² + h²)</p>

Here *d* is the number of days without earning XP in the skill and *h* is the "half of the rust after" value from the table.

- **Earned XP is never deleted.** Rust is worked out from the date of your last activity.
- **Rust is repaid at double speed.** While any rust is left, each XP you earn also removes one XP of rust.
- **The level follows the XP shown,** so a long break can cost levels until you practise again.

This is a game model, not science. [The skill rust calculator]({{ '/tools/skill-rust/' | relative_url }}) draws the curve for any break.

## What are the weekly league rules?

| Rule | Number |
| --- | --- |
| Players in one group | up to 30 |
| One league week | Monday 00:00 to Monday 00:00, UTC |
| What is ranked | minutes of Flow in that week |
| Most that one session can count | 6 hours |
| Most that one day can count | 16 hours |
| Prize for first place | League winner badge |
| Extra prize | 150 Hero XP, if 10 or more players took part |
| Nickname | 3 to 20 characters |

Only sessions run with the timer and left unedited count. The league is optional and part of Premium.

## The app in numbers

| | |
| --- | --- |
| Languages | 15 |
| Platforms | 2: iPhone and Android |
| Skill types | 4: Body, Knowledge, Language, Motor |
| Quest difficulty levels | 5 |
| People who make it | 1 |

## What is not on this page yet?

This page has the rules of the game, not statistics about the people who play it. Numbers such as the most common skills or the usual length of a focus session only mean something with enough players behind them. They will be added here, as totals and averages with a date, when that is the case. Nothing on this page is estimated or invented.
