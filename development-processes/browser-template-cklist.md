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
- [ ] In `assets\scripts\config.js` set `config.apiOrigins.production` (and `config.apiOrigins.development` if it differs from the default).
- [ ] Set `apiOrigins`. Rely on `config.apiOrigin` as the base for API URLs.

## Initial test of deployment processes
- [ ] Follow instructions below to deploy locally with `grunt server`. A lorem ipsum page should appear in the browser.
- [ ] Follow instructions below to push to GitHub's server. A lorem ipsum page should appear in the browser.

-----
## File structure

### Javascript
- [ ] The "manifest" or entry-point is
[`assets/scripts/index.js`](assets/scripts/index.js). _Note:_ In general, only application initialization goes in this file. It's normal for developers to start putting all code in this file, but encourage them to break out different responsibilities and use the `require` syntax put references where they're needed.
- [ ] JavaScript files in [`assets/scripts`](assets/scripts)

### Styles
- [ ] Styles go in [`assets/styles`](assets/styles). Load them from [`assets/styles/index.scss`](assets/styles/index.scss).

### Forms
- [ ] Use [getFormFields](forms.md) to retrieve form data to send to an API.

-----
## Rough development sequence
- [ ] HTML page: add necessary HTML elements.
- [ ] Add event to the `index.js` file.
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
