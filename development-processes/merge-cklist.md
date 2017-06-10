# Merge & deploy checklist

## On-going merges into master
- [ ] `git merge {branch}`
- [ ] `git push origin master`

## Deploy back-end changes into production
- [ ] `git push heroku master`
- [ ] Database migrations etc must also be run on heroku with `heroku run rake db:migrate`
