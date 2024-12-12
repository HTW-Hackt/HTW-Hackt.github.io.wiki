# On a Mac (Apple Silicon)

## Setup

Install and initialise Ruby management:

```
brew install rbenv
rbenv init

echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc
source ~/.zshrc
```

Install Ruby according to GitHub pages [dependencies](https://pages.github.com/versions/)

```
rbenv install 3.3.4
rbenv global 3.3.4
```

Install requiered Ruby gems

```
gem install bundler jekyll
```

Setup Project

`cd <path>/HTW-Hackt.github.io` and create a *Gemfile* with the content:

```
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
```

Add the Gemfile to you `.gitignore` as we do not want to unnecessarily publish it.

Run `bundle install`.

## Test Locally

In the `_config.yml` add `url: "http://localhost:8000"`.
**Make sure to revert this change before pushing.**

To serve the site locally run: `bundle exec jekyll serve`


