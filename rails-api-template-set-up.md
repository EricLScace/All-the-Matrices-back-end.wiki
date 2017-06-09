# Rails API template set-up

This template follows the standard project structure in Rails 4.

## Start:
- [x] Download [this template](https://github.com/EricLScace/archive/master.zip).
- [x] Unzip and rename the template directory.
- [x] Empty `README.md` and fill with your own content.
- [x] Move into the new project and `git init`.
- [x] Install dependencies with `bundle install`.

## Key generation:
- [x] Create a `.env` for sensitive settings (`touch .env`)
- [x] Generate new development secret (`bundle exec rake secret`)
- [x] Store it in `.env` with keys `SECRET_KEY_BASE_DEVELOPMENT={key}`
- [x] Generate new test secret (`bundle exec rake secret`)
- [x] Store it in `.env` with keys `SECRET_KEY_BASE_TEST={key}`
- [x] Verify the `.env` file is listed in `.gitignore` as one not to include in the repo
-----
## Heroku
### Set-up:
Reference: [Rails Heroku setup guide](https://git.generalassemb.ly/ga-wdi-boston/rails-heroku-setup-guide)

In order to make requests to your deployed API, use `heroku config:set` or the Heroku dashboard:
- [x] set `SECRET_KEY_BASE`

in the environment of the production API.

In order to make requests from your deployed client application,
- [x] set `CLIENT_ORIGIN`

in the environment of the production API (e.g.`heroku config:set CLIENT_ORIGIN https://<github-username>.github.io`).

### On-going merges
_Note:_ After each merge into master:
- [ ] push to my `origin master` repo and
- [ ] push to `heroku master`

-----
## Databases
### Initialization & migrations:
- [x] Setup your database with `bin/rake db:nuke_pave` or `bundle exec rake db:nuke_pave`
- [ ] Database migrations etc must also be run on heroku with `heroku run rake db:migrate`

### Reset Database without dropping
This is not a task developers should run often, but it is sometimes necessary.

**locally**

```sh
bin/rake db:migrate VERSION=0
bin/rake db:migrate db:seed db:examples
```

**heroku**

```sh
heroku run rake db:migrate VERSION=0
heroku run rake db:migrate db:seed db:examples
```
-----
## Start local instance of server:

- [x] Run the API server with `bin/rails server` or `bundle exec rails server`

-----
## Other template notes
* User authentication is built-in.
* Other tools:
  * `bin/rake routes` lists the endpoints available in your API.
  * `bin/rake test` runs automated tests.
  * `bin/rails console` opens a REPL that pre-loads the API.
  * `bin/rails db` opens your database client and loads the correct database.
  * `bin/rails server` starts the API.
  * `scripts/*.sh` run various `curl` commands to test the API. `curl` command scripts are stored in the `scripts` folder with names that correspond to API actions. Automated tests in RSpec may be added to test the APIs.
