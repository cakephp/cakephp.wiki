## Core

### Pre tag/release tasks which can be done at any time
* make sure all deprecated code is removed from the `*.next` or `*.x` branch

### Tasks before tagging a new minor version

* Bump up the split package dependencies to the new minor or major version.
  ```vim
  Ack '5\.3\.*' src/
  cdo s/5.3.*@dev/5.4.*@dev/ | update
  ```
* Update deps and branch aliases in composer.json of split packages.

### Tasks before tagging a new major version
* Update the CakePHP version where required. For e.g. URLs to the manual in docblocks and bake templates.

### Additional tasks after new minor/major version is tagged 

* Merge `*.next` into `*.x` and tag new release for the app skeleton.
* Merge `*.next` into `*.x` for the [docs](https://github.com/cakephp/docs/)
* Update `config/conf.py` in cakephp/docs and update version references and `is_prerelease` option. [Example](https://github.com/cakephp/docs/commit/74c028755b115dc9d00d32223dc1c1bee1f2d2a2)
* Make required changes to [cakephp-api-docs](https://github.com/cakephp/cakephp-api-docs) to deploy API docs for new version. [Example](https://github.com/cakephp/cakephp-api-docs/commit/92046e2697f388ec55d7bb765061b8c22af1d99b)
* Check the version for CakePHP package dependencies for the plugins and tag new releases.
* Update [cakephp.org](https://github.com/cakephp/cakephp.org/blob/master/config/site.php) to display the new version.
* Update release & support info on [CakePHP's page on endoflife.date](https://endoflife.date/cakephp)

## Plugins (Bake, Auth, DebugKit etc.)

### Minor release

First make sure, that the latest bugfix release contains all the commits, which are present in the current `*.x` branch.
E.g. https://github.com/cakephp/bake/compare/3.3.1...3.x

If there are commits not yet released as a bugfix, create a bugfix release first.

Otherwise, merge `*.next` into `*.x` and tag a new release

### Major release

First make sure everything described in `Minor release` has been done.

--to be extended--