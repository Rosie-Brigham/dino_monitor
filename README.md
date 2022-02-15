# README
This application is design to collate and store photographic submissions to the [Dinosaur Monitor project](https://cpdinosaurs.org/projects/dinosaur-monitor). It is a ruby on rails based application built with a react front end and allows for the easy upload, storage and sorting of submissions to citizen heritage science projects.

Hosting is reccomended on either AWS or heroku

# Installation
To install this application locally, clone/fork the code onto your machine as usual and install the relevant libraries using `bundle install`.

You will need to have the relevant versions of [rails](https://guides.rubyonrails.org/v5.0/getting_started.html) and [ruby](https://rvm.io/) installed. Some missing packages can be easily installed using [homebrew](https://brew.sh/)

## Database Setup
This application runs on a [postgres](https://postgresapp.com/) database, we reccomend the Postgres.app for easy database management (once it's up, it runs quietly in the background)
Follow instructions [here](https://medium.com/@noordean/setting-up-postgresql-with-rails-application-357fe5e9c28) to setup the database, ignoring step 3 as 'pg' is already within the Gemfile.

To create sites within the database, edit the [seeds](https://github.com/monumentalconservation/monument_server/blob/master/db/seeds.rb) file, inserting approriate information about your case study sites. To run the seed file run `$ rake db:seed` from the terminal.

## Environment setup

Create a .env file for storing local environmental variables, copy this from the .exampleenv file withing the base directory. *Ensure this is included in the '.gitignore' file before committing on git*.


A Twitter API account is required to retrieve images from twitter, a S3 account for image storage on AWS and a google account for metrics and email services.

Fill your credentials for the above in the .env file accordingly.

# Running Locally
## Run React fonrend:
`$  sh -c rm -rf public/packs/* || true && bundle exec rake react_on_rails:locale && bin/webpack-dev-server`

OR

`$ sh -c 'rm -rf public/packs/* || true && bundle exec rake react_on_rails:locale && bin/webpack -w'`

## Run server:

bs rails s

## Download backup and restore DB:
heroku pg:backups:capture --app monument-monitor
heroku pg:backups:download --app monument-monitor
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U roo -d dino_monitor_development latest.dump

Create dump file
PGPASSWORD=mypassword pg_dump -Fc --no-acl --no-owner -h localhost -U roo dino_monitor_production > ms_prod.dump
