# Merge & deploy checklist

## On-going merges into master
- [x] `git merge {branch}`
- [x] `git push origin master`

## Deploy back-end changes into production
- [x] `git push heroku master`
- [x] Database migrations etc must also be run on heroku with `heroku run rake db:migrate`
- [x] Database seed: `heroku run rake db:seed`
- [ ] `heroku restart` to restart Heroku.
- [ ] `heroku open` to open the app. If no root route has been defined, you should see a browser window message `The page you were looking for doesn't exist.`
