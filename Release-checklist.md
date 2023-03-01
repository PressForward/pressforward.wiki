* Version bumps:
  * pressforward.php `Version`
  * constants.php `PF_VERSION`
  * package.json `"version"`
* Determine and bump minimum WP version in `readme.txt`
* Changelog entry in `readme.txt`
* Make .pot: `wp i18n make-pot . languages/pressforward.pot`
* NPM build: `npm run build`
* Copy to svn `trunk` checkout
* `svn st` and check for deleted/new items
* `svn ci`
* Test `trunk` build from https://wordpress.org/plugins/pressforward/advanced/
* Bump `Stable tag` in readme.txt
* Sync this change to svn `trunk`
* `svn cp trunk tags/[tag]`
* `svn ci` to finish release