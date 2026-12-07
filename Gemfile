source "https://rubygems.org"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.4"
# Use sqlite3 as the database for Active Record
gem "sqlite3", ">= 2.1"
# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"
# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"
# No stimulus-rails gem: Stimulus is served from npm (@hotwired/stimulus) via Vite

# Rails internationalization (I18n) locale data
gem "rails-i18n", "~> 8.1"

# Rodauth for authentication [https://github.com/janko/rodauth-rails]
gem "rodauth-rails"
# Enables Sequel to use Active Record's database connection
gem "sequel-activerecord_connection", "~> 2.0", require: false
# Used by Rodauth for password hashing
gem "bcrypt", "~> 3.1", require: false
# Used by Rodauth for rendering built-in view and email templates
gem "tilt", "~> 2.10", require: false


# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Use the database-backed adapters for Rails.cache, Active Job, and Action Cable
gem "solid_cache"
gem "solid_queue"
gem "solid_cable"

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Deploy this application anywhere as a Docker container [https://kamal-deploy.org]
gem "kamal", require: false

# Add HTTP asset caching/compression and X-Sendfile acceleration to Puma [https://github.com/basecamp/thruster/]
gem "thruster", require: false

gem "vite_rails" # https://github.com/ElMassimo/vite_ruby

# ViewComponent - A framework for creating reusable, testable & encapsulated view components
gem "view_component"

# Charting view helpers; the JS side is served from npm (chartkick / chart.js)
gem "chartkick", "~> 5.3"

# monitoring
gem "sentry-ruby"
gem "sentry-rails"

group :development, :test do
  # minitest 6.x (minitest/mock is extracted to minitest-mock gem)
  gem "minitest", "~> 6.0"

  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"

  # Audits gems for known security defects (use config/bundler-audit.yml to ignore issues)
  gem "bundler-audit", require: false

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem "brakeman", require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false

  # Minitest-specific cops for RuboCop [https://github.com/rubocop/rubocop-minitest]
  gem "rubocop-minitest", require: false
end

group :development do
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem "web-console"

  # Lookbook - UI development environment for ViewComponent
  gem "lookbook"
end

group :test do
  gem "shoulda-matchers"
  gem "minitest-matchers_vaccine"
  gem "minitest-mock"

  # System testing [https://guides.rubyonrails.org/testing.html#system-testing]
  # Ghost Form の JS 配線（転写・デバウンス・Turbo Stream の適用）は実ブラウザでしか
  # 検証できない。ドライバは Capybara が抽象化しているので、フレークが実害になったら
  # cuprite / playwright への差し替えは driven_by の 1 行で済む
  gem "capybara"
  gem "selenium-webdriver"
end
