---
name: arabic-search
description: Makes Arabic text searchable and deduplicable in a codebase: chooses the normalization, writes the key function, and builds a test corpus of spelling variants so a regression is caught. Use when the user adds search, filtering, autocomplete, matching, dedupe or an index over Arabic names, words or records, or asks why Arabic search misses results.
---

# Making Arabic text searchable

Arabic writes one word several ways. A search that compares raw strings misses results the
user can see with their own eyes, and the fix is a normalization step plus tests that pin it.

## 1. Find the comparison

```
rg -n 'lower\(\)|casefold|== *[\x27"]|in .*text|LIKE|ILIKE|contains\(' --glob '*.py' --glob '*.ts' --glob '*.js'
```

The question to answer: which function decides that two strings are the same? That is the one
that needs a key, not every place that touches text.

## 2. Choose the normalization, and write down what it loses

Fold, in this order, and stop where the product needs the distinction back:

1. Unicode NFC first, always.
2. The alef forms `أ إ آ ٱ` to a bare alef.
3. Alef maqsura `ى` and hamza on yeh `ئ` to `ي`.
4. Hamza on waw `ؤ` to `و`.
5. Ta marbuta `ة` to `ه` for matching (keep the distinction in display).
6. Diacritics and tatweel removed.
7. Digits to one set.
8. Casefold for Latin, punctuation to a space, whitespace collapsed.

Every step is lossy. Write the losses down where the next reader will see them: `مدرسة` and
`مدرسه` now match, and so may two words that a reader would call different.

## 3. Build the corpus before the code

Collect at least ten pairs that must match and five that must not, from the real data if you
can reach it:

```
("أحمد", "احمد"), ("مُحَمَّد", "محمد"), ("مصطفى", "مصطفي"), ("مدرسة", "مدرسه")
("احمد", "محمد") must differ
```

Then write the key function and make the corpus a test. The corpus is the deliverable: it is
what stops the next refactor from quietly breaking search.

## 4. Watch the specific traps

- A normalization applied on write but not on read (or the reverse) breaks matching in one
  direction only, which is the hardest bug to see.
- An index built before the normalization changed stays stale. Say so and give the rebuild step.
- SQL `LIKE` on Arabic ignores nothing: `ILIKE` only helps Latin case.
- Regex with `\b` around Arabic words does not do what it does in English.

## Rules

- Never normalize the stored display text. Build a key, store it beside the original.
- Never claim search is fixed without running the corpus test.
- Say what the normalization loses, in the code comment and in the report.
