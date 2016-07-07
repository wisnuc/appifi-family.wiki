# Projects

There are 5 projects:

## appifi-bootstrap-update

This project has `master` and `release` branches, defaults to `release` branch.

This is a single file project

appifi-bootstrap-update.js is the source file.

appifi-bootstrap-update.packed.js is the packed version.

**appifi-bootstrap-update.packed.js in release branch is deployed.**

In the source file, remote url is set to

**https://raw.githubusercontent.com/wisnuc/appifi-bootstrap/release/appifi-bootstrap.js.sha1**

That is, the `appifi-bootstrap.js.sha1` in `release` branch of `appifi-bootstrap` is used for auto-updating `appifi-bootstrap`.

## appifi-bootstrap

This project has `master`, `staging` and `release` branches, defaults to `release`.

In `src/worker.js`, release url is set to

**https://api.github.com/repos/wisnuc/appifi-release/releases**

The default branch (master) of `appifi-release` project is used for appifi deployment.

## appifi

source project, defaults to `master`. When running `prepare.sh` script, this branch is merged to `appifi-release` project

Before preparing a new release, appifi should be shrinkwrapped. It is recommended to delete the whole node_modules folder and re-install everything.

Don't forget to include dev modules

`npm shrinkwrap --dev`

## appifi-release

deploy project, only `master` branch. appifi source is merged into this project, and published via github release.

## appifi-recipes

Not related to other projects in terms of deployment.