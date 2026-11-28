# Trust Boundary

A blog about cybersecurity, AI, and AI ethics, built with Jekyll and hosted free on GitHub Pages at https://vemanuel03.github.io.

## Add a post

1. Copy `_templates/post-template.md` into `_posts/`.
2. Name it `YYYY-MM-DD-short-title.md`.
3. Fill in the title, description, date, and tags (`cybersecurity`, `ai`, `ethics`), then write the post below the front matter.
4. Commit to `main`. GitHub Pages rebuilds the site in about a minute.

A post dated in the future stays hidden until that date.

## Change the site

- Name, tagline, and author: `_config.yml`
- Topics: `_data/topics.yml`
- About page: `about.md`
- Colors and fonts: the variables at the top of `assets/css/main.css`

## Preview on your computer (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
