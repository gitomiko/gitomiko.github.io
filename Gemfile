source "https://rubygems.org"

# Matches the gem versions GitHub Pages runs, so local previews match production.
gem "github-pages", group: :jekyll_plugins

# Plugins used by the site (also listed in _config.yml).
group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
end

# Windows / JRuby compatibility helpers (harmless elsewhere).
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]
