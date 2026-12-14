---
layout: guide
nav: guides
permalink: /use-cases/language-learning/
title: "Track language-learning hours and level up a language"
full_title: "How to track language-learning hours and see progress | RPG Tasks"
description: "Make the language a skill in RPG Tasks, run the focus timer whenever you study, and every hour becomes 30 XP. With the setup, how long each level takes at 15, 30 and 60 minutes a day, and what a break costs."
eyebrow: Use case · Languages
heading: "How do I track my language-learning hours and see progress?"
parent_title: Use cases
parent_url: /use-cases/
updated: 2026-12-14
model_version: "1.7.6"
related:
  - title: "Skill rust calculator"
    url: /tools/skill-rust/
  - title: "RPG Tasks in numbers: XP, levels, rust"
    url: /numbers/
  - title: "Track study hours by subject"
    url: /use-cases/study-hours/
---

Make the language a skill in RPG Tasks, set its type to Language, and start the Flow timer every time you study. Each hour becomes 30 XP in that skill, so its level shows how much time you have put in, and the activity calendar shows the days you studied. RPG Tasks does not teach the language. You keep your course, tutor or textbook, and use the app to count the hours.
{: .answer}

## How do I set it up?

1. **Create the skill.** In Skills, create a skill named after the language, for example Spanish, and choose the skill type **Language**. The type only decides how fast the skill rusts when you stop.
2. **Create a project for each way you study,** such as "Spanish course", "Reading" and "Tutor", and link each one to the Spanish skill. Flow runs on a project, so you need at least one.
3. **Run Flow while you study.** Start it when you open the book and stop it when you close it. The timer counts up, so you do not have to decide the length first.
4. **Add repeating quests for the small daily things.** "Review flashcards" at difficulty 1 earns 6 XP each time. "Write five sentences" at difficulty 2 earns 12 XP. Link them to the same skill.
5. **Look back once a week.** Open the activity calendar, filter it by Spanish, and see which days are marked.

## How long does each level take?

Flow pays 30 XP per hour. Level 5 needs 700 XP and level 10 needs 2,700 XP, which is 90 hours of study. With the timer alone:

| If you study | XP per week | Level 5 after | Level 10 after |
| --- | --- | --- | --- |
| 15 minutes a day | about 52 | 13 weeks | 51 weeks |
| 30 minutes a day | 105 | 7 weeks | 26 weeks |
| 1 hour a day | 210 | 3 to 4 weeks | 13 weeks |

Quests come on top. Five flashcard reviews a week at 6 XP each add 30 XP.

A level counts your effort. It is not a CEFR level and it does not say how well you speak. Two people at level 10 have both studied about 90 hours; what they learned in that time depends on how they studied.

## What happens if I take a break?

A skill you stop practising slowly rusts: the app shows less XP for it until you come back. Language skills rust slowly.

| Time without study | XP hidden by rust |
| --- | --- |
| 2 weeks | 2.6% |
| 1 month | 10% |
| 3 months | 34.6% |
| 1 year | 48.7% |
| The most, ever | 50% |

An example: your Spanish is at level 10 with 2,700 XP, and you stop for a month. The app now shows 2,430 XP, which is level 9. Nothing was deleted. Once you study again, every XP you earn also removes one XP of rust, so 4 and a half hours of study bring you back to level 10.

Rust is a game rule, not a measurement of how much Spanish you forgot. [Try your own numbers in the calculator]({{ '/tools/skill-rust/' | relative_url }}).

## Where does RPG Tasks fall short for languages?

- **It has no lessons, flashcards or speaking practice.** It tracks the time you spend with whatever you learn from.
- **It has no Pomodoro rounds.** Flow counts up without breaks or a countdown.
- **The free version limits Flow sessions.** Quests are not limited, but if you want to run the timer every day you will need Premium, or extra sessions from rewarded ads when they are available.
- **It runs on phones only.** There is no web or desktop version for lessons you take at a computer; you would start the timer on your phone.

## Does it work for more than one language?

Yes. Make one skill per language. Each has its own level, its own calendar filter and its own rust, so you can see at once which language you have been neglecting.
