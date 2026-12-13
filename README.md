# Engineering rules

How I keep codebases maintainable when AI writes much of the code:
**[ENGINEERING.md](ENGINEERING.md)**.

## Why

An AI agent rarely breaks a codebase with one bad change. It erodes it with many
plausible ones: a special case here, a second copy there, a comment explaining last
week's bug. Each looks fine on its own; together they make the code hard to change.

These rules come from building and maintaining a production AI platform with many
contributors. What kept coming up in review became a rule the agent follows from the
start.

## Do they hold elsewhere?

I test them in personal projects with a different domain, language and
infrastructure. A rule stays here only if it holds there too; whatever turns out to be
specific moves into the project it serves.

## One set of rules, not a copy per repository

Copied rules drift apart like copied code. So each rule exists once, at the level it
belongs to:

| Level | File | Content |
| --- | --- | --- |
| All my projects | `ENGINEERING.md`, this repository | How I work |
| One project | `AGENTS.md` in that project | Its domain, stack and constraints |
| One machine | `~/.claude/CLAUDE.md` | Local tools and accounts |

Claude Code loads the shared rules into every session through one line in
`~/.claude/CLAUDE.md`, pointing at a local clone:

```text
@~/development/engineering-rules/ENGINEERING.md
```

Cloud sessions on claude.ai/code have no local clone and cannot clone a second
repository. There the setup script of the personal environment downloads the rules
as the session's `~/.claude/CLAUDE.md`; the environment's network access must allow
`raw.githubusercontent.com`:

```sh
mkdir -p ~/.claude
curl -fsSL https://raw.githubusercontent.com/FriedemannUde/engineering-rules/main/ENGINEERING.md -o ~/.claude/CLAUDE.md
```

The environment caches its setup, so a change to the rules reaches cloud sessions
once the script reruns.

Rules guide an agent but do not bind it. What must never happen belongs in CI, hooks
and permissions.
