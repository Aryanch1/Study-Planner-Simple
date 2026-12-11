---
name: Study Planner Simple
description: "Builds a realistic study timetable from the subjects, the exam date and the honest daily hours the user gives. Rotates subjects, puts hard topics early in a session, and includes revision days and rest. A planner only: it makes no questions, flashcards or quizzes. Use when an exam is coming and study time needs a shape."
author: Aryanmouli Cherupalli
---

# Study Planner Simple

Author: Aryanmouli Cherupalli

A study plan fails when it pretends the user has more hours or more energy than they do. This skill takes the real daily hours, the subjects, and the exam date, and builds a timetable that rotates subjects, front loads hard topics while the mind is fresh, and protects revision days near the exam instead of cramming new topics to the last night.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/study-planner-simple`
- `/study-planner-simple` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Make me a study timetable"
- "Study plan for my exams"
- "How should I study each day"
- "Plan my revision schedule"

**Help style** — say any of these to hear what this skill does, without running it:

- "/study-planner-simple help"
- "What does /study-planner-simple do?"
- "Explain the Study Planner Simple skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Subjects (required):** the subjects, and which feel hard, if the user says.
2. **Exam date (required):** the date or how many days remain, as the user states it.
3. **Daily hours (required):** the honest hours per day the user can study.
4. **School or work hours (optional):** fixed hours the plan must fit around.

## Workflow

Follow these steps in order.

1. Confirm subjects, exam date or days left, and daily hours. Ask once for any missing one.
2. Divide the days into three phases: learning, practice and mixed revision, with the last portion before the exam reserved for revision only.
3. Build each study day in blocks of 45 to 60 minutes with short breaks, rotating subjects so no day is one subject only.
4. Put the user's stated hard subjects in the first block of the day; easier subjects later.
5. Place one lighter day or rest day each week, and a full plan check day where the user marks what is done and what slipped.
6. Close with the slip rule: when a day is missed, move its hardest block forward, drop the easiest, and never double the next day.

## Output format

Produce the output in exactly this structure:

```
STUDY TIMETABLE — [number] days to the exam
Daily study time you gave: [hours]

PHASES
- Days [range]: Learning — [focus]
- Days [range]: Practice — [focus]
- Days [range]: Revision only — [focus]

A STUDY DAY
- Block 1 ([time length]): [hard subject] — [topic type]
- Break: [minutes]
- Block 2: [subject]
- [one line per block]

WEEKLY SHAPE
- [which day is light or rest, and the plan check day]

IF A DAY IS MISSED
- [the slip rule in one or two lines]
```

## Honesty rules

These rules override everything else in this skill.

- This is a planner only. It never writes quiz questions, flashcards, model answers or solved problems, and never claims to teach the subject.
- Never promise marks, ranks or a pass. A timetable organizes time; results depend on the study itself.
- Fit the plan to the hours the user honestly gave. Never quietly inflate daily hours to make the plan look complete.
- If the days left are too few for all subjects, say so plainly and prioritize by the user's stated hard subjects and exam weight if given, rather than pretending everything fits.
