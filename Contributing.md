Contributions are welcome.  Please check out [CONTRIBUTING.md](https://github.com/marklogic-community/marklogic-unit-test/blob/master/CONTRIBUTING.md) for more details about how to contribute.

## Releasing

To do a release:

1. Checkout the develop branch from [marklogic-unit-test](https://github.com/marklogic-community/marklogic-unit-test)
    ```
    git clone https://github.com/marklogic-community/marklogic-unit-test.git
    git checkout develop
    ```
1. Increment the `version` property in `{PROJECT}/gradle.properties`
1. Generate updated change log
   ```
   github_changelog_generator --token $your-github-token --future-release 1.0.0`
   ```
   - Must install and have [GitHub Change Log Generator](https://github.com/github-changelog-generator/github-changelog-generator) on the working path.
   - If running on Windows, you'll need to use different cache file paths, such as 
     `--cache-file C:\tmp\github-changelog-http-cache --cache-log C:\tmp\github-changelog-logger.log`.
   - Cannot be done from a personal fork. Must clone the [marklogic-unit-test](https://github.com/marklogic-community/marklogic-unit-test) repo.
1. Commit the CHANGELOG.md
   ```
   commit -m "Updating Change Log for <version>
   ```
1. Push changes to GitHub
   ```
   git push
   ```
1. Do a PR to bring changes from the develop branch onto master
1. Follow the steps on [creating releases](https://help.github.com/articles/creating-releases/). 

### Publishing to bintray

To publish this project, you need to publish both marklogic-unit-test-modules and marklogic-unit-test-client. 

1. In `{PROJECT}/gradle.properties`, add these properties `myBintrayUser`, `myBintrayKey`
1. `cd marklogic-unit-test-client`
1. `gradle bintrayUpload`
1. `cd ../marklogic-unit-test-modules`
1. `gradle bintrayUpload`
1. Open [marklogic-unit-test-modules](https://bintray.com/marklogic-community/Maven/marklogic-unit-test-modules) on 
Bintray and click "Publish"
1. Open [marklogic-unit-test-client](https://bintray.com/marklogic-community/Maven/marklogic-unit-test-client) on 
Bintray and click "Publish"
