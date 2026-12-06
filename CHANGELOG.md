# Changelog

## 0.1.0

- First release: a marketplace and one plugin with three skills.
- `arabic-copy-review` reports Latin punctuation, spacing, mixed digit styles, direction marks,
  tatweel and Latin letters inside Arabic words, with the exact fix and no rewriting.
- `rtl-diff-reading` reads a diff that contains Arabic by code point, so invisible characters
  and look-alike letters are caught instead of being trusted to the rendering.
- `arabic-search` chooses a normalization, writes the key function and builds the corpus of
  spelling variants that must match and must not.
- `pytest` validates the marketplace, the manifest and every skill without needing the CLI.
