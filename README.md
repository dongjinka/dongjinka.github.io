# dongjinka.github.io

Personal site. Plain static HTML and CSS, no build step.

```
index.html
assets/css/tokens.css   design tokens (palette, type, rhythm)
assets/css/site.css     layout and components
```

Deployed with GitHub Pages from `main`. Editing a file and pushing is the whole
deploy process.

Two rules that are easy to break later:

- Keep every number and every project title in the HTML itself. Nothing on this
  page may be rendered by `fetch()` — recruiters' tools and archivers read the
  served markup, not the DOM after JavaScript runs.
- The accent color means "this is a value I measured." Do not use it for
  decoration.
