# Dev process

## Preparation
- [x] After receiving the project prompt, decide what kind of app to make.
- [x] Begin sketching some rough wireframes for how the front end will look and act.
- [x] Define data the front-end will need from the back-end, and how that data will be used.
- [x] Create an ERD.
- [x] After you have an ERD, check with a consultant to ensure your data model is appropriate for your goals.

## Git set-up
- [x] Create two repos that your project will use: back-end and front-end.
- [x] Clone both on your laptop into separate directories.
- [x] Clone one of the two Git repo wikis on your laptop in a 3rd directory.

## Back-end set-up
- [x] Follow the [Rails API template checklist](rails-api-template-cklist) to set up the back end template.
- [x] Follow the [Heroku checklist](heroku-cklist) to set up the Heroku production hosting location.

## Create & seed tables via migration
- [x] Then build the models and migrations to represent this data.
- [x] Verify in each table:
  - [x] `belongs_to :author` in migration has a corresponding `has_many :books` in the model file.
  - [x] Does `dependent :destroy` need to be included in the model with the `has_many`?
  - [x] Useful validations to consider in the model file:
    - [x] `validates :{column_name}, uniqueness: true` prevents duplicate entries for that column
- [x] Edit the db/seed.rb file to import seed data into the tables.
  - [x] Use `!` operator to ensure only validated seed data gets into the table; e.g., `Name.create!()`
  - [x] Use `.find_or_create_by!` method to prevent duplicating rows in a table; e.g., `Name.find_or_create_by({some parameters})`
  - [x] Useful indirect reference syntax: ` OpticalSize.find(typeface.optical_size_id).points`
- [x] Test your models using `bin/rails dbconsole`
  - [x] `psql` useful checking commands:
    * `\dt` lists the tables.
    * `TABLE table-name` lists the content of the table.
- [x] Test & develop & re-test your API endpoints using `curl`. You may also write automated tests in `RSpec` if you choose.

## Front-end set-up
- [x] Before working on the front-end application, ensure all back-end endpoints work as expected.
- [x] Follow the [browser template checklist](browser-template-cklist).

## Repo management

### Initial setup
- [ ] In each repo (e.g., front- and back-end), create a `development` branch in addition to the `master` (default). All new feature development will be done as branches off `development`. `Master` preserves the current production release.
- [ ] For team development, configure `settings/branches` on both `development` and `master` to protect these branches, as follows (requires administrator privileges on the repo):
  - [ ] Check `Protect this branch.`
  - [ ] Check `Require pull request before merging.`
  - [ ] Check `Dismiss stale pull request approvals when new commits are pushed.`
  - [ ] Check `Require status checks to pass before merging.`
  - [ ] Check `Require branches to be up to date before merging.`
  - [ ] Check `Include administrators.`

### Starting work on new feature
- [ ] `git checkout development`
- [ ] Bring your local copy of development up to date: `git pull origin development`
- [ ] Create the new feature branch: `git checkout -b nw-feature-name`

### Start of work session (at least daily)
Bring your local version of `development` current, and rebase your `new-feature-name` branch on the current state of  `development`, as follows:
- [ ] `git checkout development`
- [ ] `git pull --rebase development`
- [ ] `git checkout new-feature-name`
- [ ] `git rebase development`
If there are conflicts, work through each one with the team to resolve them; see the following section. Commit each resolution. Repeat above steps.
- [ ] Use commits and `git push origin feature-name` to back-up incremental work to the repo, especially before taking breaks.

### Integrating completed feature branch
- [ ] Push the feature branch into the GitHub repo: `git push origin new-feature-name`
- [ ] Create a pull request to the `development` branch on the GitHub repo.
- [ ] Review the pull request as a team:
- [ ] Are the contents approved (design & code review)?
    - [ ] Can it be merged automatically? If conflicts are identified, the `git merge` process will suspend with a conflict error message. Resolve as follows:
    - [ ] `git status` will list the files in conflict. Discuss resolution with team members.
    - [ ] The developer of the feature branch  implements the resolutions. Use `git add` (or `git rm`) to re-stage (or remove) each file with its resolution.
    - [ ] `git rebase --continue` to resume the rebase processr… or abort the rebase and rollback as if it was never attempted with `git rebase --abort`. _N.b.:_ Personal perspective: It seems more sensible to abort the rebase into `development`, have the developer rebase her local `development` and resolve the conflicts locally, and then push to the repo and issue a new pull request.

### Integrating into production
When next version of app is ready to deploy:
- [ ] `git checkout master`
- [ ] `git merger development`
- [ ] `git push origin master`
- [ ] For back end, follow the [heroku deployment steps](heroku-cklist).
- [ ] For front end, follow the [browser template deployment steps](browser-template-cklist).

## After minimum requirements met
- [x] Test, commit, and deploy often! Test, commit, deploy! Test your deployments!
- [ ] When main features are finished, begin working on stretch goals and icebox features.
- [ ] Finish your documentation. Make it high-quality.
