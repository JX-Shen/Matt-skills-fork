# In Progress

Beta. These skills are public on purpose: try them and tell me what breaks. They're excluded from the plugin and the top-level README until they graduate to a stable bucket, they get no docs pages, and they can change or disappear without warning.

The plugin won't give you these. Install one directly:

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

- **[briefing](./briefing/SKILL.md)**: Produce a briefing for a named non-technical decider: a decision document that ratifies a design with its cost stated, a progress report, or a delivery review. Ships one renderer for HTML, Markdown, Word and PDF plus a GitHub-comment preview, a per-channel review loop, a reader model per decider kept in their project, figures drawn from evidence, a shape lint and a cold read, a directory convention with immutable dated releases, and the summary-section discipline that survives review.
- **[whiteboard](./whiteboard/SKILL.md)**: Whiteboard a design for the user as one hand-written SVG diagram (or an HTML page with the diagram inline, when it outgrows one screen) that separates the invariant mechanism from the per-case variables, with every claim traced to an existing record, self-checked as a render, served as a URL with a short reading guide.
- **[loop-me](./loop-me/SKILL.md)**: Grill yourself into implementable workflow specs over multiple sessions, using the current directory as a stateful workspace. User-invoked.
- **[writing-beats](./writing-beats/SKILL.md)**: Shape an article as a journey of beats, choose-your-own-adventure style. Pick a starting beat, write only that beat, then pivot to the next, until the article reaches a natural end.
- **[writing-fragments](./writing-fragments/SKILL.md)**: Grilling session that mines you for fragments (heterogeneous nuggets of writing) and appends them to a single document as raw material for a future article.
- **[writing-shape](./writing-shape/SKILL.md)**: Take a markdown file of raw material and shape it into an article paragraph by paragraph, arguing format choices at each step.
- **[claude-handoff](./claude-handoff/SKILL.md)**: Hand the current conversation off to a fresh background agent that picks up the work immediately, seeded with a handoff summary via `claude --bg`. User-invoked.
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**: Wire dependency-cruiser into a TypeScript repo so each package is a deep module: implementation hidden in subfolders, reachable only through its entry-point files, tests exercising it through those. User-invoked.
- **[new-repo-scaffold](./new-repo-scaffold/SKILL.md)**: Set up a new repository with the Working Philosophy, engineering-skill docs, a project charter, and a confirmed GitHub destination. User-invoked.
- **[software-factory](./software-factory/SKILL.md)**: Shared language for designing a software factory: the tasks it runs and the services it plugs into. Call it alongside a grilling session. User-invoked.
- **[chief-of-staff](./chief-of-staff/SKILL.md)**: Delegate the work to fresh subagents and remember what it taught you in a dated wiki, so the next session picks up the thread. User-invoked.
