# README

This is a test_app to try and integrate bootstrap without esbuild, node, npm, or
yarn. It also serves as a testbed for trying out different bootstrap based
themes.

# Steps
1. New rails app w/o minitest: `rails new test_app -T --database=sqlite3`
1. Add rspec-rails gem to Gemfile.
1. Run `rails generate rspec:install`
1. Add `devcontainer` to repository using Ruby 3.4 bookworm container.
1. Add `dartsass-rails` and `bootstrap", "~> 5.3.3"` to Gemfile
1. Run `bundle install`
1. Run `bin/rails dartsass:install`
1. Update `config/importmap.rb` to add bootstrap components
   ```
   pin "bootstrap", to: "bootstrap.min.js", preload: true
   pin "@popperjs/core", to: "popper.js", preload: true
   ```
1. Update `app/javascript/application.js` to include:
   ```
   import "@popperjs/core"
   import "bootstrap"
   ```
1. Add the `app/assets/stylesheets/application.scss` file and add the following:
   ```
   // Custom bootstrap variables must be set or imported *before* bootstrap.
   @import "bootstrap";
   ```
1. Generate a home controller with pages for trying out bootstrap and theme.
   code.
   ```
   rails g controller index products services
   ```
1. Update routes to set default page to the `home/index` page.

# References
* [Blog Post: How to use Bootstrap w/ Rails 8.0](https://medium.com/@xnjiang/how-to-use-bootstrap-in-rails8-cd0d53f1c3bc)
