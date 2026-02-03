# CLAUDE.md - AI Assistant Guide

This document provides essential context for AI assistants working with this codebase.

## Project Overview

This is an **Academic Pages** website - a Jekyll-based static site generator template designed for academic personal websites. It's built on top of the Minimal Mistakes Jekyll theme and hosted via GitHub Pages.

**Purpose**: Showcase academic work including publications, talks, teaching experience, portfolio projects, and blog posts.

## Technology Stack

| Category | Technology |
|----------|------------|
| Static Site Generator | Jekyll (Ruby) |
| Template Language | Liquid |
| Content Format | Markdown (Kramdown with GFM) |
| Configuration | YAML |
| Styling | SCSS/SASS |
| JavaScript | jQuery + plugins (FitVids, Magnific Popup, Smooth Scroll) |
| Package Manager | NPM (frontend), Bundler (Ruby) |
| Hosting | GitHub Pages |

## Directory Structure

```
├── _config.yml          # Main site configuration
├── _pages/              # Static pages (about, CV, etc.)
├── _posts/              # Blog posts
├── _publications/       # Academic publications
├── _talks/              # Conference talks/presentations
├── _teaching/           # Teaching materials
├── _portfolio/          # Portfolio projects
├── _drafts/             # Unpublished drafts
├── _layouts/            # Jekyll layout templates
├── _includes/           # Reusable template components
├── _sass/               # SCSS stylesheets
├── _data/               # Navigation, UI text, authors
├── assets/              # CSS, JS, fonts
├── files/               # Downloadable files (PDFs, etc.)
├── images/              # Image assets
├── markdown_generator/  # Python utilities for batch content
└── talkmap/             # Talk location visualization
```

## Common Commands

### Local Development

```bash
# Install Ruby dependencies
bundle install

# Install JavaScript dependencies
npm install

# Serve site locally (available at localhost:4000)
jekyll serve -l -H localhost

# Build site without serving
jekyll build
```

### JavaScript Build

```bash
# Minify JavaScript files
npm run build:js

# Watch for JS changes and rebuild
npm run watch:js
```

### Docker Development

```bash
# Build Docker image
docker build -t jekyll-site .

# Run site in container
docker run -p 4000:4000 --rm -v $(pwd):/usr/src/app jekyll-site
```

## Content Collections

### File Naming Convention
All collection items use: `YYYY-MM-DD-descriptive-title.md`

### Publications (`_publications/`)
```yaml
---
title: "Paper Title"
collection: publications
category: manuscripts  # or: books, conferences
permalink: /publication/YYYY-MM-DD-title
excerpt: "Short description"
date: YYYY-MM-DD
venue: "Journal/Conference Name"
paperurl: "https://link-to-paper"
citation: "Full citation text"
---
```

### Talks (`_talks/`)
```yaml
---
title: "Talk Title"
collection: talks
type: "Conference presentation"  # or: Tutorial, Workshop
permalink: /talks/YYYY-MM-DD-title
venue: "Conference Name"
date: YYYY-MM-DD
location: "City, Country"
---
```

### Teaching (`_teaching/`)
```yaml
---
title: "Course Name"
collection: teaching
type: "Undergraduate course"
permalink: /teaching/course-name
venue: "University Name"
date: YYYY-MM-DD
location: "City, Country"
---
```

### Blog Posts (`_posts/`)
```yaml
---
title: "Post Title"
date: YYYY-MM-DD
permalink: /posts/YYYY/MM/title
tags:
  - tag1
  - tag2
---
```

### Static Pages (`_pages/`)
```yaml
---
title: "Page Title"
permalink: /page-url/
author_profile: true
---
```

## Configuration Reference

### Key `_config.yml` Sections

- **Site Settings** (lines 9-17): title, name, description, URL
- **Author Info** (lines 22-74): profile, bio, social links
- **Publication Categories** (lines 77-83): books, manuscripts, conferences
- **Collections** (lines 213-225): teaching, publications, portfolio, talks
- **Defaults** (lines 229-282): layout defaults per collection type
- **Plugins** (lines 299-304): jekyll-feed, jekyll-sitemap, jemoji, etc.

### Navigation
Edit `_data/navigation.yml` to modify the header menu.

### UI Text
Edit `_data/ui-text.yml` for multilingual UI strings.

## Code Conventions

### Markdown
- Use Kramdown with GitHub Flavored Markdown
- MathJax is available for equations: `$$ equation $$`
- Emoji support via jemoji: `:emoji_name:`

### Liquid Templates
- Use `{% include %}` for reusable components
- Access frontmatter with `{{ page.variable }}`
- Loop collections with `{% for item in site.collection %}`

### SCSS Organization
```
_sass/
├── _variables.scss    # Colors, fonts, sizes
├── _mixins.scss       # Reusable mixins
├── _base.scss         # Base element styles
├── _page.scss         # Page layout styles
└── vendor/            # Third-party (Font Awesome, Susy, etc.)
```

### JavaScript
- Main source: `assets/js/_main.js`
- Custom plugins: `assets/js/plugins/`
- Built output: `assets/js/main.min.js`
- Use jQuery patterns for DOM manipulation

## Important Files to Know

| File | Purpose |
|------|---------|
| `_config.yml` | All site-wide settings |
| `_data/navigation.yml` | Header menu structure |
| `_includes/author-profile.html` | Sidebar author info |
| `_layouts/single.html` | Default page layout |
| `assets/css/main.scss` | Main stylesheet entry |
| `assets/js/_main.js` | Main JavaScript source |

## Development Guidelines

1. **Content Changes**: Edit Markdown files in collections; no build step needed for content
2. **Style Changes**: Edit SCSS in `_sass/`; Jekyll rebuilds automatically in serve mode
3. **JS Changes**: Edit `assets/js/_main.js`, then run `npm run build:js`
4. **Config Changes**: Edit `_config.yml`; requires server restart
5. **Always test locally** before pushing: `jekyll serve -l -H localhost`

## Deployment

GitHub Pages automatically builds and deploys on push to the main branch. The build output (`_site/`) is excluded from git.

## Batch Content Generation

Python scripts in `markdown_generator/` can create content from TSV files:
- `publications.py` - Generate publication pages
- `talks.py` - Generate talk pages
- Jupyter notebooks available for interactive use

## Troubleshooting

- **Server not reloading**: `_config.yml` changes require restart
- **Missing dependencies**: Run `bundle install` and `npm install`
- **Build fails on GitHub**: Check repository settings for Pages configuration
- **Images not showing**: Place in `images/` and reference as `/images/filename.ext`
