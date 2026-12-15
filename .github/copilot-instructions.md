# Repository guide

## Structure and development

- This is a public bookmark list implemented entirely in [index.html](../index.html).
- The page uses semantic HTML, inline CSS, and a small inline vanilla JavaScript
  IIFE. There is no backend, package manifest, dependency installation, build step,
  or automated test/lint configuration.
- Open `index.html` directly in a browser to preview it. No server is required.
- Keep changes focused and dependency-free unless the task explicitly requires
  a different architecture. Follow the existing compact formatting; do not
  reformat the whole page for a localized change.

## Updating bookmarks

- Each bookmark is an `li.bookmark` containing an article with a linked title,
  source metadata, a short description, optional related links, and tag buttons.
- Keep each bookmark's space-separated `data-tags` value consistent with its
  `.rowtags` buttons. Use the existing lowercase, hyphenated tag naming style.
- Keep the top-level `.filters` buttons in sync with the tags used by bookmarks,
  alphabetically ordered after the `All` button. `All` uses an empty `data-tag`.
- Update the initial `#count` text when changing the number of bookmarks.
  Bookmarks are authored in HTML so the list remains readable without JavaScript.
- Preserve the authored list order; filtering only hides nonmatching items.

## Filtering behavior and accessibility

- Search is case-insensitive, splits input on whitespace, and requires every
  search word to appear somewhere in a bookmark's text or link URLs.
- One tag can be selected at a time. Search and tag filters combine. Clicking
  the selected tag again, or choosing `All`, clears only the tag filter.
- Both top-level and per-bookmark tag buttons control the same selection.
  Keep their `aria-pressed` states synchronized.
- Preserve the search label, semantic list/article structure, visible keyboard
  focus, responsive layout, and polite live result count.
- Keep singular/plural result counts and the `#empty` message consistent with
  the visible bookmarks.

## Validation

There are no automated checks configured. For HTML, CSS, or JavaScript changes,
verify in a browser:

- The unfiltered list, count, links, and related links render correctly.
- Mixed-case and multiword searches match bookmark text and URLs.
- Top-level and per-bookmark tag buttons work, including combined search/tag
  filtering, repeated-click deselection, and `All`.
- No-match searches show the empty state and zero count; clearing filters
  restores the list.
- Keyboard navigation, focus indicators, and narrow-screen layout still work.

Documentation-only changes do not require browser validation.
