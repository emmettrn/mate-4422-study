# MATE 4422 study materials

A small static site for MATE 4422 (Ceramic and Glass Materials Systems) at Cal Poly: the final study guide, offline searchable lecture notes, study sheets and reference websites.

## Layout

- `index.html` home page (search box, cards, sheet gallery)
- `materials.js` the list of everything shown on the home page
- `guide/` the final study guide (math renders with KaTeX)
- `notes/` the offline searchable notes
- `references/` the reference websites page; the links themselves live in `references.js`
- `sheets/` study sheet images
- `files/` any other PDFs or downloads

## Adding a file

1. Put the file in `sheets/` (images) or `files/` (anything else).
2. Add one entry to `materials.js`, for example:

```js
{ kind: "file", title: "Final reference PDF", href: "files/final-reference.pdf", desc: "19-page open-notes reference" },
```

`kind` is `guide`, `notes`, `links`, `sheet` or `file`. That's it; the home page picks it up.

## Adding a reference website

Add a line to a topic's `links` in `references.js` (`["Page name", "Site", "https://..."]`), or add a new topic with `sec` set to the guide section it belongs to (`s1` to `s5`). It shows up on the references page and in the home page search.

## Viewing locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.
