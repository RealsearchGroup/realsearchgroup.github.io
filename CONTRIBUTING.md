# Updating the Realsearch website

Everything on the site is a small text file. To add or change something, add or edit one file and open a pull request. You can do all of it in the browser on GitHub (no git or Ruby needed): open the folder, click **Add file → Create new file**, paste a template below, then **Commit changes → Create a pull request**.

When you open the pull request a check runs automatically and tells you in plain English if something is missing or mistyped.

| I want to… | Add or edit a file in… |
|---|---|
| add or update myself | `_people/` |
| add a paper | `_publications/` |
| add a gallery photo | `_pictures/` |

## Naming rules (cheat sheet)

Use lowercase letters, numbers and hyphens only. No spaces, no capitals, no underscores.

| Thing | File name | Example |
|---|---|---|
| Person | `_people/firstname-lastname.md` | `_people/jane-doe.md` |
| Person's photo | `img/people/firstname-lastname.jpg` (same name as the person file) | `img/people/jane-doe.jpg` |
| Paper | `_publications/year-a-few-title-words.md` | `_publications/2026-closing-the-chain.md` |
| Gallery entry | `_pictures/YYYY-MM-DD.md` (the event date) | `_pictures/2026-03-02.md` |
| Gallery photo | `img/gallery/short-description.jpg` | `img/gallery/spring-2026-dinner.jpg` |

Images: `.jpg` (or `.png` for logos), under about 1MB. Names must be unique, because a new file with an existing name replaces the old one.

Each person's page (`/people/<name>/`) automatically lists every paper whose `authors` line contains their name, so you only ever enter a paper once.

## Add yourself — `_people/firstname-lastname.md`

Upload your photo to `img/people/` first. Leave out any line you don't need. If there is no `image`, a colored badge with your initials is shown instead.

**Photo naming and size:** name the file the same as your people file, in lowercase with hyphens: `jane-doe.jpg` for `_people/jane-doe.md`. Use `.jpg`, roughly square (the site crops it to a circle around the center, so keep your face centered), at least 400px and at most about 1MB.

```yaml
---
name: Jane Doe
role: grad            # faculty | postdoc | grad | alum
image: /img/people/jane.jpg
website: https://example.com
linkedin: https://www.linkedin.com/in/janedoe/
github: janedoe       # username only
scholar: https://scholar.google.com/citations?user=XXXX
position: Research Assistant   # optional, shown under your name
aliases:              # other spellings of your name used on papers
  - Jane Q. Doe
---
```

Each of `website`, `linkedin`, `github` and `scholar` becomes a button on your page. Text written below the closing `---` shows up on your page as a short bio.

### When you graduate or leave

Change `role: grad` to `role: alum` in your file. Optionally add where you went:

```yaml
role: alum
joined: 2021
left: 2026
now: "Software Engineer at Example Inc."
```

Your page and all your papers stay on the site.

## Add a paper — `_publications/2026-short-title.md`

The file name only has to be unique; `year-a-few-words-of-the-title.md` works well.

```yaml
---
title: "The Full Title of the Paper"
authors: "Jane Doe, Laurie Williams"
year: 2026
venue: "IEEE/ACM International Conference on Software Engineering (ICSE)"
type: inproceedings   # inproceedings (conference/workshop) | article (journal) | book
link: https://doi.org/10.0000/example
---
```

- Write authors exactly as they appear on the paper, separated by commas. Names are matched against `name` and `aliases` in `_people/`.
- Put the title and any value containing a colon (`:`) inside "double quotes".
- `link` is optional.

## Add a gallery photo — `_pictures/YYYY-MM-DD.md`

Upload the photo to `img/gallery/` first, then add:

```yaml
---
title: Spring 2026 Dinner
subtitle: Dinner Gathering
description: One sentence shown under the photo on the Gallery page and on the photo's own page.
layout: picture
last-updated: 2026-03-02             # same date as the file name; controls the Gallery order
image: /img/gallery/spring-2026-dinner.jpg
---

Optional longer text shown on the photo's own page.
```

## Archived profiles

MS and REU student profiles in `_people/` carry `published: false` in the front matter and are skipped by Jekyll. The files stay on disk as an archive. To re-enable one, delete the `published: false` line.

Only the `faculty`, `postdoc`, `grad` and `alum` roles are listed in `_config.yml`.

## Preview the site on your computer (optional)

```
bundle install
bundle exec jekyll serve      # then open http://127.0.0.1:4000
ruby scripts/validate.rb      # the same check that runs on pull requests
```
