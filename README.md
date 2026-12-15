# 6g-rupa-website

Website for 6G-RUPA, published at <https://6grupa.com>.

Built with [Hugo](https://gohugo.io) (extended, 0.146 or newer; CI uses 0.149.0)
and its own templates in `layouts/`. There is no external theme.

## Run locally

```sh
hugo server
```

## Where things live

```
content/                 Markdown pages: about, research, software, contact, news/, learn/ (explainers)
content/_index.md        Home page hero text (deck in front matter, intro in the body)
data/publications.yaml   Papers, preprints, posters and talks (home page and /research/)
data/software.yaml       Software and datasets, listed on /software/
data/videos.yaml         The video series, shown on /learn/ and (first playable one) on the home page
assets/img/research/     Publication pages, logos and screenshots used by those two files
layouts/                 Page templates, partials, shortcodes and Markdown render hooks
layouts/_partials/layer-diagram.html   The recursive layer diagram on the home page
assets/css/main.css      All styles; colour tokens for light and dark at the top
assets/img/og.png        Link-preview image for social cards
static/fonts/            Self-hosted Archivo and Source Serif 4 (SIL OFL)
```

## Writing

- **News**: add a page bundle under `content/news/` with `title`, `description`
  and `date`. The description is shown in lists and under the title.
- **Explainers**: add a page bundle under `content/learn/` with
  `categories: ["Article"]`; the Learn page only lists that category.
  `content/posts/` only holds older copies of news items; `/posts/` redirects to `/learn/`.
- **Plain-language pages**: every paper gets one. Write it as an explainer
  under `content/learn/`, then set `explained: /learn/<slug>/` on the paper's
  entry in `data/publications.yaml` (or `data/software.yaml`). That adds the
  link under the paper, the source box on the page, and its place under "The
  papers in plain words" on `/learn/`.
- **Videos**: add or update an entry in `data/videos.yaml`. Set `youtube`
  (video id) or `drive` (Google Drive file id, shared as "Anyone with the
  link"); without either the video is listed as coming soon.
- **Publications**: add an entry to `data/publications.yaml` with `kind` set
  to `paper`, `preprint`, `poster` or `talk`. On a page, list them with
  `{{< publications >}}` or filter: `{{< publications kind="poster,talk" >}}`.
- **Software and data**: add an entry to `data/software.yaml`; `{{< software >}}`
  lists them.
- **Pictures**: put the image in `assets/img/research/` and reference it with
  `image:` in either file (see the comments at the top of each for `visual`,
  `logo`, `video` and `fit`). To make a page thumbnail from a PDF:
  `pdftoppm -f 1 -l 1 -r 100 -png -singlefile paper.pdf assets/img/research/name`.

Shortcodes: `pdf` (embedded PDF with open/download buttons), `publications`,
`software`, `alert` (a highlighted note), and `diagram` (an SVG from the page
bundle, inlined so it follows the light and dark themes).

Terminology: the site names the architecture's layers "N Layer" and
"N−1 Layer", as in the papers; avoid "DIF".
