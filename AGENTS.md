# Repository guidance

## Project layout

- The marketplace is a static site: `index.html` and `script.js` provide the
  listing, `detail.html` and `detail.js` provide details, and `style.css` is
  shared. Supporting PowerShell scripts are in `src/`.
- `.github/workflows/get-action-data.yml` collects action and reusable workflow
  data and uploads `actions-data.json` and `actions-data-url.txt` to `gh-pages`.
  The site reads the pointer file to find the JSON data.
- `.github/workflows/sync-to-gh-pages.yml` copies site assets from `main` to
  `gh-pages`. `.github/workflows/jekyll-gh-pages.yml` deploys that branch after
  a successful sync or a manual dispatch. Pages must use GitHub Actions as its
  deployment source. Do not assume a data upload alone triggers deployment.

## Changes and validation

- Follow the existing JavaScript, CSS, and PowerShell patterns. Discuss larger
  contributions in an issue first, as requested in `README.md`.
- When adding a static page or script, update the sync workflow's path filters,
  copy commands, and relevant cache-busting and deployment metadata handling.
  Keep CSS and JavaScript URL version parameters compatible with the sync
  workflow. See `copilot-instructions.md` for the existing detailed example.
- For UI changes, serve the site over HTTP and test with representative action
  data, including navigation, search, error states, and relevant viewport sizes.
  `.github/workflows/visual-test.yml` contains a sample data fixture and browser
  checks; its PR path filters do not cover every site file.
- For data collection or deployment changes, check the relevant workflow and
  the consumer's JSON and pointer handling together. Avoid using real tokens or
  production data in fixtures or committed files.
