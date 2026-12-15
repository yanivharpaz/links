# Links

A public bookmark list with short notes, searchable text, and tag filters.

## Use locally

Open [index.html](index.html) directly in a modern browser. No installation,
development server, or build step is required.

## Features

- Search bookmark titles, notes, metadata, tags, and link URLs.
- Search is case-insensitive; every whitespace-separated search word must match.
- Filter by one tag at a time using the top-level or per-bookmark buttons.
- Combine search with a tag filter. Click the selected tag again or choose
  **All** to clear the tag filter without clearing the search.
- See a live result count and an empty-state message when nothing matches.
- Browse the full bookmark list without JavaScript; interactive filtering
  requires JavaScript.

## Project structure

- [index.html](index.html): bookmark content, inline styles, and filtering logic.
- [AGENTS.md](AGENTS.md): repository-wide instructions for coding agents.
- [CLAUDE.md](CLAUDE.md): Claude Code entry point for the shared instructions.
- [.github/copilot-instructions.md](.github/copilot-instructions.md): shared
  implementation conventions and browser-validation checklist.

## Update bookmarks

Edit the static markup in [index.html](index.html):

1. Follow an existing `li.bookmark` structure, including its article, linked
   title, source metadata, short description, and tag buttons. Add related links
   when useful.
2. Keep the bookmark's space-separated `data-tags` value consistent with its
   per-bookmark tag buttons. Use lowercase, hyphenated tag names.
3. Keep the top-level tag filters synchronized with the tags in use, sorted
   alphabetically after **All**.
4. Update the initial result count when adding or removing bookmarks.

Bookmarks appear in their authored order. Filtering hides nonmatching items
without reordering the list.

## Validation

There is no automated test, lint, or build configuration. For page changes,
open the page in a browser and check:

- The initial list, result count, bookmark links, and related links.
- Mixed-case and multiword searches, including matches in URLs.
- Both sets of tag buttons, combined search/tag filtering, deselection, and
  **All**.
- No-match results and recovery after clearing the search and tag filter.
- Keyboard navigation, visible focus, and narrow-screen layout.

Preserve the search label, semantic list and article markup, button
`aria-pressed` states, and polite live result count. See the
[shared repository guide](.github/copilot-instructions.md) for details.
