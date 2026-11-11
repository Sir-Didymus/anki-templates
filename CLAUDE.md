# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal Anki card templates (note types). Source templates in `templates/` are compiled by a small Python build script into plain HTML/CSS in `build/` (gitignored), which is then pasted by hand into Anki's note type editor (front template, back template, styling). There is no Anki API integration, no test suite, and no linter.

## Commands

Uses `uv` with Python 3.14. Run from the repo root (the build script uses paths relative to the CWD):

```sh
uv run anki-build     # renders templates/note_types/* into build/
```

`main.py` at the root is an unused stub; the real entry point is `anki_templates.build:main` (`src/anki_templates/build.py`).

## Architecture

### Build pipeline (`src/anki_templates/build.py`)

- **HTML**: Every `templates/note_types/<note_type>/cards/<card_type>/*.html` is rendered with Jinja2 (loader rooted at `templates/`) to `build/<note_type>/cards/<card_type>/<file>.html`.
- **CSS**: `templates/note_types/<note_type>/style.scss` is compiled with libsass, with `templates/components/` on the include path, to `build/<note_type>/style.css`. One stylesheet per note type, shared by all its card types (matching how Anki works).

### Two template languages in one file

Jinja delimiters are remapped so they don't clash with Anki's Mustache-style `{{Field}}` syntax:

| Jinja construct | Delimiter |
|---|---|
| block/statement | `[% ... %]` |
| variable | `[[ ... ]]` |
| comment | `[# ... #]` |

So `{{Field}}`, `{{#Field}}...{{/Field}}`, `{{cloze:Text}}`, `[sound:...]` pass through untouched to Anki, while `[% ... %]` is resolved at build time. Jinja can generate Anki syntax, e.g. the `back_extra(field)` macro in `components/back-extra/back-extra.html` emits `{{#[[ field ]]}}...{{/[[ field ]]}}`.

### Components (`templates/components/<name>/`)

Reusable pieces, each a folder that may contain `<name>.html`, `<name>.js.html` (a `<script>` block included by the `.html`), and `<name>.scss`.

- `base/base.html` is the layout every card extends: `[% extends "components/base/base.html" %]` and fills `[% block header %]` and `[% block body %]`. HTML components are pulled in via `[% include "components/<name>/<name>.html" %]` (or `[% from ... import macro %]`).
- A note type's `style.scss` must `@import "<name>/<name>";` for each component it uses. HTML includes and SCSS imports are wired separately, so adding a component to a card means touching both.
- `base/base.scss` defines the shared design tokens as CSS custom properties (colors in light mode on `.card`, dark mode on `.card.nightMode`, Catppuccin-style palette; font sizes; fonts). Note types override or extend these variables rather than hard-coding values.

### Anki-specific conventions

- `.card` and `.card.nightMode` are Anki's root classes; style theme colors through them.
- `<hr id="answer" />` on back templates marks the answer position (Anki scrolls to it).
- Class names are prefixed `modern-` (`modern-<note-type>-<element>` for note-type specific ones).
- Fonts in `fonts/` (and `_silence.mp3` used by `disable-autoplay`) are referenced by bare filename and must live in Anki's `collection.media`. The leading underscore keeps Anki's "Check Media" from deleting them.

### `old_templates/`

The previous, hand-written, un-built templates (`my_templates/` self-made, `shared_templates/` adapted from shared decks, `global.html`/`global.css` an earlier shared header). Note types are being migrated from here into `templates/note_types/` using the component system; use the old versions as a reference when porting.
