### Setup

1. Ask to be invited to the `staging-substantial` team of ECEN
2. Download and install the [heroku CLI tools](https://devcenter.heroku.com/articles/heroku-command-line)
3. `heroku login`
4. `git remote add heroku-staging https://git.heroku.com/decidim-seattle-staging.git`

### Deploying staging

`git push heroku-staging main`

If you need to run migrations, follow up with:

`heroku run bin/rails db:migrate`

If the site doesn't come back up, check out `heroku logs`. If it says it took took long to start
it probably needs a restart with `heroku restart`. (There's a 240mb pdf generator binary in
decidim-initiatives that makes the first boot take forever.)

### Viewing logs

`heroku logs`

### Running migrations

`heroku run bin/rails db:migrate`

### Heroku documentation

https://devcenter.heroku.com/articles/git