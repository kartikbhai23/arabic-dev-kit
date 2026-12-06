---
name: rtl-diff-reading
description: Reads a diff or patch that contains Arabic so the bidirectional rendering does not mislead, and checks that only intended characters changed. Use when a pull request, commit or patch touches Arabic text, an RTL locale file, or a string with both Arabic and Latin, or when a diff looks like it changes nothing.
---

# Reading a diff that contains Arabic

A terminal renders Arabic and Latin in one line by the Unicode bidi algorithm, so what you see
is not the order the bytes are in. Two strings can look identical on screen and differ by a
character, and a moved bracket can look like it moved the other way. Read the characters, not
the picture.

## 1. Get the characters out

Do not trust the visual diff. For every changed line, print the old and the new side with the
code points:

```
git diff -U0 -- path/to/file | rg '^[+-][^+-]'
python3 - <<'PY'
for side in (old, new):
    print(side)
    print(" ".join("%04X" % ord(c) for c in side))
PY
```

## 2. What to look for

1. **A change that looks empty.** Same rendering, different code points: `ي` U+064A against
   `ی` U+06CC, `ك` U+0643 against `ک` U+06A9, `ة` against `ه`, an alef with a hamza against a
   bare alef. Print the code points to see it.
2. **Invisible characters added or removed.** U+200E, U+200F, U+061C, U+200B, U+FEFF, U+0640.
   These are the usual "fix" for a direction problem and the usual cause of the next one.
3. **Punctuation that moved sides.** A comma at the start of a line in the diff is usually the
   same comma at the end of the Arabic run; the visual order is reversed, not the string.
4. **Whitespace.** Non-breaking space U+00A0 where a space belongs, or a space that is actually
   two.
5. **Bracket pairing.** In mixed-direction lines, verify the pairs by code point order:
   `(` before `)` in logical order, whatever the rendering shows.

## 3. Report

Give a table: file, line, what changed by code point, whether the change is intended, and the
rule it breaks. If a change is only a rendering artefact of the terminal, say so plainly and do
not ask for a code change.

If the diff is large, summarise by category (letter variants, invisible marks, punctuation,
whitespace) with counts, and list only the ones that need a decision.

## Rules

- Never judge Arabic text by how it looks in the diff pane. Print the code points.
- Never add or remove a direction mark as a "fix" without saying so and saying why.
- If you cannot tell whether a change is intended, say that instead of guessing.
