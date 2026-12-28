# parse5

## 8.1.2

### Patch Changes

- 96d2187: A `</form>` end tag is now ignored when the form it would close is no longer open, instead of closing an open `<p>` element.
- df698a6: Each NUL character inside `<svg>` or `<math>` now becomes its own U+FFFD replacement character, instead of a run of NULs collapsing into one.
- bac9bc1: The fragment parser and the SAX parser now share the tag-to-state mapping for HTML text content, so changes to that mapping only need to be made once. The fragment parser still honors its scripting option for `noscript`. The SAX parser treats scripting as enabled and requires the matching `parse5` patch release or later in its declared range.
