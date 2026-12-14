# Recall matrix and confusion matrix

Two instruments that tell the person (and the night check-out) exactly
what they know, what is fading, and what they mix up.

## When to create them

Create both when the topic has more than ~5 concepts or any look-alike
concepts. Skip only for a single narrow fact-style question, and say so in
one line.

## Concept list

Before writing MCQs and flashcards, list the module's concepts (8–30).
Each gets a stable `id` (kebab-case) and a display name. Every MCQ,
flashcard, and confusion pair references these ids.

## Recall matrix

**Shape:** rows = concepts; columns = review checkpoints
Day 0 (today), Day 1, Day 3, Day 7, Day 14, Day 30.

**Cell value:** recall strength 0–4 from the most recent evidence at that
checkpoint:
- Flashcard self-grade: Again = 0, Hard = 2, Good = 3, Easy = 4
- MCQ: correct = 3, correct on an expert question = 4, wrong = 0
- Several items on one concept at one checkpoint → average, rounded down

**Colour:** 0 red, 1–2 amber, 3 light green, 4 green; empty = not yet due.

**Next due:** each row shows the next checkpoint date. A row with its
latest value ≤ 1 restarts at Day 1 (it is due tomorrow).

**Row summary:** "Mastered" when the Day 14 and Day 30 cells are ≥ 3.

**In the page:** a table with sticky first column; clicking a row filters
the flashcard deck and MCQs to that concept ("drill this").

## Confusion matrix

### Static view (authored)

A table of concept pairs (or triples) learners commonly mix up:

| Pair | The one test that separates them | Memory hook | Separating question |
|---|---|---|---|
| SQS vs SNS vs EventBridge | Pull queue vs push fan-out vs rules-based event routing | "Queue waits, Topic shouts, Bridge routes" | "One event must reach 3 services and be filtered by content: which?" |
| `volatile` vs `AtomicInteger` | Visibility only vs visibility plus atomic read-modify-write | "volatile sees, atomic does" | "Does `volatile int count; count++` stay correct across threads?" |

Aim for 4–12 pairs per module. The crawl and your persona's scars are the
best sources: favour real exam and interview traps.

### Live view (measured)

A square grid: rows = concept actually tested, columns = concept the
person's chosen option represented. Diagonal = correct. Off-diagonal cells
count mistakes. Built from MCQ answers using each option's concept tag.

- Highlight the top three off-diagonal cells as "Your top mix-ups".
- Each highlighted cell links to the static pair entry if one exists, or
  generates a one-line distinguishing test if not.

## Data shape (browser storage and export)

```json
{
  "topic": "aws-vpc",
  "module": 2,
  "concepts": [{"id": "nat-gateway", "name": "NAT Gateway"}],
  "recall": {
    "nat-gateway": [{"date": "2026-12-14", "checkpoint": 0, "score": 3}]
  },
  "mcq": [{"id": "q7", "tested": "nat-gateway", "chosen": "internet-gateway", "correct": false, "date": "2026-12-14"}],
  "cards": [{"id": "c12", "concept": "nat-gateway", "grade": "hard", "date": "2026-12-14"}]
}
```

The "Export progress" button saves a copy of this data. A check-in or check-out
session reads it (pasted by the person or saved in the state folder) to
pick due concepts and top confusions.

## How check-ins use them

- Morning warm-up: up to 3 questions from concepts due today (lowest
  scores first) + up to 2 from the top live confusion cells.
- Night check-out: re-test the day's weakest 3 concepts, update the matrix
  in the state file, and move tomorrow's plan toward the red rows.
