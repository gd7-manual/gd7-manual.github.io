# Only needed to preview locally: bundle install && bundle exec jekyll serve
# Not using the github-pages gem: it doesn't support Ruby 4. GitHub's own build ignores this file.
source "https://rubygems.org"
gem "jekyll", "~> 4.4"
gem "wdm", "~> 0.2.0", :install_if => Gem.win_platform?
group :jekyll_plugins do
  gem "jekyll-remote-theme"
  gem "jekyll-seo-tag"
  gem "jekyll-include-cache" # required by just-the-docs
end
gem "webrick"
