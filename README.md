# arabic-dev-kit

Skills for working on Arabic text in a repository: review the copy, read a diff that contains
Arabic, and make the text searchable.

A repository with Arabic in it has problems English tooling never sees. A Latin question mark
inside an Arabic string, a comma that looks like it moved, two spellings of one name that never
match, a direction mark pasted in by accident. This plugin gives Claude the rules for each of
those and the habit of printing code points instead of trusting what the terminal shows.

## Install

In a Claude Code session:

```
/plugin marketplace add omarelshamy25x/arabic-dev-kit
/plugin install arabic-dev-kit@arabic-dev-kit
```

From a shell, the same two steps:

```
claude plugin marketplace add omarelshamy25x/arabic-dev-kit
claude plugin install arabic-dev-kit@arabic-dev-kit
```

Then ask for the work in plain words, or run a skill by name.

## The skills

| Skill | Run it as | What it does |
| --- | --- | --- |
| `arabic-copy-review` | `/arabic-dev-kit:arabic-copy-review` | Finds Arabic strings and reports the mechanical defects: Latin punctuation inside Arabic, spacing around punctuation, mixed digit styles, invisible direction marks, stray tatweel, Latin letters inside Arabic words. Reports with the exact fix and never rewrites meaning. |
| `rtl-diff-reading` | `/arabic-dev-kit:rtl-diff-reading` | Reads a diff that contains Arabic by code point instead of by eye, so a change that looks empty (a yeh, a kaf, a ta marbuta) and a bracket that looks moved are both caught. |
| `arabic-search` | `/arabic-dev-kit:arabic-search` | Makes Arabic text searchable and deduplicable: chooses the normalization, writes the key function, and builds the test corpus of spelling variants that must match and must not. |

Each skill is a folder with a `SKILL.md`: frontmatter that says when it applies, and the
instructions Claude follows when it does. Read them before installing if you want to know
exactly what will run.

## What this plugin does not do

- **No hooks, no MCP server, no commands that execute anything.** It is three skills: text
  Claude reads and follows. Installing it adds no process and no network call.
- **It does not translate.** Every skill works on Arabic that is already there.
- **It does not touch your text unless you ask for the fix.** The review skills report first.
- **It does not claim to be official.** This is an independent plugin. It is not made, reviewed
  or endorsed by Anthropic, and it uses no Anthropic name, logo or brand asset. "Claude Code"
  appears here only to say what the plugin is for.

## Checking it yourself

The official validator is part of the Claude Code CLI:

```
claude plugin validate .
```

`pytest` runs the same checks without the CLI: the JSON parses, the required fields are there,
every marketplace entry points at a directory that exists, every skill has frontmatter with a
description that says when to use it, and the README lists every skill.

## Contributing

Good first issues are labelled in the tracker. A new skill is a folder under
`plugins/arabic-dev-kit/skills/` with a `SKILL.md`, a test run of `pytest`, and a row in the
table above.

## License

MIT.
