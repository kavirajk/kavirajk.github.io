# Kaviraj's notes & thoughts

Personal website, built with Jekyll and served by GitHub Pages.

## Writing a post

Add a markdown file to `_posts/` named `YYYY-MM-DD-slug.md`:

```markdown
---
layout: post
title: My new post
summary: One-line description (used for SEO).
tags: [go, distributed-systems]
---

Write in plain markdown. Fenced code blocks get syntax highlighting.
```

A new tag needs a one-time stub page at `tag/<tag>/index.html`, because GitHub Pages
doesn't run custom plugins (copy any existing one and change the tag).

Homepage bio, projects, social links and nav live in `_config.yml`.

## Serve the site locally

```
bundle install
bundle exec jekyll serve
```

Or with Docker:

```
docker run --rm -it -p 4000:4000 -v "$PWD":/site -w /site ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

## Design

"Plain Terminal": Geist + Geist Mono (self-hosted in `assets/fonts`, SIL OFL),
styles in `assets/css/main.scss`, dark/light theme following the OS with a manual toggle.
