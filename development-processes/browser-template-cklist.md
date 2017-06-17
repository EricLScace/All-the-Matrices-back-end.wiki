# Browser template set-up checklist

## Start
- [x] Download the zipped template. _link?_
- [x] Unzip and rename the directory.

## GitHub repo set-up
- [x] Move into the new project and `git init`
- [x] In my GitHub account, create a new repo for the front-end code. Do **_not_** check the boxes to add a ReadMe, License, or `.gitignore`.
- [x] `git remote add origin https://github.com/{gitHubUserName}/{repoName}.git`
- [x] `git add .` to add all the files (except those listed in `.gitignore` to the first commit.
- [x] `git push -u origin master`

## Configuration
- [x] Install dependencies with `npm install`
- [x] Empty the README file.
- [ ] Update the license files as appropriate.
- [x] In `assets\scripts\config.js` set `config.apiOrigins.production` (and `config.apiOrigins.development` if it differs from the default).
- [x] Set `apiOrigins`. Rely on `config.apiOrigin` as the base for API URLs.

## Initial test of deployment processes
- [x] Follow instructions below to deploy locally with `grunt server`. A lorem ipsum page should appear in the browser.
- [x] Follow instructions below to push to GitHub's server. A lorem ipsum page should appear in the browser.

-----
## File structure

### ReadMe
- [x] Point to the deployed browser client.
- [x] Point to the wiki (in this or a different repo) and issues lists, if not local.

### Javascript
- [x] The "manifest" or entry-point is
[`assets/scripts/index.js`](assets/scripts/index.js). _Note:_ In general, only application initialization goes in this file. It's normal for developers to start putting all code in this file, but encourage them to break out different responsibilities and use the `require` syntax put references where they're needed.
- [x] JavaScript files in [`assets/scripts`](assets/scripts)

### Styles
- [x] Styles go in [`assets/styles`](assets/styles). Load them from [`assets/styles/index.scss`](assets/styles/index.scss).

### Forms
- [ ] Use [getFormFields](forms.md) to retrieve form data to send to an API.

-----
## Rough development sequence
- [x] Establish styles in `assets/styles`:
  - [x] `colors.scss`
  - [x] `typography.scss`
  - [x] `composition.scss` to aggregate color & typography for each style appliqué.
  - [x] Add @import statements to `index.scss`:
  ```
  @import './colors';
  @import './typography';
  @import './composition';
  ```
  _Warning:_ Breakpoint mixins have to occur last in the constructed CSS file.
- [ ] HTML page: add necessary HTML elements.
  - [ ] Start with `/index.html`
- [ ] Add event to the `assets/scripts/index.js` file. _Note:_ In this template `/index.js` uses `require` to grab `assets/scripts/index.js` and `assets/styles/index.scss`. In general, use `require('./example')` to ensure the file is bundled during deployment. Use `const example = require('./example')` to both bundle the file and access its methods/classes.
- [ ] Add callback to `event.js`
- [ ] Make API call from `api.js`
- [ ] Add API response callbacks in `ui.js`

-----
## Test deployment

- [ ] `grunt nag` or just `grunt`: runs code quality analysis tools on your code and complains.
- [ ] `grunt reformat`: reformats all your code in a standard style.
- [x] `grunt <server|serve|s>`: generates bundles, watches, and live reloads — typically viewable in the browser at `http://localhost:7165/`.
- [ ] `grunt test`: runs any automated tests, depends on `grunt build`.
- [ ] `grunt build`: place bundled styles and scripts where `index.html` can find them.

----
## Production deployment
To deploy a browser-template based SPA:
- [x] Merge & push to GitHub master to bring it up to date.
- [x] Run `grunt deploy`.
- [x] Open browser page to `<your-username>.github.io/<repository-name>`. _Note:_ It can take 15 minutes for GitHub to deploy the page.

_References:_ [GitHub pages deployment guide]( https://git.generalassemb.ly/ga-wdi-boston/gh-pages-deployment-guide)
