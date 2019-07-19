Contributions are welcome.  Please check out [CONTRIBUTING.md](https://github.com/marklogic-community/marklogic-unit-test/blob/master/CONTRIBUTING.md) for more details about how to contribute.

## Releasing

To do a release:

1. Increment the `version` property in `{PROJECT}/gradle.properties`
2. In `{PROJECT}/`, run `github_changelog_generator --token $your-github-token --future-release v1.0.0`
   - If running on Windows, you'll need to use different cache file paths, such as 
   `--cache-file C:\tmp\github-changelog-http-cache --cache-log C:\tmp\github-changelog-logger.log`. 
3. Commit the CHANGELOG.md
4. Push changes to GitHub
5. Do a PR to bring changes from the develop branch onto master
6. Follow the steps on [creating releases](https://help.github.com/articles/creating-releases/). 

### Publishing to bintray

To publish this project, you need to publish both marklogic-unit-test-modules and marklogic-unit-test-client. 

1. In `{PROJECT}/gradle.properties`, add these properties `myBintrayUser`, `myBintrayKey`
2. `cd marklogic-unit-test-client`
3. `gradle bintrayUpload`
4. `cd ../marklogic-unit-test-modules`
5. `gradle bintrayUpload`
6. Open [marklogic-unit-test-modules](https://bintray.com/marklogic-community/Maven/marklogic-unit-test-modules) on 
Bintray and click "Publish"
6. Open [marklogic-unit-test-client](https://bintray.com/marklogic-community/Maven/marklogic-unit-test-client) on 
Bintray and click "Publish"
