---
layout: guide
nav: guides
permalink: /use-cases/study-hours/
title: "Track study hours by subject"
full_title: "How to track study hours by subject | RPG Tasks"
description: "Make each subject a skill and each course a project in RPG Tasks, then run the focus timer when you study. You get hours per subject by day, week and month, a level per subject, and an honest look at what a long break costs."
eyebrow: Use case · Studying
heading: "How do I track study hours by subject?"
parent_title: Use cases
parent_url: /use-cases/
updated: 2026-12-14
model_version: "1.7.6"
related:
  - title: "One project, many skills: how session credit works"
    url: /blog/one-project-many-skills/
  - title: "RPG Tasks vs Forest"
    url: /blog/rpg-tasks-vs-forest/
  - title: "RPG Tasks in numbers: XP, levels, rust"
    url: /numbers/
---

Make each subject a skill in RPG Tasks and each course, exam or paper a project, then start the Flow timer when you sit down to study. The time is credited to the subject as XP, 30 per hour. Stats show your focus time by day, week and month and compare projects, and the activity calendar shows the days you studied each subject. The app does not block other apps or run Pomodoro rounds.
{: .answer}

## How do I set it up?

1. **Create a skill per subject:** Maths, Physics, Writing. Choose the skill type **Knowledge** for subjects you learn from books and lectures, and **Language** for a foreign language.
2. **Create a project per course, exam or paper** and link it to its subject. Flow runs on a project.
3. **If a project needs two skills, split it.** A thesis can give 70% of its XP to Writing and 30% to Research. Or pick one skill for a single session: today was only research.
4. **Group the projects into an area** called University or School. You can start Flow on the whole area when you do not want to choose a course first.
5. **Turn deadlines into quests.** "Hand in problem set 4" with a date, a reminder and a difficulty. Finishing it earns XP in the same subject.

## What does a week look like in numbers?

An example week of 10 hours, all with the timer:

| Project | Skill | Focus time | XP earned |
| --- | --- | --- | --- |
| Calculus course | Maths | 4 hours | 120 |
| Mechanics course | Physics | 3 hours | 90 |
| Thesis | Writing 70%, Research 30% | 3 hours | 63 and 27 |

A skill reaches level 2 at 100 XP, level 5 at 700 XP and level 10 at 2,700 XP. At 4 hours a week, Maths in this example reaches level 5 in about 6 weeks and level 10 in about 23 weeks. [The full level table]({{ '/numbers/' | relative_url }}#levels) has every step.

Quests add to this: a quest earns 6 XP at difficulty 1 and 30 XP at difficulty 5. A hard problem set counts as much as an hour of timed study.

## What happens over the holidays?

Knowledge skills rust faster than languages. If you earn no XP in a subject:

| Time without study | XP hidden by rust |
| --- | --- |
| 1 week | 3.4% |
| 2 weeks | 11.9% |
| 1 month | 33.3% |
| 2 months | 53.3% |
| The most, ever | 66.7% |

This is the harshest part of the model for students: after a two-month summer break, a subject shows about half of its XP and will have dropped several levels. Nothing is deleted. When term starts, every XP you earn also removes one XP of rust, so the level climbs back at double speed.

When you are done with a subject for good, Premium lets you move it to the skill vault. The vault archives the skill and keeps its history, so it no longer sits in your list.

Rust is a game rule, not a measurement of what you forgot. [See the formula and try your own numbers]({{ '/tools/skill-rust/' | relative_url }}).

## Where does RPG Tasks fall short for studying?

- **It does not block distracting apps.** If your phone is the problem, use a blocker or [Forest]({{ '/blog/rpg-tasks-vs-forest/' | relative_url }}) for the session.
- **It has no Pomodoro rounds and no countdown.** Flow counts up until you stop it.
- **It has no shared study rooms.** The only social feature is the weekly league, where you see other players' focus time.
- **It does not read your timetable.** There is no calendar import; quests and reminders are entered by hand.
- **The free version limits Flow sessions and active skills.** A full set of subjects with daily timer use needs Premium.
- **It runs on phones only.**

## Is it useful for learning to code?

Yes, in the same way. Make Coding a Knowledge skill, make each course or side project a project, and run Flow while you work. If a side project also needs design or writing, give it a split, or choose the skill per session.
