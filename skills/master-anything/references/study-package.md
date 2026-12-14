# Study package spec

The artifact is the deliverable. It is a page the person keeps, re-opens,
and studies from for weeks, so it earns real design care.

## Content

### 1. Header
- Topic, module label ("Module 2 of 9" when part of a curriculum)
- Mentor line from the persona
- "What's new (as of {{TODAY}})" panel
- Progress strip: MCQ score, cards reviewed, weakest concept (live)

### 2. Core deep-dive
1. **What it is**: precise definition, version or date it arrived.
2. **Why it exists**: the pain it removed and what people did before.
3. **How it works internally**: the plumbing below the API.
4. **Key levers and trade-offs**: each knob and what it costs.
5. **When to use / when not to**: decision criteria plus at least one case
   where an alternative wins.
6. **Failure modes and gotchas**: what bites in production and in exams.
7. **Performance / cost model**: rough numbers, how billing or cost works,
   top optimisation levers.
8. **Security model**: defaults, common misconfigurations.
9. **Version map**: what changed across recent versions.
10. **Worked example**: working code or configuration (state the version),
    or an architecture walkthrough of a real request path.
11. **Analogy**: a physical-world comparison next to the technical
    explanation.

Skip a sub-heading only when it truly doesn't apply (a pure algorithm has
no billing model), and don't pad.

For a design problem ("design a URL shortener"), section 2 becomes an
architecture walkthrough: requirements, estimates, API, data model,
components, data flow, scaling, failure handling, trade-offs.

### 3. Nested topic map
- Prerequisites, siblings/alternatives, deeper subtopics, adjacent topics.
- One sentence per item on *why* it connects.
- Render as a collapsible tree or a diagram (Mermaid or inline SVG).

### 4. MCQs
- 15–25+ for a substantial topic; fewer only for a narrow one.
- Mix: ~30% foundational, ~40% applied/scenario, ~30% expert/gotcha.
- For programming topics, a large share are code-based ("what prints?",
  "what's wrong?").
- Each has: `id`, `concept` (tag used by the matrices), `difficulty`,
  4 options each tagged with the concept a learner would be thinking of
  if they picked it, the correct option, and an explanation covering why
  the answer is right and why the strongest distractor is wrong.
- Answers hidden until the person commits.

### 5. Flashcards
- Atomic: one fact, default, limit, contract, or "X vs Y" per card.
- Each tagged with `concept`.
- Flip to reveal; after flipping, self-grade buttons: Again / Hard / Good /
  Easy (these feed the recall matrix).

### 6. Recall matrix and confusion matrix
See `recall-and-confusion.md`.

### 7. Sources
A short list of the official pages used, with dates.

## Page behaviour

- One self-contained HTML file: markup, styles and behaviour together.
- Persistent navigation (sidebar or tabs) across sections.
- Code blocks readable, horizontally scrollable inside their own box.
- Works on a phone.
- State (answers, self-grades) in browser storage under the key
  `master-anything:{{topic-slug}}`, guarded so the page keeps working
  (in memory) if storage is unavailable. Include an "Export progress (JSON)"
  button so the person, or a check-out session, can carry progress forward,
  and an "Import" button to restore it.
- Multi-topic requests: one anchored section per topic in the deep-dive,
  with a unified topic map, MCQ set, flashcard deck, and matrices.

## Publishing

- Publish as an artifact when the app supports artifacts (a hand-built
  HTML page, not a typed doc). Otherwise save one HTML file named after
  the topic and share it.
- Load a design skill first if available (`artifact-design`,
  `frontend-design`).
- Reply with one line on what the page contains. Don't restate content.
- Follow-up subtopic → new module artifact, unless the person asks to add
  it to the existing one.

## Quality gate before publishing

- Every MCQ has exactly one correct answer, and the explanation matches it.
- Code answers were reasoned through and, where possible, tested.
- Numbers that change often carry "as of".
- Every MCQ and flashcard has a concept tag that exists in the recall matrix.
