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
- [ ] Follow the [Heroku checklist](heroku-cklist) to set up the Heroku production hosting location.

## Create & seed tables
- [ ] Edit the db/seed.rb file to import seed data into the tables.
- [ ] `psql` checks:
  * SHOW TABLES; lists the tables.
  * TABLE _table-name_ lists the content of the table.

- [ ] Create a simple front-end with HTML and CSS based (loosely) on your wireframes.


- [ ] Then build the models and migrations to represent this data.
- [ ] Test your models using the Rails console
- [ ] Test your API endpoints using `curl`. You may also write automated tests in `RSpec` if you choose.
- [ ] Before working on the front-end application, ensure all back-end endpoints work as expected.
- [ ] Test, commit, and deploy often! Test, commit, deploy! Test your deployments!
- [ ] When main features are finished, begin working on stretch goals and icebox features.
- [ ] Finish your documentation. Make it high-quality.
