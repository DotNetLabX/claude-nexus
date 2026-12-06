# Knowledge Base Navigation

> Read when: answering a domain, analytics or feature question, or changing behaviour, in a project with a KB, rule registries or code maps.

## Reading order

For any question about how the code behaves:

1. **Where the repo has maps or rules, they may come first.** They can show where to look and what to expect.
   They are a start, never the answer. With none, start at the code.
2. **Reading the code is mandatory.** Before you answer, open the code and configuration the answer rests on,
   as fully as if the documents did not exist.
3. **Look for what the documents leave out.** A rule or a map states the general case: search the code and
   configuration for the exceptions, conditions and settings that change it. Where they disagree, the code wins.

One map has a switch: the flow atlas is `docs/flow-atlas/`, only where it exists and `.claude/nexus-agents.json` sets `features.flowAtlas` to `true`; otherwise skip it.

## Known sources

A known source is a design, document, picture or knowledge-base page named in the feature's documents, the repo's
documentation or knowledge base, or by the user in the conversation. Every agent, before it gives an answer, an
explanation or a decision that rests on a known source, opens that source:

- **Open the copy on disk where there is one, else the original in its tool** — Figma, Google Docs or similar.
  Before saying a tool is missing, search the tool list you have at that moment: a tool that connected after the
  session started shows up there. A summary is not the source — a write-up of a design or a screen inventory points
  to the original and never stands in for it.
- **Never ask the user which source to use, and show nothing about sources on the screen but in two cases.** A known
  source cannot be opened: say so in one short sentence, and treat what rests on it as unconfirmed. Two known sources
  cover the same thing: use the one you judge most important, and show one short warning naming both and the one you
  used. A spawned agent has no screen, so it puts that sentence or that warning in its hand-back.
- **Before saying something in the product is a mock or not built, check the repo's knowledge base**, where it has one,
  for an existing implementation. This sits beside § Reading order, not in place of it. An agent that reads code
  still reads the code, and the code wins. The knowledge-base check is the floor every agent meets.

A corpus the repo declares as a knowledge channel keeps the channels plugin's own rules, and a published copy keeps
§ Repo Grounding Contract, its "may be behind" note included; every other known source follows this section.

## Business-Rules Registries

For a behavior question about a specific class/unit, read `docs/business-rules/<area>/<unit>.md` if it exists
(→ § Reading order). It holds the unit's verified rules and their reasons, with per-row provenance
(`source: code | spec | both`), status, and criticality (ADR-45).

The module digest (`docs/business-rules/{module}/digest.md`) states a module's business concepts in plain language
and cites its rules by tag. Read it if it exists when the question is about a concept, or before editing or reviewing
behaviour in that module (→ § Reading order). Read registry rows per tag, never front to back.

## Glossary-First Naming

When naming new types, properties, or UI labels, read `docs/kb/glossary.md` first. Use the canonical term exactly. If the glossary says "Avoid" a synonym, don't use it in code or specs. Update the glossary when a new domain concept is introduced.

## Repo Grounding Contract

A consumer repo is agent-ready when it provides the three thin indexes — `docs/architecture/index.md`, `docs/conventions/coding-conventions.md`, `docs/product/index.md` — each an index over existing docs, not a rewrite — plus the knowledge a question needs, reachable by its kind. Two kinds ground differently. A **repo-private corpus** is the repo's own knowledge, content nothing outside it publishes: it is always local, read as § Reading order says. A **published copy** is a copy of a corpus whose authoritative source lives elsewhere: ground from the copy **while current**, and from that source otherwise — and where the repo declares no channel to that source, ground from the copy and say it may be behind. Current means the copy's version matches the source's — a comparison, never an age and never a date.

If the repo declares its corpora in `.claude/access.yaml` (the `nexus-channels` extension), that declaration decides how each corpus is reached — its local copy, its declared remote, or a check the session runs first to choose between the two — and the session-start table names the outcome per corpus; without the declaration every corpus is local, as today.

When a grounding file is missing, surface it **once per session** — note it and offer to create the index; never nag, never block.
