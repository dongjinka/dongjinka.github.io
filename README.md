# dongjinka.github.io

Personal site. Single `index.html`, no build step.

```
index.html
assets/css/style.css      LEAP LAB template + a short override block at the end
assets/images/profile.svg placeholder, replace with a photograph
```

The layout, class names, and stylesheet come from the LEAP LAB pages
(codingchild2424.github.io/unggilee), so this reads as the same family when
someone opens both. Bootstrap 5.3.2, Roboto, and FontAwesome load from the
same CDNs the reference page uses.

Two things that are easy to break later:

- Keep every number and title in the HTML itself. Nothing here may be rendered
  by `fetch()` — archivers and recruiters' tools read the served markup, not the
  DOM after JavaScript runs.
- The override block at the bottom of `style.css` exists only to fix two
  contrast values. Do not grow it into a second stylesheet; change the template
  section instead.

Deployed with GitHub Pages from `main`.
