
Steps to have a new version of your plugin released:
1. Create a PR to have your changes rebased onto develop
2. If approved; rebase onto develop
3. Use `gulp bump-version` to change the version (patch, according to semver). _Please note; if you need a minor or major release bump you should change version by hand (for now)_
4. Create a changelog; `gulp changelog`
5. Create a build;
```
gulp build
gulp build:min
gulp build:dist
```
6. Commit this on develop with comment `Bump version to vx.x.x` .. Do not push the commit immediately.
7. Tag the commit with the version (eg. `vx.x.x`)
8. Push to develop (with tags!)
9. Publish new version on NPM; `npm publish`

You're all set!