# Prompt analyzer

People ask to "learn Kafka" with a very specific outcome in mind: pass
CCDAK in three weeks, survive a system design round on Friday, or ship a
consumer service at work. The words don't carry that. The analyzer recovers
it before any expensive work starts.

## Step 1: Restate the raw request to yourself

Write it down as received. Do not start answering it yet.

## Step 2: Extract the slots

| Slot | What to look for | Default when absent |
|---|---|---|
| `{{TOPIC}}` | The technology, concept, product, or domain | none (critical) |
| `{{SUBTOPICS}}` | An explicit list ("cover IAM, VPC, S3") | the crawler builds the syllabus |
| `{{GOAL}}` | interview, certification, project, job switch, teaching others, curiosity | "interview-ready understanding" |
| `{{EXAM_CODE}}` | SAA-C03, CKA, OCP 21, CCDAK, AIF-C01 … | none (critical if the goal is certification) |
| `{{LEVEL}}` | "new to", "rusty", "5 years of", job title | "working developer" |
| `{{SCOPE}}` | single concept vs whole domain | concept if the noun is narrow, curriculum if broad |
| `{{DEADLINE}}` | dates, "next week", "Friday" | none |
| `{{TIME_BUDGET}}` | hours per day, days per week | 1.5 h/day on weekdays, 3 h on weekend days |
| `{{FORMAT}}` | "just tell me", "PDF", "slides", "flashcards only" | full artifact |
| `{{CONTEXT}}` | stack they use at work, language preference for examples | the topic's most common language |

Also read prior context: earlier messages, attached files, an exam guide
they pasted. Take only what shapes the study plan (stack, level, goal,
exam). If the context includes personal details such as a name, email,
phone number or address, don't copy them into anything you create. Anything already said is not missing.

## Step 3: Score the vagueness

For each slot: 0 = present, 1 = inferable with a safe default, 2 = missing
and a wrong guess changes the whole package.

- Any slot scored 2 → ask.
- Only 0s and 1s → proceed and state the defaults in the `Assumptions:` line.

Typical 2s:
- Topic is an umbrella with no anchor ("cloud", "AI", "backend").
- Goal is certification but the exam is not named, and several exist.
- The person says "make this better" or "help me with this" about
  something not visible.
- Two readings produce very different packages ("Spring" the framework vs
  Spring Boot reactive; "Python" for data science vs for backend APIs).

## Step 4: Ask (only when needed)

- At most three questions in one round. Offer 2–4 likely answers each plus
  a "you decide" option. Use the app's multiple-choice question feature
  when there is one.
- Always fold the schedule question into the same round when you are
  asking anything (see `scheduler.md`).
- After the answers, do not ask again. Fill anything still unanswered with
  defaults and say so.

Question templates:

1. "Which part of {{TOPIC}} do you want to master first?" options from the
   top 3 areas the crawler or your knowledge suggests + "Whole thing, build a
   curriculum".
2. "What is this for?" Interview / Certification (name it) / Building
   something at work / Curiosity.
3. "Where are you starting from?" New to it / Used it a bit / Use it daily,
   want expert depth.
4. "Do you want a study schedule with morning check-ins and night
   check-outs?" Yes, I'll give my schedule / Yes, build one / No.

## Step 5: Show the mastery brief

Before you start building, show:

```
Mastery brief: {{one or two sentences: topic, goal, level, scope, deliverables}}
```
`Assumptions:` {{comma-separated defaults you chose}}

Then build from the brief, not from the raw wording.

## Worked examples

**Raw:** "aws"
- TOPIC: AWS (umbrella, scored 2), GOAL missing (2).
- Ask: (1) which area or a full curriculum, (2) goal with SAA-C03 /
  SAP-C02 / interview / work, (3) schedule question.

**Raw:** "explain hashmap internals for my java interview friday"
- TOPIC: Java HashMap internals (0), GOAL interview (0), DEADLINE Friday (0),
  LEVEL default (1).
- Proceed. Brief: "Interview-ready deep-dive on Java HashMap internals
  (Java 8+ treeification, resize, hash spreading, concurrency pitfalls)
  with MCQs, flashcards and matrices." Then ask the schedule question after
  delivery (there is a deadline, so suggest a 3-day plan as the build-one
  option).

**Raw:** "make me god level in kafka"
- TOPIC Kafka (0, broad → curriculum), GOAL (2: CCDAK? interview? build?).
- Ask goal + level + schedule in one round. Build the syllabus from the
  crawl; deliver module 1 (architecture: brokers, partitions, replication,
  ISR) now.
