# Gemfile
# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

group :development do
  gem 'guard', '~> 2.16', require: false
  gem 'guard-bundler', github: 'scarver2/guard-bundler', branch: 'bundler-4', require: false
  gem 'guard-rspec', require: false
  gem 'guard-rubocop', '~> 1.5', require: false
  gem 'irb', '~> 1.14'
  gem 'pry', '~> 0.15', require: false
end

group :test do
  gem 'capybara', '~> 3.40', require: false
  gem 'fakefs', '~> 3.0', require: false
  # Rails 8.1.3.1 still passes JSON.parse options positionally; remove after Rails supports JSON 3 keywords.
  gem 'json', '< 3', require: false
  gem 'puma', '~> 7.2', '>= 7.2.5', require: false
  gem 'rspec', '~> 3.13', require: false
  gem 'simplecov', '~> 1.3', '>= 1.3.3', require: false
  gem 'sqlite3', '~> 2.9', require: false
end

group :development, :test do
  gem 'brakeman', require: false
  gem 'bundler-audit', require: false
  gem 'importmap-rails', '~> 2.2', require: false
  gem 'rake', '~> 13.0', require: false
  gem 'rubocop', '~> 1.81', require: false
  gem 'rubocop-performance', '~> 1.26', require: false
  gem 'rubocop-rake', '~> 0.6', require: false
  gem 'rubocop-rspec', require: false
end
