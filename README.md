# Master Anything

A Claude skill that turns any technical topic into a mastery track.

Name a topic (AWS, Java, Spring Boot, Kafka, Kubernetes, system design, SQL,
React, Python, LLMs, agentic AI, networking, anything) and Claude:

1. **Analyzes your request**: works out the topic, goal, level and scope, and
   asks at most three follow-up questions only when a wrong guess would
   derail the result.
2. **Forges a god-level mentor**: a topic-specific expert persona (for
   example a Principal AWS Solutions Architect or a JVM internals expert)
   whose standard sets the depth of everything that follows.
3. **Researches the latest sources**: official docs, release notes, specs
   and current exam guides, so the material reflects today's versions.
4. **Builds a study page** with:
   - a core deep-dive (internals, trade-offs, failure modes, cost,
     security, version map, worked example, analogy)
   - a nested topic map
   - 15 to 25+ MCQs with explanations
   - flip-and-grade flashcards
   - a **recall matrix** (spaced-review checkpoints, Day 0 to Day 30)
   - a **confusion matrix** (look-alike concepts and your own live mix-ups)
   - a "What's new" panel with dated sources
5. **Offers a study schedule**: a day-by-day plan with a morning check-in
   and a night check-out, where your Claude app supports scheduled tasks.

## Example requests

- "Master AWS VPC for SAA-C03"
- "Teach me Java virtual threads in depth"
- "Quiz me on Kubernetes networking"
- "Make me an expert in LangGraph"
- "Study plan for system design, interview in 3 weeks"

## Good to know

- The study page is a single, self-contained web page you can keep and
  reopen.
- Your quiz answers and flashcard grades stay on that page in your own
  browser. The page can save them to a file so a later check-in can pick
  up where you left off.
- Personas are archetypes ("15+ years, has run X at scale"), never real
  people or claims of employment at real companies.

## Privacy

- **No personal data.** The skill doesn't ask for, read or store names,
  emails, phone numbers or addresses, and it tells Claude not to copy such
  details into anything it creates.
- **Nothing leaves your Claude session.** The skill has no backend of its
  own and sends nothing to its author. Research uses Claude's built-in web
  search, and searches carry only the study topic.
- **Where study data lives.** Quiz answers and flashcard grades stay on the
  study page in your browser. If you choose a schedule, the plan and
  progress (topic, modules, dates, concept scores) go in a folder or doc
  you choose.

## License

[MIT](LICENSE)
