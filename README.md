# Evis Plaku: personal site

Built with Zensical, deployed to GitHub Pages on every push to `main`.

    source .venv/bin/activate
    zensical serve          # preview at http://localhost:8000 (drafts included)

Where things live:

- `docs/`                    pages (Markdown)
- `data/publications.yml`    papers, rendered on Research > Publications
- `data/topics.yml`          thesis topics, rendered on Teaching & Mentoring
- `data/home.yml`            Current focus sentence and Selected work photo/video slots
- `data/news.yml`            Recent moves on the home page (newest first; kind: milestone, paper, program, event, talk)
- `data/research.yml`        research directions and questions
- `data/cv.yml`              roles on the CV career chart
- `docs/writing/posts/`      blog posts (remove `draft: true` to publish)
- `docs/stylesheets/notebook.css`  the whole design system, in numbered sections
- `docs/javascripts/filters.js`  filter chips and copy buttons; research direction selector
- `overrides/`               home page, 404 and link-preview templates

Research videos and pictures:

1. Put `name.jpg` (16:9 still) and `name.mp4` in `docs/assets/research/`.
2. In `data/research.yml`, uncomment the `media:` lines under the question.

## Writing an essay

1. Copy `docs/writing/posts/qartesi-e-frikshme.md` to a new file in the same
   folder, e.g. `docs/writing/posts/my-new-essay.md`.
2. Change the top block: `created` (publish date), `slug` (the web address,
   plain letters only, no ë/ç), `categories` (Essays, Notes or Ancient
   Algorithms), `description` (one sentence for link previews). Delete the
   `image:` line unless you add a preview picture in
   `docs/assets/images/social/` (1200×630 PNG).
3. Keep `<!-- more -->` after the opening paragraph. The build fails without it.
4. Put the essay's picture in `docs/assets/writing/` (about 1280 px wide, JPG)
   and change the path, description and caption in the `<figure class="ev-art">`
   block. No picture? Delete the whole block. Keep the subtitle line
   `{ .ev-subtitle }` or delete it.
5. For an essay in Albanian keep the `{ .ev-langnote … data-page-lang="sq" }`
   line; for English, delete it.
6. To hide a post while you work on it, add `draft: true` to the top block.

Essay elements (write the class on the line right after the paragraph):

| You write | You get |
|---|---|
| `A line of yours.` then `{ .ev-pull }` | Pull quote, large serif, teal bar |
| `A short line.` then `{ .ev-beat }` | Centred italic beat |
| `> Someone else's words.[^1]` | Quotation with a large opening mark |
| `***` | Section break (three dots) |
| `[^1]` in the text, `[^1]: Source.` at the end | Footnote |
