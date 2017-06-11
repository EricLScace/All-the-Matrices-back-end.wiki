# Heroku
Reference: [Rails Heroku setup guide](https://git.generalassemb.ly/ga-wdi-boston/rails-heroku-setup-guide)
## Set-up
- [x] [Create a Heroku account](https://www.heroku.com/)
- [x] Install Heroku command line tools: `brew install heroku`
- [x] Log in: `heroku login`. Credentials can be saved on the keychain.
- [x] Set Heroku's environmental variables:
  - [x] create 2 secrets with `bundle exec rake secret`
  - [x] `heroku config:set SECRET_KEY_BASE=$(rake secret)`
  - [x] `heroku config:set SECRET_TOKEN=$(rake secret)`
  - [x] `heroku config:set CLIENT_ORIGIN https://<github-username>.github.io`

## App set-up
- [x] `heroku create {appname}` creates a new empty app. If no `appname` is specified, an auto-generated name is created.
- [ ] `git remote -v` Verify your remote repos; you should see a fetch and push entry for heroku.
- [ ] `git push heroku master` to load the current master from the repo
- [ ] `heroku run rake db:migrate` to set up the database. Helpful reversals:
  - [ ] `heroku run rake db:rollback` to back-up one migration.
  - [ ] `heroku run rake db:migrate VERSION=0` to undo all migrations & start over
- [ ] `heroku run rake db:seed` to seed database (if you've defined seed scripts).
- [ ] `heroku run rake db:examples` if there are examples to update.

The app is located at `https://appname.herokuapp.com`.
The Heroku repo is located at `https://git.heroku.com/{appname}.git`.

## Verify result
- [ ] `heroku restart` to restart Heroku.
- [ ] `heroku open` to open the app. If no root route has been defined, you should see a browser window message `The page you were looking for doesn't exist.`

## Share the app
- [ ] Open an issue [here](https://github.com/ga-wdi-boston/rails-heroku-setup-guide/issues/new). Include the deployed Heroku URL in the description.

## If one needs to start from fresh:
- [ ] `heroku apps` Lists all the apps in your account.
- [ ] `heroku apps:destroy {app-name}`
- [ ] `heroku create {app-name}`
- [ ] `git push heroku -u master`
