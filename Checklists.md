# Rails API template set-up

1. Download [this template](https://github.com/EricLScace/archive/master.zip).
1. Unzip and rename the template directory.
1. Empty `README.md` and fill with your own content.
1. Move into the new project and `git init`.
1. Install dependencies with `bundle install`.
1. Create a `.env` for sensitive settings (`touch .env`).
1. Generate new development and test secrets (`bundle exec rake secret`).
1. Store them in .env with keys `SECRET_KEY_BASE_<DEVELOPMENT|TEST>={key}` respectively.
1. In order to make requests to your deployed API, you will need to set
`SECRET_KEY_BASE` in the environment of the production API (using `heroku config:set` or the Heroku dashboard).
1. In order to make requests from your deployed client application, you will
need to set `CLIENT_ORIGIN` in the environment of the production API (e.g.
`heroku config:set CLIENT_ORIGIN https://<github-username>.github.io`).
1. Setup your database with `bin/rake db:nuke_pave` or `bundle exec rake db:nuke_pave`.
1. Run the API server with `bin/rails server` or `bundle exec rails server`.
