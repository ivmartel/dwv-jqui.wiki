Welcome to the dwv-jqui wiki!

For now the wiki is used to store unordered notes...

## Build
The project is set to build to the trunk folder on the gh-pages branch.

### :construction: Prepare
1. checkout the `master` branch
1. update the version number in `package.json` and `service-worker.js`
1. commit and push `master`

### :rocket: Create build and publish
1. create the github release (this will create the stable build on the `gh-pages` branch)
1. checkout the `gh-pages` branch
1. zip the the `demo/stable` folder and add it to the release assets

### :construction: Post steps
1. checkout the `master` branch
1. update the version number in `package.json` and `service-worker.js`
1. commit and push `master`