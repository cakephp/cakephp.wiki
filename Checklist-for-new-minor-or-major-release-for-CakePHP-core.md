### Tasks before tagging a new minor version
* Bump up the split package dependencies to the new minor or major version.
* Update deps and branch aliases in composer.json of split packages.

### Tasks before tagging a new major version
* Update the CakePHP version where required. For e.g. URLs to the manual in docblocks and bake templates.

### Additional tasks after new minor/major version is tagged 

* Merge `*.next` into `*.x` and tag new release for the app skeleton
* Merge `*.next` into `*.x` for the [docs](https://github.com/cakephp/docs/)
* Update `config/conf.py` in cakephp/docs and update version references and `is_prerelease` option.
* Make required changes to [cakephp-api-docs](https://github.com/cakephp/cakephp-api-docs) to deploy API docs for new version
* Check the version for CakePHP package dependencies for the plugins and tag new releases.
* Update [cakephp.org](https://github.com/cakephp/cakephp.org/blob/master/config/site.php) to display the new version.
* Update release & support info on [CakePHP's page on endoflife.date](https://endoflife.date/cakephp)
