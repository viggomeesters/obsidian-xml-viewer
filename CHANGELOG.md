# Changelog

## [0.1.4] - 2026-12-15

- Fix: in a narrow pane (a split or a small window) the outline no longer covers the tree. The outline now sits below the tree and the view scrolls; the wide layout is unchanged. The viewer now follows the width of its own pane, so this also applies in a split next to another note.

## [0.1.3] - 2026-12-15

- Tree and source view take the theme's code colours instead of fixed colours, so the viewer follows the theme and light or dark mode; element text is readable in light mode.

## 0.1.2 - 2026-11-16

- Maintenance verification for Obsidian 1.15.1 on macOS desktop.
- Add reproducible official Obsidian lint checks; no runtime code change.

## 0.1.1 - 2026-10-25

- Cross-platform production build.
- Current Community installation documentation.


All notable changes to XML Viewer are documented here.

## 0.1.0 - 2026-06-07

- Initial public release.
- Add read-only `.xml` file view.
- Add tree view with element, attribute, namespace prefix, text, comment, CDATA, processing instruction, and document type rendering.
- Add source view with line numbers and lightweight XML syntax highlighting.
- Add search/filter over XML node names, attributes, values, text, comments, and CDATA.
- Add malformed XML parse warnings with source-view fallback.
- Add top-level outline and 10,000 node render cap for large XML files.
