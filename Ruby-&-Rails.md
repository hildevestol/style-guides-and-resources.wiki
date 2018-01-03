* [Bbatsov's ruby-style-guide](https://github.com/bbatsov/ruby-style-guide)
* [Bbatsov's rails-style-guide](https://github.com/bbatsov/rails-style-guide)
* [Awesome Ruby: Curated List of Ruby Libraries and Tools](http://awesome-ruby.com)

An awesome tool for checking if you are following the styleguides is [Bbatsov's rubocop gem](https://github.com/bbatsov/rubocop)

## Secret key
Generate a secret key
`$ bundle exec rake secret`

## Gems & bundle

I currently use [rbenv](https://github.com/sstephenson/rbenv) for managing my app’s Ruby environment

> Use rbenv to pick a Ruby version for your application and guarantee that your development environment matches production. Put rbenv to work with Bundler for painless Ruby upgrades and bulletproof deployments.

**Todo**
- [ ] Add install info
- [ ] Add other relevant info

### Update gem without updating dependencies

- `bundle update --source gem-name` https://stackoverflow.com/questions/11263150/update-just-one-gem-with-bundler

### Rbenv

* Install new ruby version: `$ rbenv install 2.0.0-p247`
* Check wich version is used: `$ rbenv local`
* Change local version: `$ rbenv local 2.0.0-p247`

When installing a new ruby version the bundler might not be installed. To fix just run `$ gem install bundle`

### Check for outdated gems
* `$ bundle outdated` - lists all outdated gems

### Check vulnerability of your gems
https://hakiri.io/facets
or as gem
https://github.com/hakirisec/hakiri_toolbelt

### Use local gem
http://stackoverflow.com/questions/4487948/how-can-i-specify-a-local-gem-in-my-gemfile

`gem "foo", :path => "/path/to/foo"`

### Create own gems
* New Gem with Bundler
  * `bundle gem your-name-for-gem`
  *  Do your thing with the gem
  * `gem build your-name-for-gem.gemspec` of `rake install`
  * [Railscast](http://railscasts.com/episodes/245-new-gem-with-bundler?view=asciicast)
  * `rake release` to release (tag and push) gem
* Command Line Ryby Gem
  * Follow this: http://robdodson.me/how-to-write-a-command-line-ruby-gem/ 
  * Using rbenv I had to run rbenv rehash to make the command work
* Reference local gem in Gemfile: `gem "foo", :path => "/path/to/foo"` [Credit](http://stackoverflow.com/questions/4487948/how-can-i-specify-a-local-gem-in-my-gemfile)


### Some nifty gems :smile: 

#### lol_dba
lol_dba is a small package of rake tasks that scan your application models and displays a list of columns that probably should be indexed. Also, it can generate .sql migration scripts. http://plentz.github.com/lol_dba/


## Database

### Views
  * https://rietta.com/blog/2013/11/28/rails-and-sql-views-for-a-report/
  * http://www.sitepoint.com/speed-up-with-materialized-views-on-postgresql-and-rails/

### Rspec
http://stackoverflow.com/questions/17150529/why-am-i-asked-to-run-rake-dbmigrate-rails-env-test

## Rails console tips

* https://pragmaticstudio.com/blog/2014/3/11/console-shortcuts-tips-tricks 

## Problems with gems and El Capitan

**libv8**

gem install libv8 -v '3.16.14.3' -- --with-system-v8
http://ask.programmershare.com/115_23553781/
Hvis det er relatert til therubyracer, så uninstall libv8, install therubyracer, intall libv8 with-system-8

**Eventmachine**

Error for eventmachine
gem install eventmachine -- --with-cppflags="-I/usr/local/opt/openssl/include"
http://qiita.com/nownabe/items/c62574b63fd55ee31ed6

**pg 0.18.4**

http://stackoverflow.com/questions/33337343/gem-install-pg-not-working-on-mac-el-capitan
`sudo su` and `env ARCHFLAGS="-arch x86_64" gem install pg -v '0.18.4'`