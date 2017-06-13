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
  - [ ] Does `dependent :destroy` need to be included in the model with the `has_many`?
  - [x Useful validations to consider in the model file:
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
- [ ] Follow the [browser template checklist](browser-template-cklist).

- [x] Test, commit, and deploy often! Test, commit, deploy! Test your deployments!
- [ ] When main features are finished, begin working on stretch goals and icebox features.
- [ ] Finish your documentation. Make it high-quality.
