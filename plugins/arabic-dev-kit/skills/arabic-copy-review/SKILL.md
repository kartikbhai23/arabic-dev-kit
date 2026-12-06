---
name: arabic-copy-review
description: Reviews Arabic text in a repository for the mistakes that come from typing rather than from the language: Latin punctuation inside Arabic, spacing around punctuation, mixed digit styles, invisible direction marks and stray tatweel. Use when the user asks to review, check, proofread or clean up Arabic strings, UI copy, translations or a locale file.
---

# Arabic copy review

Review the Arabic that is already in the repository. You are not translating and not rewriting
meaning: report what is mechanically wrong and show the exact fix.

## 1. Find the Arabic

```
rg -n '[\p{Arabic}]' --glob '!**/node_modules/**' --glob '!**/dist/**'
```

Include the locale files, the templates, the fixtures and the tests. Note which files hold
user-visible copy and which hold test data; a fixture is allowed to contain broken text on
purpose, so check before "fixing" it.

## 2. Check these, in this order

1. **Latin punctuation inside Arabic.** `,` `;` `?` must be `،` `؛` `؟`. A Latin question mark
   inside an Arabic line is the most common visible defect.
2. **Spacing.** No space before `،` `؛` `؟` `.` `!`, exactly one space after. No space just
   inside a bracket: `( نص )` becomes `(نص)`.
3. **Digit style.** A locale should pick one digit set and keep it: ASCII `123`, Arabic-Indic
   `١٢٣`, or Eastern `۱۲۳`. Mixed sets in one file is a bug. Say which set the file already
   mostly uses and flag the exceptions, rather than converting the file.
4. **Direction marks.** A literal `\u200e` `\u200f` `\u202a`-`\u202e` in a source string is
   almost always a paste accident. Flag it, and never add one silently.
5. **Invisible and stretching characters.** Tatweel `\u0640` inside a word, zero-width space
   `\u200b`, non-breaking space where a normal one was meant.
6. **Latin letters inside Arabic words.** `a`, `o`, `i` typed where `ا`, `ه`, `ي` belong, and
   the Latin lookalikes that render almost identically in some fonts.
7. **Text direction of the surrounding markup.** An Arabic string inside an element with
   `dir="ltr"` renders its punctuation on the wrong side. Flag it; do not restructure the
   markup unless the user asks.

## 3. Report, do not rewrite

For every finding give: file and line, the current string, the corrected string, and one line
saying what rule it breaks. Group by file. End with a count per rule.

Fix the ones the user asked you to fix; leave the rest as a list. If a "mistake" might be
deliberate, such as a Latin comma inside an Arabic URL, say so instead of changing it.

## Rules

- Never translate, never change wording, never reorder a sentence.
- Never insert a direction control character to make something look right.
- Do not touch test fixtures that exist to hold malformed text.
- If a file has hundreds of hits, fix the one rule the user named and report the rest as a
  count. A review that rewrites a whole locale file is not reviewable.
