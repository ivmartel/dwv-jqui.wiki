Welcome to the dwv-jqui wiki!

For now the wiki is used to store unordered notes...

## Build
These are the steps needed to create a release.

### :construction: Prepare
1. checkout the `master` branch
1. update the version number in `package.json`, `service-worker.js` and `src/applauncher.js`
1. commit and push `master`

### :rocket: Create build and publish
1. create the github release (this will create the stable build on the `gh-pages` branch)
1. checkout the `gh-pages` branch
1. zip the the `demo/stable` folder and add it to the release assets

### :construction: Post steps
1. checkout the `master` branch
1. update the version number in `package.json`, `service-worker.js` and `src/applauncher.js`
1. commit and push `master`