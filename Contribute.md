# Contribute

## Install and launch the project locally
1. Pull the project
```sh
git pull git@github.com:gbentaieb/open-player.git
```

**Note**: Make sure you have the correct rigths and that your SSH settings are up to date, both locally and on your github profile

2. Open the project and start the demo
```sh
cd open-player
yarn run start
```

## Dev Guidelines
1. Make sure you follow the linters rules. You will not be able to push and merge your changes if you do not pass the linters tests
2. Use conventional commits
3. Do not forget the unit tests ! 😄
4. Once you are satisfied with your changes, push them on a separate branch (not master) and create a pull request. Wait for feedback from the CI and the other reviewers.

## Usefull yarn commands
* `yarn start`: launch the demo.
* `yarn test`: launch the test in watch mode. Add `--no-watch` to launch all the tests. You can also add `-u` to update the snapshots
* `yarn lint`: lint the code
* `yarn version`: publish a new version of the code. This will:
  - Create a new commit with that updates the package version and add a new build of the project
  - Push this new commit on github
  - Push the new version on npm
  - Push the new version of the demo online