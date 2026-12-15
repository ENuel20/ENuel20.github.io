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

## Adding an article

Create a file in `_posts/` named `YYYY-MM-DD-title.md`. The filename date is the publication date.

```yaml
---
title: "The title as it will appear"
date: 2026-12-12 10:00:00 +0100
topic: "Kernel"            # optional label, shown in the archive
layout: post
description: "One line for search engines and social previews."
---
```

Then write Markdown below the front matter. The archive at `/writing/`, the homepage preview and the
RSS feed (`/feed.xml`) all update automatically — no HTML needs editing.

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
match the slugified heading text.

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
