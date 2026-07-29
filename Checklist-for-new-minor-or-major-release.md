## Core

### Pre tag/release tasks which can be done at any time
* make sure all deprecated code is removed from the `*.next` or `*.x` branch

### Tasks before tagging a new minor version

* Bump up the split package dependencies to the new minor or major version.
  ```vim
  Ack '5\.4\.\*@dev' src/
  cdo s/5.4.*@dev/5.4.*@dev/ | update
  ```
* Update deps and branch aliases in composer.json of split packages.

### Tasks before tagging a new major version
* Update the CakePHP version where required. For e.g. URLs to the manual in docblocks and bake templates.

### Additional tasks after new minor/major version is tagged 

* Merge `*.next` into `*.x` and tag new release for the app skeleton.
* Merge `*.next` into `*.x` for the [docs](https://github.com/cakephp/docs/)
* Update `.vitepress/config.js` in cakephp/docs and update `fullversion`, `base`, `hostname` and `versionBanner.message` to not reference the `.next` branch name. [Example](https://github.com/cakephp/docs/commit/21f3e608ea7c4ec4303913b26b72d2d53b3cd307)
* Make required changes to [cakephp-api-docs](https://github.com/cakephp/cakephp-api-docs) to deploy API docs for new version. [Example](https://github.com/cakephp/cakephp-api-docs/commit/92046e2697f388ec55d7bb765061b8c22af1d99b)
* Check the version for CakePHP package dependencies for the plugins and tag new releases.
* Update [cakephp.org](https://github.com/cakephp/cakephp.org/blob/master/config/site.php) to display the new version.
* Update release & support info on [CakePHP's page on endoflife.date](https://endoflife.date/cakephp)

### Wiki tasks after a new minor/major version is tagged

* Create the `X.Y Roadmap` page for the *next* minor.
* Move the released `X.Y Roadmap` link from "Next Releases" to "Previous Releases" on [[Home]], and add it to [[Archived Roadmaps]].
* Point the "next minor" entry in `_Sidebar.md` at the new roadmap page.
* Update the version map and supported-versions tables on [[Home]].

### Security Fixes

When a security fix is done, we typically backport to the last 2 minors of a branch. For example, if 5.3 is the current branch, fixes would be backported to 5.2 and 5.1. To backport a fix you'll need to:

1. Create a branch for the *last tag* in the release series. You can see the list of tags with `git tag | grep 5.1` and create a branch with `git checkout -b 5.1.x  refs/tags/5.1.6`
2. Find the sha(s) of the fix and cherrypick them onto the release branch.
3. Run the regular release tooling `make release VERSION=5.1.7 APP_VERSION='5.1.*'`. 
4. This will make a `5.1.x` branch in each split package. You should clean those branches up afterwards with `make clean-component-branch-5.1.x`

## Plugins (Bake, Auth, DebugKit etc.)

### Minor release

First make sure, that the latest bugfix release contains all the commits, which are present in the current `*.x` branch.
E.g. https://github.com/cakephp/bake/compare/3.3.1...3.x

If there are commits not yet released as a bugfix, create a bugfix release first.

Otherwise, merge `*.next` into `*.x` and tag a new release

### Major release

First make sure everything described in `Minor release` has been done.

--to be extended--