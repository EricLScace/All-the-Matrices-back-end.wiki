# Rails API template set-up

- [X] Download [this template](https://github.com/EricLScace/archive/master.zip).
- [X] Unzip and rename the template directory.
- [X] Empty `README.md` and fill with your own content.
- [X] Move into the new project and `git init`.
- [X] Install dependencies with `bundle install`.

#### Key generation:
- [X] Create a `.env` for sensitive settings (`touch .env`).
- [X] Generate new development secret (`bundle exec rake secret`).
- [X] Store them in .env with keys `SECRET_KEY_BASE_<DEVELOPMENT|TEST>={key}` respectively.
- [X] Generate new development and test secrets (`bundle exec rake secret`).
- [X] Store them in .env with keys `SECRET_KEY_BASE_<DEVELOPMENT|TEST>={key}` respectively.

#### Heroku set-up:
- [X] - [X] In order to make requests to your deployed API, you will need to set
- [X] `SECRET_KEY_BASE` in the environment of the production API (using `heroku config:set` or the Heroku dashboard).
- [X] In order to make requests from your deployed client application, you will
- [X] need to set `CLIENT_ORIGIN` in the environment of the production API (e.g.
- [X] `heroku config:set CLIENT_ORIGIN https://<github-username>.github.io`).

#### Database init:
- [X] Setup your database with `bin/rake db:nuke_pave` or `bundle exec rake db:nuke_pave`.

#### Start local instance of server:
- [X] Run the API server with `bin/rails server` or `bundle exec rails server`.
