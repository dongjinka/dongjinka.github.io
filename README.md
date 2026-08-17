# dongjinka.github.io

Personal site. One `index.html`, no build step.

```
index.html                 all content
assets/css/style.css       LEAP LAB template + a short override block at the end
assets/images/profile.svg  placeholder, replace with a photograph
```

## Editing

Everything lives in `index.html`. Each section is fenced by a comment banner
that says what the block is and how to add another one. Search for the banner
name to jump there:

| Section | Where | Shape |
|---|---|---|
| Contact rows | `HEADER` | one `<li>` per row |
| Bio, photo | `INTRO` | one `<p>` |
| Experience, Projects, Awards | `EXPERIENCE` / `PROJECTS` / `AWARDS` | one `<div class="item mb-3">` per entry |
| Publications | `PUBLICATIONS` | year heading, then `<li>` title + `<p>` authors and venue |
| Education, Certifications, Research Interests | side column | one `<li>` per row |

To add an entry, copy a whole `<div class="item mb-3">` block and change the
three parts inside it:

```html
<div class="item mb-3">
  <div class="item-heading row align-items-center mb-2">
    <h4 class="item-title col-12 col-md-6 col-lg-6 mb-2 mb-md-0">Title</h4>
    <div class="item-meta col-12 col-md-6 col-lg-6 text-muted text-start text-md-end">Context | Dates</div>
  </div>
  <div class="item-content">
    <ul class="resume-list" style="margin-top: -7px; margin-bottom: 20px;">
      <li>One point per line.</li>
    </ul>
  </div>
</div>
```

To move a section, cut the whole `<section>` block and paste it elsewhere in
the same column. Main column is for things you did; the side column is for
facts about you, and its headings render smaller by design.

## Preview and deploy

```sh
python3 -m http.server 8731     # then open http://localhost:8731
git add -A && git commit -m "..." && git push
```

GitHub Pages serves `main` directly. Pushing is the deploy.

## Two things that are easy to break

- Keep every number and title in the HTML itself. Nothing here may be rendered
  by `fetch()` — archivers and recruiters' tools read the served markup, not the
  DOM after JavaScript runs.
- The override block at the bottom of `style.css` exists only to fix two
  contrast values. Change the template section instead of growing it.
