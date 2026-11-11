# anki-templates

This repository contains the anki templates I use for my studies.

## `templates`

`templates` contains the current templates, built from reusable components.
`templates/note_types` holds one folder per note type,
and `templates/components` holds the shared pieces they are assembled from.

Build them with:

```sh
uv run anki-build
```

This writes the finished HTML and CSS for every note type to `build/`,
ready to paste into Anki's note type editor.
The files in `fonts/` have to be copied into Anki's `collection.media` folder.

## `old_templates`

`old_templates` contains my earlier, hand-written templates.
Note types are being moved from here into `templates` over time.

### `my_templates`

`old_templates/my_templates` contains templates I have designed myself.
Feel free to use and modify them as you see fit.

### `shared_templates`

`old_templates/shared_templates` contains templates that come from shared anki decks.
I have modified these templates to my liking,
mostly to make them look like my own cards for consistency.

These card templates are not my own.
I have them on github for version control and backup.
If available, the licenses of the respective templates apply.
