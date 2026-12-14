# Master Anything

A Claude plugin that turns any technical topic into a mastery track.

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
   and a night check-out, set up as scheduled tasks where your Claude app
   supports them.

## Install

- **On claude.ai:** once the listing is approved, add **Master Anything** from the
  Claude directory.
- **In Claude Code:** add the marketplace `Shriram0522/master-anything`, then
  install the plugin `master-anything@shriram0522-skills`. The
  [Claude Code plugin install guide](https://code.claude.com/docs/en/plugins/install)
  shows how.

## Use

Invoke it directly:

```
/master-anything:master-anything Kafka consumer groups for a senior interview
```

Or just ask naturally; the skill triggers on requests like:

- "Master AWS VPC for SAA-C03"
- "Teach me Java virtual threads in depth"
- "Quiz me on Kubernetes networking"
- "Make me an expert in LangGraph"
- "Study plan for system design, interview in 3 weeks"

## What's inside

```
master-anything/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # makes this repo installable as a marketplace
├── skills/
│   └── master-anything/
│       ├── SKILL.md         # the six-phase workflow
│       ├── references/      # prompt analyzer, persona forge, crawler,
│       │                    # study package spec, matrices, scheduler
│       └── templates/
│           └── persona-template.md
└── agents/
    └── topic-crawler.md     # parallel research agent for broad topics
```

## Notes

- The study page is a self-contained HTML file. In Claude apps with
  artifacts it is published as an artifact; in Claude Code it is written to
  your working directory.
- Progress (MCQ answers, flashcard grades) is kept in your browser's local
  storage. Use **Export progress** to carry it into a check-out session.
- Scheduled check-ins need a durable scheduling feature in your Claude
  environment. Where none exists, the skill gives you the two prompts to
  paste into any scheduler.
- Personas are archetypes ("15+ years, has run X at scale"), never real
  people or claims of employment at real companies.

## Privacy and data handling

- **No personal data.** The plugin doesn't ask for, read or store names,
  emails, phone numbers or addresses, and it tells Claude not to copy such
  details into anything it creates.
- **No outside services.** The plugin has no server, connector or hooks of
  its own and sends nothing to its author. Research uses Claude's built-in
  web search and fetch, and the search queries carry only the study topic.
- **Where study data lives.** Quiz answers and flashcard grades are saved in
  your own browser's local storage on the study page. If you set up a
  schedule, the plan and progress (topic, modules, dates, concept scores) go
  in a folder or doc you choose, inside your own Claude environment.
- **Nothing is retained by the author.** There is no backend, so nothing is
  collected or kept.

## Updating

Claude Code users get new versions through the normal plugin update flow
described in the [Claude Code plugin install guide](https://code.claude.com/docs/en/plugins/install).
Directory users get them after each new version is reviewed and published.

## License

[MIT](LICENSE)
