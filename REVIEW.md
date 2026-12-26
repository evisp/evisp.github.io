# Site review: evisp.github.io

Reviewed 26 December 2026 at commit `f67c27d`. Apart from this file, nothing in the repo was changed. All builds and tests ran in temporary copies outside it.

**Verdict: stay on Zensical, and spend about a day fixing the editing workflow.** The design, speed and accessibility are already good. The real weakness is that a small typo in a YAML file can publish a broken page while the build reports "No issues found". One line of config fixes the worst case.

**Fix these first, whatever you decide about the framework:**

| Problem | Where | Fix |
|---|---|---|
| The DOI of your IEEE Access paper does not exist (404 at doi.org), and it is also in the BibTeX visitors copy | [publications.yml:23](data/publications.yml#L23) | Crossref lists the same title, journal and year as `10.1109/ACCESS.2026.3690566`. Please confirm, then replace |
| The CV PDF still says "PhD Candidate" and does not mention Vice Rector | `docs/assets/cv/evis-plaku-cv.pdf` | Export a new PDF and update the "Updated June 2026" label at [about/index.md:71](docs/about/index.md#L71) |
| The Writing page is live and in the menu, but empty, because all three posts are drafts | [mkdocs.yml:114](mkdocs.yml#L114) | Hide it from the menu until the first post, or add a "first essay coming" line |

---

## Phase 1: How the setup works

### 1.1 Architecture

```mermaid
flowchart LR
  Y["data/*.yml<br/>papers, news, topics, CV,<br/>research, home"] --> M
  P["docs/**/*.md<br/>Markdown + HTML + Jinja"] --> M["macros plugin<br/>runs Jinja on pages with<br/>render_macros: true"]
  M --> K["Markdown to HTML"]
  K --> T["Page templates<br/>overrides/ on top of<br/>the built-in theme"]
  A["docs/stylesheets, javascripts,<br/>assets"] --> S
  T --> S["site/ (static files)"]
  S --> G["GitHub Pages"]
```

1. `zensical build --clean` reads [mkdocs.yml](mkdocs.yml).
2. The six files in `data/` are loaded as variables ([mkdocs.yml:74-80](mkdocs.yml#L74-L80)).
3. Pages with `render_macros: true` run as Jinja templates first, then as Markdown. These are Home, Research, Publications, Teaching and About. Initiatives and Writing are plain pages.
4. The result goes into the theme. `overrides/main.html` adds link-preview tags, `home.html` sets the home title, and `404.html` is the error page.
5. The redirects plugin writes 12 small HTML pages for old URLs. The RSS plugin writes the feeds.
6. Every push to `main` runs [deploy.yml](.github/workflows/deploy.yml): install, build, upload `site/`, publish. If the build fails, the live site stays as it was.

There are two different Jinja layers. The page body is rendered with your data. The files in `overrides/` are theme templates.

### 1.2 Your common edits

Preview with `zensical serve`. It shows drafts, and in my test it picked up a YAML edit in about 2 seconds. Commit and push to `main` to publish.

| Task | Steps | Files |
|---|---|---|
| **News item** | Add an entry at the top of `news:` in [news.yml](data/news.yml) with `label`, `kind`, `text` and optional `link`. Home shows the first four; older ones appear nowhere | 1 |
| **Publication** | 1. Copy an entry in [publications.yml](data/publications.yml), newest first within its type, with a unique `id`. 2. Add that `id` to `papers:` under a question in [research.yml](data/research.yml), or it will not show on the Research page. 3. Optionally add a news item. 4. Each new year, edit "2017 to 2026" at [publications.md:11](docs/research/publications.md#L11) | 1 to 4 |
| **Thesis topic** | Copy an entry in [topics.yml](data/topics.yml). Set `status: taken` when filled. Filter buttons appear once there are more than four topics | 1 |
| **CV role** | 1. Add to `cv_roles` in [cv.yml](data/cv.yml), with fractional years and an empty `end` if current. 2. Update by hand: the About text and key facts ([about/index.md:48-54](docs/about/index.md#L48-L54), [66](docs/about/index.md#L66)), the short bio ([181](docs/about/index.md#L181)), the home credentials ([index.md:22](docs/index.md#L22)) and the PDF | 1 to 4 |
| **Blog post** | Add a file in `docs/writing/posts/` with `date.created`, `slug`, `categories` and a `<!-- more -->` line. Categories must be one of the three at [mkdocs.yml:47-50](mkdocs.yml#L47-L50). Remove `draft: true` to publish | 1 |
| **Photo or video on a question** | 1. Put a 16:9 `name.jpg` and `name.mp4` in `docs/assets/research/`. 2. In `research.yml`, remove the `# ` from the `media:` lines, or add the block described at lines 5-10. 3. Fill in `alt`. For YouTube, use `youtube: <id>` instead of `video`; a poster image is still needed | 1 + media |

The home page "Selected work" slots work the same way, through [home.yml](data/home.yml).

### 1.3 Design system

- **Tokens** are at the top of [notebook.css](docs/stylesheets/notebook.css): fonts and radii (56-66), day colours (72-107), night colours (111-144), and the mapping onto theme variables (148-166).
- **Colour meanings:** blue is research, teal is learning, oxblood is building and initiatives. Mint is the highlighter. The dark "ink" panel is for one focal element per page.
- **Type:** IBM Plex Sans for headings and interface, Source Serif 4 for reading, Plex Mono for code.
- **Naming:** every class starts with `ev-`, as `ev-block__part--variant`.
- **Main components:** page header, buttons, chips, tags, figure cards, direction and question cards, publications, topics, courses, stepper, career chart, ink panel.
- **Organisation:** 38 numbered sections, partly by page and partly by date added. Sections 29 to 39 are later passes that restyle earlier ones, so one component can live in two or three places.
- **JavaScript:** one 145-line file with five small behaviours, attached through HTML attributes: `data-filter`, `.ev-copy`, `data-dir`, `.ev-media__frame` and `data-reveal`. Each one subscribes to the theme's `document$`, which fires again after instant page changes.

### 1.4 Confusing or undocumented

- **Sizes look smaller than they are.** The theme makes 1rem equal 20px, so `0.7rem` is 14px. This is not written down.
- **"Now" is typed by hand** as `2026.92`, twice, at [about/index.md:120](docs/about/index.md#L120) and [127](docs/about/index.md#L127). The chart also ends at `2027.6` ([cv.yml:5](data/cv.yml#L5)). It will slowly become wrong.
- **Two topic counts.** Home counts open topics ([index.md:112](docs/index.md#L112)). About labels *all* topics "open" ([about/index.md:100](docs/about/index.md#L100)). They will disagree once one is taken.
- **Office hours are typed in three places:** [teaching/index.md:24](docs/teaching/index.md#L24), [146-147](docs/teaching/index.md#L146-L147) and [about/index.md:177](docs/about/index.md#L177).
- **An outdated CSS comment** at line 916 says each research direction has its own colour. All four are now blue.
- **Not sure:** the LNEE paper is `type: journal`, so its BibTeX says `@article`. LNEE is a book series, so it may belong under conference papers.
- **Not sure:** your `.venv` is a Linux one (Python 3.10), so I assume you work in WSL.

### 1.5 Build result

| Environment | Result |
|---|---|
| Zensical 0.0.66 on Windows, following `requirements.txt` | **Fails:** `invalid rss date_from_meta: 'No time zone found with key UTC'` |
| Same, plus `pip install tzdata` | Passes in 4 s, no warnings |
| Zensical 0.1.8 (latest), `--strict`, plus `tzdata` | Passes in 3 s, no warnings |

The failure only affects native Windows, which has no built-in time zone data. The live site matches this commit: same Zensical version, same CSS. All internal links and anchors resolve.

---

## Phase 2: Assessment

| Area | Rating |
|---|---|
| Editing workflow | **OK.** Good structure, poor protection against mistakes |
| Dependency risk | **OK.** Improving, but you are 3 months behind |
| Code quality | **OK.** Clean JS; CSS has grown in layers |
| Performance | **Good** |
| Accessibility | **Good** |
| SEO and social | **OK** |
| Mobile | **Good** |
| Security and hygiene | **Good**, with small gaps |

### 2.1 Editing workflow: OK

Keeping content in YAML is the right design, and most edits touch one file. The problem is what happens when you make a mistake. I tested typical ones on the pinned version with `--strict`:

| Mistake | Build says | What visitors would see |
|---|---|---|
| Wrong paper id in `research.yml` | No issues found | **The whole Research page shows raw template code** |
| Misspelled `thread` | No issues found | An empty tag; the paper is missing from its filter |
| Misspelled `status` | No issues found | A question with no status label |
| Unknown news `kind` | No issues found | An unstyled tag |
| Wrong link in `news.yml` | No issues found | A broken link |
| Media file missing | No issues found | A broken image |
| Unquoted `:` in a title | Build fails with a long Python error | Nothing changes; the live site stays up |

Version 0.1.8 does not solve the first case by itself. It publishes a "Macro Rendering Error" page and still passes `--strict`. Adding `on_error_fail: true` to the macros settings makes both versions stop the build.

Other friction:

- Logic, HTML and content are mixed in the pages. The career chart ([about/index.md:114-139](docs/about/index.md#L114-L139)) and the media block ([research/index.md:69-76](docs/research/index.md#L69-L76)) are the hardest to edit safely.
- "Selected work" text is written directly in [index.md:50-81](docs/index.md#L50-L81), not in YAML.

### 2.2 Dependency risk: OK

- **Status:** the latest is 0.1.8 (24 December 2026). You pin 0.0.66 (28 September). Zensical [entered beta](https://github.com/zensical/zensical/releases/) with 0.1.0 in November and says it plans to go stable about three months later. Releases are roughly weekly.
- **Your plugins** are all [supported natively](https://zensical.org/compatibility/plugins/): macros since 0.0.40, redirects since 0.0.58, blog since 0.0.64, rss since 0.0.65. I found no documented limitation that affects you.
- **Upgrade test:** your site builds unchanged on 0.1.8. The page list is the same, and the only text difference is two added labels, "Navigation" and "Search". I did not compare the pages pixel by pixel, or read the notes for 0.0.67 to 0.0.73.
- **Python:** 0.1.8 needs Python 3.11 or newer. Your local `.venv` is 3.10, so you need a new one.
- **Config format:** `mkdocs.yml` [can stay "for as long as you want"](https://zensical.org/docs/compatibility/mkdocs/migration/), although the project's direction is `zensical.toml`.
- **Watch out:** settings for unsupported plugins are silently ignored, so check the output after adding one.
- Only Zensical is pinned. Its own dependencies can change between deploys.

### 2.3 Code quality: OK

- **CSS size:** 5,075 lines and 110 KB (19 KB compressed). Fine for visitors, long for you.
- **Dead styles:** 55 rules, about 290 lines, for components no longer used: `ev-door*`, `ev-empty`, `ev-rows*`, `ev-profiles`, `ev-principles`, `ev-hours`, `ev-two*`, `ev-langline`, `ev-bio`, `ev-nowcard__meta`. Main blocks are at lines 570-656, 1797-1891, 2037-2118, 2300-2320 and 4104-4195.
- **Layering:** some components are styled twice, such as `.ev-topics` (2162 and 3232) and `.ev-courses-row--path` (3114 and 3225). There are 23 `!important` and 35 different font sizes.
- **Inline SVG:** eight drawings, 45 KB in total, each on a single line. Two of them are 24 KB of `docs/index.md`. That is fine for speed but makes the pages unpleasant to edit. The generator scripts are not in the repo, so the drawings cannot be regenerated.
- **JavaScript:** good. No errors on any page, and it is written so pages stay readable without it. One small gap: the Copy button does nothing if the browser refuses clipboard access ([filters.js:47](docs/javascripts/filters.js#L47)).

### 2.4 Performance: Good

Measured on the live site at phone size, on my connection without throttling:

| | Result |
|---|---|
| Page weight | 413 to 427 KB, 14 to 16 requests |
| Largest content visible | 1.1 to 1.5 s |
| Layout shift | 0.022 or less |

Fonts are about 290 KB of that. The italic serif alone is 127 KB on every page. Reducing the character set would be the only worthwhile saving. Future videos load only when clicked, which is right.

### 2.5 Accessibility: Good

I ran axe on all seven pages in light, dark and phone layouts (21 runs):

- No contrast failures found, and no violations in your own content. Automated tools cannot judge everything, so this is a good sign rather than a guarantee.
- The remaining reports come from the theme: the search box, the menu buttons and the page overlay.
- With reduced motion on, no animation runs. Drawings have text descriptions. Focus outlines are defined.

Small improvements:

- Career chart bars can be focused with the keyboard but have no role ([about/index.md:128](docs/about/index.md#L128)).
- On phones the bars lose their labels. The "All roles and degrees" list covers this.
- Paper titles are paragraphs, not headings ([publications.md:42](docs/research/publications.md#L42)), so screen reader users cannot jump between them.

### 2.6 SEO and social: OK

- **Good:** titles, descriptions, canonical links, sitemap, preview image and redirects.
- **Missing:** structured data (`Person`, `ScholarlyArticle`), which helps search engines connect you to your papers and profiles.
- Every page shares one preview image, and blog posts are marked as `website` rather than `article` ([main.html:15](overrides/main.html#L15)).

### 2.7 Mobile: Good

No page scrolls sideways at 390 px, and layouts stack cleanly. I checked an emulated phone, not a real one.

### 2.8 Security and hygiene: Good

- **Workflow permissions** are minimal ([deploy.yml:6-9](.github/workflows/deploy.yml#L6-L9)). `.gitignore` is correct, and I noticed no secrets among the tracked files.
- **CV PDF:** contains your university email and a street address (Bill Clinton Street, Tirana). I found no phone number or birth date. Remove the address if it is your home.
- **Git history** holds about 14 MB of deleted research images and videos. Anyone can still download them. This only matters if they were not meant to be public.
- **Reproducibility:** the workflow uses `python-version: 3.x`, which will change on its own, and has no `--strict`.

### 2.9 Top 5 improvements without changing framework

Ordered by value per hour. I tested items 1, 3 and the two techniques in item 4 in a scratch copy.

| # | Improvement | By hand |
|---|---|---|
| 1 | **Stop broken pages from publishing.** Add `on_error_fail: true` under `macros:` in `mkdocs.yml`, and `--strict` to the deploy build | 10 min |
| 2 | **Fix the facts:** DOI, CV PDF, empty Writing page, and the About topic count | 1 h |
| 3 | **Check the data before every deploy.** A script of about 40 lines tests ids, threads, statuses, links and media files, and names the bad entry. My prototype caught all six silent mistakes above | 1 to 2 h |
| 4 | **Say each thing once.** Move office hours and "Selected work" to YAML, compute "now" with `now()`, and move the SVGs to `partials/` using the macros `include_dir` setting. `docs/index.md` drops from 32 KB to about 6 KB | 3 to 4 h |
| 5 | **Upgrade and tidy.** Zensical 0.1.8 with Python 3.12 fixed in the workflow, `tzdata` for Windows, then remove the dead CSS and merge sections 29-39 into their components | 4 to 6 h |

With item 3 in place, a typo gives you this instead of a broken page:

```
"How do we generate trajectories that are mean": unknown paper plaku-2026-typo
```

---

## Phase 3: Should you refactor?

Versions checked today: Zensical 0.1.8, Astro 7.5.3, Next.js 16.5.3, Eleventy 3.2.0, Hugo 0.173.1. For option D I chose **Eleventy**, because its Nunjucks templates are very close to Jinja, so your pages would need the least rewriting. Hugo is the runner-up.

Effort is my estimate, not a measurement. "By hand" means you doing it, in full working days. The last effort row is for me doing the coding, with you reviewing.

| | **A. Improve Zensical** | **B. Astro** | **C. Next.js / React** | **D. Eleventy** |
|---|---|---|---|---|
| YAML data | No change | Works, but every entry needs an `id` (only papers have one now) | Write your own loading and checks | Needs a small YAML add-on |
| Jinja pages | No change | Rewrite 5 pages as Astro components | Rewrite as React components | Mostly copy, with small syntax changes |
| Blog and RSS | No change | Official RSS package; build lists, categories and archive | Build all of it | RSS plugin; build lists and categories |
| Redirects | No change | Built in; anchors work in my test | [Not supported in static export](https://nextjs.org/docs/app/guides/static-exports); make 12 pages by hand | Make with a small template |
| CSS, SVG, JS | No change | Reusable, but the theme's base styles must be replaced: 610 CSS lines mention its `.md-typeset` class | Same, plus converting SVG to JSX | Same as Astro |
| Lost from the theme | Nothing | Search, menu, dark mode switch, code copy, instant navigation | Same | Same |
| **Effort by hand** | **1 to 2 days** | **6 to 9 days** | **9 to 13 days** | **5 to 8 days** |
| **Effort if I do it** | Under 1 hour, plus about 1 hour of your review | A few hours, plus 1 to 2 days of your review | A few hours, plus about 2 days | A few hours, plus 1 to 2 days |
| Gets easier | Safe edits, readable pages | Checked data, reusable components, full design freedom, image optimisation | Interactive features | Full control with familiar templates |
| Gets harder | Nothing | You own the header, search and menu; second language and toolchain | Everything on the left, plus React concepts for a site that is mostly text | You own everything; few built-in checks |
| Long-term upkeep | Low: 1 package, occasional upgrades | Medium: 198 npm packages for Astro alone; versions 5, 6 and 7 came within 19 months | High | Medium |
| Main risk | Zensical is still beta | Weeks of parity work, and visual regressions | Too much tool for the job | v4 is in alpha and the project is being renamed |

**What I verified about Astro.** Its best argument is data checking, so I tested it. A misspelled `thread` stops the build with a clear message. An unknown paper id also stops it, but only as a generic "cannot read properties of undefined" error unless you add your own check. So item 3 above gives you most of this benefit, with a better message, in about two hours.

Astro 7 also needs Node 22.23.4 or newer. Your computer has Node 18.

**Hugo in short:** a single program with no npm packages, plus built-in YAML, RSS and redirects. That makes it the lowest upkeep of the alternatives. But every template must be rewritten in its own template language, which is why I rank it behind Eleventy for this repo.

---

## Phase 4: Recommendation

### Stay on Zensical and do the five improvements

1. **Your main goal is easy maintenance, and you are close.** Adding news, a topic or a paper is already a one-file edit. What is missing is a safety net, which costs hours, not weeks.
2. **A migration would not improve what visitors see.** The site is fast, accessible and distinctive now. Your CSS already controls the look, so the framework is not limiting the design.
3. **You would take on more code.** Search, menu, dark mode and blog lists come free today. After a move, they are yours to maintain.
4. **The dependency risk is falling.** Zensical is in beta, supports all your plugins, and your site already builds on the latest version.
5. **You keep your exit.** Content in YAML and Markdown, plus your own CSS, can move later. Items 3 and 4 make a future move cheaper too.

There is also a pattern worth noticing. The history shows several redesigns since 30 September, while the CV, the DOI and the blog fell behind. Your next hours are worth more in content: a real photo, a research video and a first essay.

### Suggested order

| Step | Contents | Check before merging |
|---|---|---|
| 1 | Items 1 and 2 | Build passes; DOI opens; new CV downloads |
| 2 | Item 3 | A deliberate typo stops the build |
| 3 | Item 4 | Pages look the same before and after |
| 4 | Item 5, on a branch | Compare all pages in light, dark and phone layouts |

After that, upgrade Zensical about every three months, on a branch.

### What would change my mind

Move to **Astro** if one of these happens:

- Zensical has no stable release by the end of 2027, or its releases stop for several months.
- It drops `mkdocs.yml`, or one of macros, blog, redirects or rss.
- You need something it does poorly, such as a second language with shared data, interactive demos in many pages, or a page per paper generated from YAML.
- The theme starts to fight your design, so that upgrades regularly break your CSS.

If that day comes: build on a branch while `main` stays live, port one page at a time starting with Publications, compare each page with the current one, keep all 7 page URLs, 12 redirects and the feed address, and switch the deploy workflow last.

---

## How this was checked, and what was not

- **Tested:** builds on both versions, 9 deliberate edits and mistakes, 21 accessibility runs, live page weight, all internal links, the three DOIs, and three small Astro builds.
- **Not tested:** real phones, Safari and Firefox, screen readers, a slow connection, and full builds in Next.js, Eleventy or Hugo. Those columns rest on their documentation and my judgement.
- **Could not check:** your GitHub repository settings and past deploy runs, because the `gh` tool is not installed here.
- **RoboTech link:** the UMT page answered my automated request with an error (406). It probably works in a browser, but please click it once.

Main sources: [Zensical plugins](https://zensical.org/compatibility/plugins/), [Zensical releases](https://github.com/zensical/zensical/releases/), [Zensical roadmap](https://zensical.org/roadmap/), [Astro content collections](https://docs.astro.build/en/guides/content-collections/), [Astro 7 upgrade](https://docs.astro.build/en/guides/upgrade-to/v7/), [Next.js static export](https://nextjs.org/docs/app/guides/static-exports), [Eleventy versions](https://www.11ty.dev/docs/versions/), [Eleventy data formats](https://www.11ty.dev/docs/data-custom/), [Hugo URLs](https://gohugo.io/content-management/urls/), and the PyPI, npm and Crossref registries.
