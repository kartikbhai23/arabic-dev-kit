# Contributing

Thanks for looking. This repository is a Claude Code plugin: a marketplace file, a manifest, and
one folder per skill.

## Setting up

```
git clone https://github.com/omarelshamy25x/arabic-dev-kit.git
cd arabic-dev-kit
python -m pip install pytest
pytest -q
```

There is nothing to build and nothing to install at runtime. If you have the Claude Code CLI,
`claude plugin validate .` is the authoritative check; `pytest` covers the same ground without
it.

## Adding a skill

1. Create `plugins/arabic-dev-kit/skills/<name>/SKILL.md`. The folder name is the command name,
   so keep it lowercase and hyphenated.
2. Frontmatter: a `description` that says when the skill applies, in the third person, and an
   optional `name` that matches the folder.
3. Body: the steps to follow, the traps specific to Arabic, and what the skill must not do.
   Concrete beats general: a rule a reader can check is worth ten adjectives.
4. Add a row to the skills table in `README.md`. A test checks that every skill is listed.
5. Run `pytest -q`.

## What makes a good change

- **One skill or one rule per pull request.**
- **Say where the rule comes from** when it is a typography or spelling rule: a style guide, a
  Unicode property, a documented behaviour. "It looks better" is not a rule.
- **Honesty about what you did not run.** If you could not run `claude plugin validate`, say so.

## What will not be merged

- Copied skill text from another project, whatever its licence. Write it yourself.
- Anything that executes a command, installs a tool or reaches the network without the user
  asking for it. This plugin is skills only, on purpose.
- Text that implies Anthropic made, reviewed or endorsed this plugin.

## After you open a pull request

It gets reviewed the same day. The owner merges working pull requests with a merge commit, so
your commit stays under your name.

Prepared with AI assistance.
