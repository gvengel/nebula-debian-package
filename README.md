# nebula-debian-package

## Updating the package

* Get the latest upstream version from the [nebula GitHub repository](https://github.com/slackhq/nebula/releases).
* Update `VERSION` in `Makefile`.
* Update the package version in `debian/changelog` using `dch -i`.
* Commit the changes and push to GitHub.
* Create a pull request to review the diffs and make sure the package builds.
* Merge and then tag the commit to trigger a release build. Tag must match the full Debian package version, prefixed with `v` (for example, `v1.9.7-1`).