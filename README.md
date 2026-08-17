# dongjinka.github.io

Personal site. One `index.html`, no build step.

```
index.html                 all content
assets/css/style.css       base stylesheet + an override block at the end
assets/images/profile.jpg  profile photograph
```

Bootstrap 5.3.2, Pretendard, and FontAwesome load from a CDN. Everything else
is in this repository.

## Editing

All content lives in `index.html`. Each section starts with a one-line comment
marker, so searching for the name jumps you there.

| Marker | Holds | One entry is |
|---|---|---|
| `Header` | name, role, contact | one `<li>` per contact row |
| `Intro` | photograph, bio | one `<p>` |
| `Experience` `Projects` `Awards` | main column | one `<div class="item mb-3">` |
| `Side column` | education, research interests | one `<li>` per row |

To add an entry, copy a whole `item` block and change the four parts:

```html
<div class="item mb-3">
  <div class="item-heading">
    <h4 class="item-title">Title</h4>
    <div class="item-date">Mon. YYYY - Mon. YYYY</div>
  </div>
  <div class="item-meta">Team size, course, or organisation</div>
  <div class="item-content">
    <ul class="resume-list">
      <li>One point per line. Put a number in it where you have one.</li>
    </ul>
  </div>
</div>
```

Dates are written `Mon. YYYY`, with `May` unabbreviated and open ranges ending
in `Present`.

To move a section, cut the whole `<section>` block and paste it elsewhere in
the same column. The main column is for things you did; the side column is for
facts about you, and its headings render smaller by design.

## Preview and deploy

```sh
python3 -m http.server 8731     # then open http://localhost:8731
git add -A && git commit -m "..." && git push
```

GitHub Pages serves `main` directly, so pushing is the deploy. It takes about
a minute.

## Two things that are easy to break

- Keep every number and title in the HTML itself. Nothing here may be rendered
  by `fetch()` — archivers and search crawlers read the served markup, not the
  DOM after JavaScript runs.
- The override block at the bottom of `style.css` holds the deliberate
  departures from the base stylesheet, including two contrast fixes. Change the
  base rules rather than growing the block.
