To test your local content you can use a quick hack and host just static files via `python3 -m http.server`. This is not really useful tho.

# Setup

Install and initialise Ruby management:

MacOS, using [homebrew](https://brew.sh): `brew install rbenv`

```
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

Run `bundle install`.

# Serve Locally

To serve the site locally run: `bundle exec jekyll serve`


