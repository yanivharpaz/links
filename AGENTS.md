# Agent instructions

These instructions apply to the entire repository.

Read and follow the [shared repository guide](.github/copilot-instructions.md)
before making changes. It documents the page structure, bookmark conventions,
filtering behavior, accessibility requirements, and validation workflow.

## Essentials

- The entire site lives in [index.html](index.html), with inline CSS and vanilla
  JavaScript. No build step, backend, dependencies, or automated tests are
  configured.
- Make focused changes using existing patterns. Do not introduce tooling or
  reformat the whole page unless the task requires it.
- Keep bookmarks in authored order and readable without JavaScript.
- When changing bookmarks, synchronize their `data-tags`, per-bookmark tag
  buttons, top-level filters, and initial result count.
- Preserve combined search/tag filtering, synchronized `aria-pressed` states,
  live result counts, the empty state, keyboard access, and responsive layout.
- Preview page changes in a browser using the shared guide's validation
  checklist. Documentation-only changes do not require browser validation.

See [README.md](README.md) for usage and contributor-facing documentation.
