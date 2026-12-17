# MATE 4422 study materials

A small static site for MATE 4422 (Ceramic and Glass Materials Systems) at Cal Poly: the final study guide, offline searchable lecture notes, and study sheets.

## Layout

- `index.html` home page (search box, cards, sheet gallery)
- `materials.js` the list of everything shown on the home page
- `guide/` the final study guide (math renders with KaTeX)
- `notes/` the offline searchable notes
- `sheets/` study sheet images
- `files/` any other PDFs or downloads

## Adding a file

1. Put the file in `sheets/` (images) or `files/` (anything else).
2. Add one entry to `materials.js`, for example:

```js
{ kind: "file", title: "Final reference PDF", href: "files/final-reference.pdf", desc: "19-page open-notes reference" },
```

`kind` is `guide`, `notes`, `sheet` or `file`. That's it; the home page picks it up.

## Viewing locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.
