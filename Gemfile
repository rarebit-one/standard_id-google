# frozen_string_literal: true

source "https://rubygems.org"

# Specify your gem"s dependencies in standard_id_google.gemspec
gemspec

gem "irb"
gem "ostruct"
gem "rake", "~> 13.4"

group :development, :test do
  gem "rspec", "~> 3.0"
  gem "webmock", "~> 3.26"

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
  gem "bundler-audit", require: false
  gem "simplecov", ">= 1.3.3", require: false
end
