## Getting Started

_Prior to getting started with building the app, I set up RVM to use Ruby 2.4.0, and after creating the app I changed the gemset to "global"._

    rvm 2.4.0
    rvm use gemset global

## Initial Rails Setup

I prefer to use Postgres for apps as opposed to sqlite3. In order to use Postgres, it must already be installed and configured on your development box. There is plenty of great documentation that exists on how to do this.

The Postgres gem will need to be installed.  Add

    gem 'pg'

to the Gemfile and then

    bundle install

Set up a new app with

    rails new recipe-box --database=postgresql

Make any necessary updates to the "config/database.yml" file.  After that, generate the Recipe scaffold with

    rails g scaffold Recipe title:string ingredients:text directions:text

At this point, I like to initialize git and do the first commit since it's pretty much a blank slate at this point.  I'll also create a new branch ("version1") for building the apps' first feature set.

    git init
    git add .
    git commit -m "Initial Commit"
    git remote add origin https://github.com/"USER"/"REPO".git
    git push origin master
    git checkout -b "version1"

1