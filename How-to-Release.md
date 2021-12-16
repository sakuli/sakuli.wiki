This section contains docs regarding release processes for each part of Sakuli:

Please release every component, even if no changes have been applied so that all components have the same version at every time.

# Sakuli Core
## Overview
The main Sakuli repository on GitHub: https://github.com/sakuli/sakuli

### sakuli/sakuli
sakuli/sakuli is a so-called "monorepo", a single repository that contains multiple packages.

When releasing a new version of Sakuli, several new packages will be published:

- https://www.npmjs.com/package/@sakuli/cli
- https://www.npmjs.com/package/@sakuli/commons
- https://www.npmjs.com/package/@sakuli/core
- https://www.npmjs.com/package/@sakuli/legacy
- https://www.npmjs.com/package/@sakuli/rollup-hooks
- https://www.npmjs.com/package/@sakuli/legacy-types (From v2.3.0)

### Release

1. Every release process starts off the latest develop branch.
1. Run scripts/release.sh script.
1. Follow its instructions.
1. Verify branch build.
1. On success, push tag (as described by release script).
1. Once released, merge the release branch to both develop and master and push changes.

# Forwarder
Forwarders are located in a monorepo at: https://github.com/sakuli/sakuli-enterprise-forwarder 

## Release
1. Every release process starts off the latest develop branch.
1. Run scripts/release.sh script.
1. Follow its instructions.
1. Verify branch build.
1. On success, push tag (as described by release script).
1. Once released, merge the release branch to both develop and master and push changes.

# Sakuli-OCR
Sakuli OCR is a separated repo that can be found under : https://github.com/sakuli/sakuli-ocr

## Release
1. Every release process starts off the latest develop branch.
1. Run scripts/release.sh script.
1. Follow its instructions.
1. Verify branch build.
1. On success, push tag (as described by release script).
1. Once released, merge the release branch to both develop and master and push changes.

# Docker Images

## sakuli-docker
Our Docker image is located at: https://github.com/sakuli/sakuli-docker

1. Every release process starts with a release branch based on the latest develop branch.
```bash
# On develop branch:
git checkout -b release/X.X.X # X.X.X has to be replaced with the respective version number according to https://semver.org/
```
2. Add release information to CHANGELOG.md if not already done.
3. Push a new git tag.
```bash
git tag -a vX.X.X -m "Release X.X.X"
git push --tags
```
4. After publishing the new tag, merge the release branch into develop and master.

## sakuli-docker-remote-win-connection
Our remote connection Docker image is located at: https://github.com/sakuli/sakuli-docker-remote-win-connection
This imaged is based on https://github.com/sakuli/sakuli-docker. Therefore it is required to release the base docker container first.

1. Every release process starts with a release branch based on the latest develop branch:
```bash
# On develop branch:
git checkout -b release/X.X.X # X.X.X has to be replaced with the respective version number according to https://semver.org/
```
2. Add release information to CHANGELOG.md if not already done.
3. Push a new git tag.
```bash
git tag -a vX.X.X -m "Release X.X.X"
git push --tags
```
4. After publishing the new tag, merge the release branch into develop and master.

# OpenShift S2I Image
Our S2I image is located at: https://github.com/sakuli/sakuli-openshift-s2i

1. Every release process starts with a release branch based on the latest develop branch:
```bash
# On develop branch:
git checkout -b release/X.X.X # X.X.X has to be replaced with the respective version number according to https://semver.org/
```
2. Add release information to CHANGELOG.md if not already done.
3. Commit and push the changes:
```bash
git commit -am "Release X.X.X"
git push
```
4. Push a new git tag.
```bash
git tag -a vX.X.X -m "Release X.X.X"
git push --tags
```
5. After publishing the new tag, merge the release branch into develop and master.

