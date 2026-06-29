# Personal Site (Jekyll + GitHub Pages)

A portfolio and blog built with Jekyll using custom layouts (in `_layouts/`)
and a minimal black-and-white stylesheet — no external theme. Deployed via
GitHub Pages' built-in Jekyll build.

## File overview

| File / folder            | Purpose                                              |
|--------------------------|------------------------------------------------------|
| `_config.yml`            | Site settings (title, theme, nav, plugins, URLs).    |
| `index.md`               | Home page.                                           |
| `about.md`               | About page.                                          |
| `portfolio.md`           | Portfolio / projects page.                           |
| `blog.md`                | Lists all blog posts.                                |
| `_posts/`                | Blog posts, named `YYYY-MM-DD-title.md`.             |
| `_layouts/`              | Custom HTML layouts (default, home, page, post).     |
| `assets/css/style.scss`  | The site's black-and-white stylesheet.               |
| `Gemfile`                | Gem versions matching GitHub Pages (local preview).  |
| `.gitignore`             | Ignores build output and local files.                |

## Before you publish — edit these

1. In `_config.yml`: review `title`, `description`, `url`, and `github_username`.
2. If this is a **project site** (repo NOT named `username.github.io`), set
   `baseurl: "/your-repo-name"` in `_config.yml`.
3. Replace placeholder content in `about.md`, `portfolio.md`, and the sample post.

## Publish to GitHub Pages

1. Create a GitHub repo.
   - **User site:** name it exactly `YOURNAME.github.io` → serves at the root.
   - **Project site:** any name → serves at `YOURNAME.github.io/repo-name`.
2. Push these files to the `main` branch.
3. Repo **Settings → Pages** → Source: "Deploy from a branch" → Branch: `main`,
   Folder: `/ (root)` → Save.
4. Wait ~1 minute; your site appears at the URL shown on that settings page.

## Preview locally (optional)

Requires Ruby + Bundler.

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

## Notes

- GitHub Pages only allows whitelisted plugins. The three used here
  (`jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`) are all supported.
- Use `{{ "/path" | relative_url }}` for internal links so they work on both
  user and project sites.
