# Checklist: set up back-end Rails API template

[x] Download this template.
[x] Unzip and rename the template directory.
[x] Empty README.md and fill with your own content.
[x] Move into the new project and git init.
[x] Install dependencies with bundle install.=
[x] Create a .env for sensitive settings (touch .env).
[x] Generate new development and test secrets (bundle exec rake secret).
[x] Store them in .env with keys SECRET_KEY_BASE_<DEVELOPMENT|TEST>={key}
respectively.
[x] In order to make requests to your deployed API, you will need to set
SECRET_KEY_BASE in the environment of the production API (using heroku config:set or the Heroku dashboard).
[x] In order to make requests from your deployed client application, you will
need to set CLIENT_ORIGIN in the environment of the production API (e.g.
heroku config:set CLIENT_ORIGIN https://<github-username>.github.io).
[x] Setup your database with bin/rake db:nuke_pave or bundle exec rake db:nuke_pave.
[x] Run the API server with bin/rails server or bundle exec rails server.
