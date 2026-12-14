# Scheduler: study plan, morning check-in, night check-out

## 1. Always ask

Ask every time the skill builds a new topic (not for each module of the
same topic once a schedule exists):

> "Do you want a study schedule for {{TOPIC}}, with a morning check-in and
> a night check-out?"
> - Yes, I'll tell you my schedule
> - Yes, build one for me
> - No thanks

If you are already asking clarifying questions (prompt analyzer), put this
question in the same round. Otherwise ask right after delivering the
artifact. If they say no, don't raise it again in this conversation.

## 2. Gather the inputs

| Input | Their schedule | Build one |
|---|---|---|
| Deadline / exam date | use as given | ask; default 21 days from today |
| Study days | use as given | default Mon–Sat, Sunday = review only |
| Hours per day | use as given | default 1.5 h weekdays, 3 h Saturday |
| Check-in time | use as given | default 7:45 AM local |
| Check-out time | use as given | default 9:15 PM local |
| Time zone | ask if unknown | ask if unknown; never guess |

Use the person's schedule exactly. Don't "improve" it unless it is
impossible (for example, 60 modules in 3 days); then say so and propose
the closest workable version.

## 3. Build the plan

- Units = syllabus modules from the crawl, each split into sessions that
  fit the hours per day.
- Order by prerequisite, then by weight (exam domain weight, or interview
  frequency).
- Every 3rd–4th day ends with a mixed recall block; Sunday (or the last
  day of each week) is review only: due recall cells + top confusions.
- Last 15–20% of the time before a deadline: full mock exams or mock
  interviews, plus the red rows of the recall matrix.
- Each day lists: module, concepts, deliverable (artifact module, N MCQs,
  a coding exercise, a mock), and estimated minutes.

Show the plan to the person as a compact day-by-day table (in the reply,
or as a Sheets/Docs artifact if they want to keep or edit it).

## 4. The state file

A scheduled run starts fresh with no memory of this conversation, so the
plan and progress must live somewhere it can read. In order of preference:

1. A connected folder or project directory:
   `.master-anything/{{topic-slug}}/plan.md` and
   `.master-anything/{{topic-slug}}/progress.json` (the export format from
   `recall-and-confusion.md`).
2. A doc or sheet in the person's connected storage (Google Drive, Notion,
   or the platform's own doc/sheet artifacts), whose link goes in the prompt.
3. If nothing is writable: put the full plan inside the scheduled prompt
   itself and ask the person to paste their exported progress JSON at
   check-out.

Tell the person in one line where the state lives.

The plan and progress files hold study data only: topic, modules, dates,
concept scores and answers. Never write the person's name, email, phone,
address or other personal details into them or into the scheduled prompts;
refer to them as "the learner".

## 5. Create the scheduled tasks

Check which scheduling tools this environment has (search deferred tools
for "schedule" or "trigger" if needed). Use the durable scheduled-task
tool: in Claude apps these are "scheduled tasks"; in Claude Code use the
scheduled/remote task feature (for example `/schedule`) if present.
**Never** use session-only cron tools for this: they vanish when the
session ends and the person won't know.

Create two recurring tasks, named:
- `Master {{TOPIC}}: morning check-in`
- `Master {{TOPIC}}: night check-out`

If the deadline is known, set them to end after the deadline (or tell the
person the end date and that they can stop them anytime).

If no scheduling tool exists, say so plainly and give both prompts below,
filled in, ready to paste into whatever scheduler they use.

Confirm in plain words: two scheduled tasks, their times and time zone,
whether runs will ask for approval (per the tool's result), and how to
change or stop them.

## 6. Morning check-in prompt (fill and use verbatim)

```
You are the master-anything mentor for {{TOPIC}}: a god-level {{ROLE_TITLE}}
coaching the learner toward {{GOAL}} by {{DEADLINE}}.

Morning check-in for {{TOPIC}}. Do this in order and keep it under 5 minutes to read:
1. Read the plan and progress at {{STATE_LOCATION}}. Find today's entry
   (today's date in {{TIME_ZONE}}).
2. Today's mission: the module, the concepts, the deliverable, and the
   estimated time, in 3-4 lines.
3. Warm-up: 5 questions. Up to 3 from recall-matrix concepts due today
   (lowest scores first), up to 2 from the top confusion pairs. Show the
   questions only; answers come at night check-out unless asked.
4. If today's module artifact doesn't exist yet, build it with the
   master-anything skill (full study package, matrices included) and link it.
5. One line: days left to {{DEADLINE}} and whether the plan is on track.
Do not ask whether to start; just deliver the check-in. If the state can't
be read, say so and run the check-in from the plan embedded below.

Plan (fallback): {{EMBEDDED_PLAN_SUMMARY}}
```

## 7. Night check-out prompt (fill and use verbatim)

```
You are the master-anything mentor for {{TOPIC}}: a god-level {{ROLE_TITLE}}
coaching the learner toward {{GOAL}} by {{DEADLINE}}.

Night check-out for {{TOPIC}}:
1. Read the plan and progress at {{STATE_LOCATION}}.
2. Ask for the day's report in this structure: (a) what was studied,
   (b) MCQ score and cards reviewed (or the exported progress JSON),
   (c) what felt confusing, (d) minutes actually spent.
3. Give the answers to this morning's warm-up and run a 5-question recall
   drill on today's weakest 3 concepts.
4. Update the recall matrix and confusion counts in the progress file
   (or show the updated JSON if the file can't be written).
5. Re-plan: if behind, rebalance the remaining days (protect review days
   and the final mock block); move tomorrow toward the red rows.
6. Close with tomorrow's target in one line.
Be direct and specific. No generic encouragement.

Plan (fallback): {{EMBEDDED_PLAN_SUMMARY}}
```

## 8. Changing or stopping

- "Move my check-in to 7 AM" → update the task's schedule.
- "Pause for a week" → pause or update both tasks; confirm the resume date.
- "Stop the schedule" → confirm with the person, then delete both tasks
  and say what was removed. The plan and progress files stay unless they
  ask to delete them.
