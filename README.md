# enuel20.github.io

Personal site for Omokefe Onanaroghene — Jekyll, deployed by GitHub Actions to GitHub Pages at
<https://enuel20.github.io/>.

No frameworks, no JavaScript, no external fonts, no analytics. The layout is plain document flow with
absolute positioning and table-centring, so it renders in old browsers and works with JavaScript
disabled.

## Visual language

Flat, monochrome and typographic, after the yeezy.com idiom:

| | |
| --- | --- |
| Paper | `#ffffff` |
| Ink | `#000000` |
| Muted text | `#343434` |
| Hairline | `#e6e6e6` |
| Type | monospace everywhere, 16px/400, uppercase labels with wide tracking |

Structure follows the reference layout: a fixed 64px masthead, with the name at 8px from the top and
16px from the left edge and the navigation mirrored on the right, 16px gaps between items, and a hero
that fills the viewport below the masthead with its content centred both ways.

No shadows, no gradients, no rounded corners, no cards, and no borders on the chrome — separation
comes from space, with hairlines only where a list needs them.

All colours are literal hex values at the top of `assets/css/style.css` (no CSS custom properties, so
they cannot break in older browsers). Retune the palette there.

## Run locally

Requires Ruby 3.x and Bundler.

```sh
bundle install
bundle exec jekyll serve
# http://127.0.0.1:4000
```

Production build without the server:

```sh
bundle exec jekyll build      # output in _site/
```

## Writing and editing articles

Every article on `/writing/` is one Markdown file in `_posts/`. The archive, the homepage preview and
the RSS feed (`/feed.xml`) are all generated from that directory on every build, so nothing else has
to be touched: adding a file publishes an article, deleting one removes it, and no list is ever
edited by hand.

### Edit an existing article

**In the browser** — fine for prose:

1. Open the file on GitHub, for example `_posts/2026-12-12-lkmp-mentorship.md`.
2. Click the pencil icon and edit the Markdown *below* the closing `---` of the front matter.
3. **Commit changes**, straight to `main`.
4. The Actions run rebuilds and deploys in about a minute.

**Locally** — do this when the edit touches links, tables or the table of contents, so the result can
be seen before it goes live:

```sh
bundle exec jekyll serve       # http://127.0.0.1:4000/writing/
git add -A
git commit -m "Fix a line in the mentorship post"
git push origin main
```

**The URL comes from the filename and `date:`, not from `title:`.** `_posts/2026-12-12-lkmp-mentorship.md`
publishes at `/writing/2026/12/12/lkmp-mentorship/`. Editing the body or the title leaves the URL
alone, so links already shared keep working; renaming the file or changing `date:` moves the page and
breaks them.

### Add an article

Create `_posts/YYYY-MM-DD-title.md`. The filename date is the publication date, and the slug becomes
the URL:

```yaml
---
layout: post
title: "The title as it will appear"
date: 2026-12-12 10:00:00 +0100
topic: "Kernel"            # optional label, shown in the archive
description: "One line for search engines and social previews."
---
```

Write Markdown below the front matter. The article appears on `/writing/`, on the homepage and in the
feed on the next build. A post dated in the future stays hidden until that date.

The archive and homepage show a deliberate empty state while `_posts/` is empty, so the site never
invents content.

### Table of contents

Optional, per article. List the headings you want to link to:

```yaml
toc:
  - title: "The problem"
    anchor: "the-problem"
  - title: "What the patch does"
    anchor: "what-the-patch-does"
```

Kramdown generates `id` attributes for headings automatically from `## Heading`, so the anchors must
match the slugified heading text — lowercase, punctuation dropped, spaces to dashes:
`## Habits, notes, and thanks` → `habits-notes-and-thanks`. Renaming a heading means updating its
`toc:` entry too, or the contents links to nothing.

### Two things that will bite

- **`{% raw %}` and `{{` in prose.** Jekyll treats them as Liquid and fails the build. Wrap such a
  snippet in `{% raw %}…{% endraw %}`.
- **Raw HTML blocks** such as the `<figure>` elements in the mentorship post must start at column 0,
  be indented inside, and have a blank line above and below. Otherwise kramdown treats them as
  paragraph text and escapes the tags into visible code.

## Replacing the portrait

Drop your image at `assets/images/profile.jpg` — that exact path is the only one the homepage looks
for. Nothing else changes: the page checks whether the file exists and swaps the placeholder for the
real image on the next build.

Until then the homepage shows a black plate with the initials. That is intentional, not a broken
image. Use roughly 4:3, under ~150 KB, compressed (`jpegoptim --max=82` or similar).

## Deployment

`.github/workflows/pages.yml` builds the site and deploys it on every push to `main`.

Note: the repository currently has GitHub's built-in "pages build and deployment" pipeline running
as well, because Pages is set to *Deploy from a branch*. Both succeed, so every push deploys twice
(same output). To make the workflow the only pipeline: **Settings → Pages → Build and deployment →
Source: GitHub Actions**. After that, only `.github/workflows/pages.yml` runs.

The site is live at <https://enuel20.github.io/> once the `deploy` job succeeds.

## Structure

```
_config.yml              site metadata, permalinks, feed
_layouts/default.html    page shell (head, masthead, footer)
_layouts/post.html       article layout
_includes/               head, masthead, footer
index.html               homepage
about.md                 /about/
projects.md              /projects/
writing/index.html       /writing/ archive
_posts/                  articles as Markdown
assets/css/style.css     the whole stylesheet
assets/images/           profile.jpg (portrait)
.github/workflows/       Pages build + deploy
```
