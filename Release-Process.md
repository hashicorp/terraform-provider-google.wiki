# Overview

The `google` and `google-beta` providers release new minor versions approximately once a week, and major versions approximately once a year. Patch releases are created on an as-needed basis for emergency bugfixes (such as if a popular resource has become unusable in a minor version). The `google` and `google-beta` provider versions are kept in sync.

# Running a release

## Release Manager Role

1. The last full test run before the release needs to be checked to make sure the release that’s going out is one we’re reasonably confident in.
    * This usually involves verifying that failures are problems with the test code or API flakes / quota issues
    * In the case of bug fixes being required for test failures, those fixes should be made on master and cherry-picked onto the release branch
    * The default reaction to a test failure should be to revert the PR responsible for that change, rather than allowing it to block the release.
1. release-X.Y.Z branches need to be created from the commits those test runs ran with and pushed to terraform-provider-google and terraform-provider-google-beta
    * To find the commit a test run ran with, open the test run in TeamCity, choose the Parameters tab, scroll down to Actual Parameters on Agent, and look for “build.vcs.number”
    * `git pull origin master; git checkout $COMMIT_SHA; git checkout -b release-X.Y.Z; git push -u origin release-X.Y.Z`
1. Team members need to be consulted to make sure everyone knows what’s going out as part of the release and can object if something they need in a release isn’t included, or if something that’s not ready to go out is about to
    * This looks like sharing the branches that are going to be released with the team. Posting links to them in Slack
1. The CHANGELOG needs to be generated for TPG and TPGB
    * `go get github.com/paultyng/changelog-gen@master`
    * `changelog-gen -owner terraform-providers \
 -repo terraform-provider-google # or beta \
-changelog /path/to/magic-modules/repo/.ci/changelog.tmpl \
-releasenote /path/to/magic-modules/repo/.ci/release-note.tmpl \
-no-note-label "changelog: no-release-note" \
$COMMIT_SHA_OF_LAST_RELEASE \
$COMMIT_SHA_OF_LAST_COMMIT_IN_CURRENT_RELEASE`
1. Any CHANGELOG corrections need to be made
    * This will likely involve asking team members for input on any of their changelogs that need tweaking
    * The generated changelog will have a section at the top for PRs it doesn’t know what to do with, which is any PR without the “changelog: no-release-note” label and without a release note or with an unrecognised release note type
    * Any PRs that were already released (e.g., as part of a patch release) need to be removed
    * This can be done by just adding a “changelog: no-release-note” label to them
    * Any style guide violations should, as a best effort and as time permits, be fixed.
1. Ensure that all new resources / datasources have sidebar entries
    * If they don’t, fix them @ HEAD and cherry-pick the changes as if they were bug fixes
1. Copy/paste into CHANGELOG.md on the release branch
1. Double-check for semver compliance--make sure we’re not accidentally releasing breaking changes as part of a minor release, etc.

## HashiCorp Employee Role (Following Monday)

1. Starting a build with the correct parameters
1. Copy the updated CHANGELOG sections from the release branches to master for TPG/TPGB (must be done after the release is complete)
