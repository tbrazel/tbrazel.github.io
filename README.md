# tbrazel.github.io

## Chirpy
This page uses the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme for [Jekyll](https://jekyllrb.com/). It was built off the [Chirpy starter](https://github.com/cotes2020/chirpy-starter) repo.

## Layout

| Path | What lives there |
| --- | --- |
| `index.md`, `_tabs/` | Home page and sidebar tabs (research, notes, teaching, links) |
| `_data/` | Publications, notes, teaching, travel; `_data/supplementary/` holds the supplementary tables and menu |
| `_includes/`, `_layouts/` | Theme overrides (`head`, `sidebar`, `topbar`) plus page partials; `_includes/supplementary/` is for the supplementary pages only |
| `supplementary/` | Supplementary pages for papers (EEG, Wronski). These URLs are cited in papers, so don't move them |
| `teaching/` | Course pages (pinned with `permalink`) |
| `talks/_src/<name>/` | Talk sources; `tools/build-talks.sh` builds them into `talks/<name>/` (git-ignored, CI builds them) |
| `assets/papers/`, `assets/notes/`, `assets/coursenotes/`, `assets/misc/CV.pdf` | Public PDFs; their URLs are linked from elsewhere, so keep the paths stable |
| `assets/images/` | Site images (`assets/img/favicons/` is where Chirpy looks for favicons) |
| `assets/css/`, `assets/js/` | Custom styles and scripts, one per page where possible |
| `assets/raw_data/` | Downloadable data and the subgroup-lattice JSON for the supplementary graphs |
| `assets/lib/` | Vendored copy of [chirpy-static-assets](https://github.com/cotes2020/chirpy-static-assets); leave as is |
| `tools/` | `run.sh` (local server), `test.sh` (build + html-proofer), `build-talks.sh` |
