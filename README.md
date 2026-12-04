# denbonte.github.io

Repository for my personal GitHub page.

![Site preview](site_preview_wide.png)

The [stunning Jekyll template](https://github.com/bchiang7/bchiang7.github.io) was developed by [@bchiang7](https://github.com/bchiang7).

## Local preview

The site uses Jekyll 3.10, matching GitHub Pages. Gulp and Node packages are no
longer required: Jekyll compiles the SCSS and copies `js/main.js` directly.
With Ruby and Bundler available, install the locked dependencies once:

```sh
bundle install
bundle exec jekyll serve --config _config.yml,_config_dev.yml
```

Open http://127.0.0.1:4000 and keep the command running while editing. Changes
rebuild automatically. Stop the server with Ctrl+C. This only serves a local
preview; it does not commit, push or publish anything.

To check the production build:

```sh
bundle exec jekyll build
```

`npm start` and `npm run build` are optional shortcuts for the same commands.

## Publications

`_data/publications.yml` holds reviewed publication records, in display order.
It currently contains five selected papers, with journal and GitHub links and
press links where available. The section also links to Google Scholar for the
full publication list.
The template supports paper, preprint, code and dataset
links in `links`, and labelled coverage links such as `NYT article` in `press`.
Use one entry for each work, grouping preprint and published versions together.
Add YAML records beginning with `- title:`; the commented example in the file
shows the fields and indentation. Records appear
in file order. The `press` list is optional, and its labels are shown literally.
Mark unpublished work with `status: Preprint`. Press coverage stays distinct
from the venue and publication status.
An optional `author_note` explains shared authorship markers. Display Dennis
first within a confirmed joint-first-author group, preserving the other author
positions; otherwise retain the published author order.

The publication section follows Background on the same scrolling page. The
opening introduction is preserved, and no thesis section has been added.
Mentoring is mentioned within Background rather than as a standalone section.
