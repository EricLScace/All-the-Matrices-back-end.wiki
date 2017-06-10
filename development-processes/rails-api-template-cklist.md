# Rails API template set-up checklist

This template follows the standard project structure in Rails 4.

## Start:
- [x] Download [this template](https://github.com/EricLScace/archive/master.zip).
- [x] Unzip and rename the template directory.
- [x] Empty `README.md` and fill with your own content.
- [x] Move into the new project and `git init`.
- [x] Install dependencies with `bundle install`.
- [x] Rename your app module in `config/application.rb` (change `RailsApiTemplate` in line beginning `Module`).
- [x] Rename your project database in `config/database.yml` (change '`rails-api-template`' in first line).

## Key generation:
- [x] Create a `.env` for sensitive settings (`touch .env`)
- [x] Generate new development secret (`bundle exec rake secret`)
- [x] Store it in `.env` with keys `SECRET_KEY_BASE_DEVELOPMENT={key}`
- [x] Generate new test secret (`bundle exec rake secret`)
- [x] Store it in `.env` with keys `SECRET_KEY_BASE_TEST={key}`
- [x] Verify the `.env` file is listed in `.gitignore` as one not to include in the repo

## Database initialization

- [x] Setup your database with `bin/rake db:nuke_pave` or `bundle exec rake db:nuke_pave`.
- [x] Verify database name is not `rails-api-template_…`, but rather has the correct project name. If not
  - [ ] Drop the existing databases: `bin/rake db:drop`
  - [ ] Verify the renaming steps in the `Start` section above were done correctly, and repeat the database setup above
- [ ] Database migrations etc must also be run on heroku with `heroku run rake db:migrate`

-----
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
