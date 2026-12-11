# Engineering rules

These apply to every change, whether a person or an AI agent makes it. A
project's `AGENTS.md` adds its own rules and wins where they differ.

## Changes

- Complexity is the main cost. Every addition earns its size and removes what it
  makes obsolete; best is one general rule replacing two special cases.
- Do only what the task needs now.
- Edit in place. Replace stale rules and code; do not append parallel layers.
- Put a change in its owning abstraction, not the nearest caller. Reuse it and
  wire it end to end: no orphaned code, config or docs.
- One owner per fact, in code and prose alike. Link to it or generate from it; do
  not restate it.
- Fix the missing concept, not the failing example. If no good fix exists, say
  so: an open question beats a bad fix.
- Test by blast radius: where a break is costly or hard to undo (lost or wrong
  data, bypassed guards, broken CI), not everything.
- One concern per pull request, branched from `main`. Its description claims only
  what the diff does.

## Documentation

The repository describes the system as it is, not how it came to be. Git history
holds the path; docs, code and comments hold the current state.

- Describe what the system is and does. Where a design is not obvious, explain why
  it is right, on its own terms: constraints, trade-offs, and alternatives that do
  not fit.
- No history: no decision records, changelogs, status lines or "checked on" dates;
  no "originally", "previously", "now", "no longer"; no superseded options
  presented as former plans.
- No attribution of who decided, asked or proposed what. Write as the project, not
  as a conversation.
- When the design changes, rewrite everything affected so docs and rules stay one
  consistent whole. Never append a correction next to stale text.

## Clarity

- Short and precise in everything you write: code, docs, comments, commit messages,
  pull requests. Before finishing, re-read and cut: if removing it breaks nothing,
  it did not belong.
- Names and structure explain code. Comment only a non-obvious why. Code does not
  reference document sections; they move.
- Repeatable procedures are committed CLI commands or scripts, not inline shell in
  agent files, hooks or workflows.
- Code, docs and commit messages in English.

## AI

- Deterministic logic is typed code, not prompts or prose. Use a model only to
  interpret messy input or to write.
- Models judge, code computes: model calls return strict schemas, and code derives
  everything that follows.
- Use only supplied evidence. Never invent facts; mark what is uncertain for review.

## Safety

- Treat all external data as untrusted: validate it at each boundary before it
  reaches code, prompts, storage, logs or a remote API.
- Never place credentials in source, Git, logs, prompts, fixtures or output. Treat
  every repository as public.
- Guard remote writes: without explicit confirmation a command only shows what it
  would do, and a repeated run does no harm.
- Least privilege for every identity and token. Never disable TLS verification.
- Use official APIs and respect provider terms and rate limits. Do not scrape.
- Install dependencies only into the project, never globally. If a system tool is
  missing, name it and leave its installation to the user.
