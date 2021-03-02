# Overview

The `google` and `google-beta` providers release new minor versions approximately once a week, and major versions approximately once a year. Patch releases are created on an as-needed basis for emergency bugfixes (such as if a popular resource has become unusable in a minor version). The `google` and `google-beta` provider versions are kept in sync.

# Running a release

## On Monday:

Note: Currently, steps 1-5 are done by Aareet (check a monday meeting invite for Aareet's email) and 6-7 are done by the bug onduty. On Monday, email Aareet with the release version (eg: `3.44.0`) and go version (eg: `1.14.5`; check [.go-version](https://github.com/hashicorp/terraform-provider-google/blob/master/.go-version)) requesting a release.

1. Confirm that the release branches are ready - last week's onduty should have created them.
1. Build TPG
     * Anywhere in slack, run the following command where X.Y.Z is the version of the release, and `<go-version>` is the version in our [.go-version file](https://github.com/hashicorp/terraform-provider-google/blob/master/.go-version).
     * `/tcrelease google X.Y.Z GO_VERSION=<go-version> PROVIDER_ORG=hashicorp PROVIDER_BRANCH=release-X.Y.Z WEBSITE_BRANCH=release-X.Y.Z PROTOCOL_VERSION=5 PROTOCOL_VERSIONS=5.0 GOFLAGS=`
1. Wait until the previous step is successful. Team City will post in the committers-terraform slack channel with the success or failure. Failure often requires manual cleanup so it's better to not cause manual work on multiple builds.
1. Build TPGB
    * Anywhere in slack, run the following command where X.Y.Z is the version of the release, and `<go-version>` is the version in our [.go-version file](https://github.com/hashicorp/terraform-provider-google-beta/blob/master/.go-version)
    * `/tcrelease google-beta X.Y.Z GO_VERSION=<go-version> PROVIDER_ORG=hashicorp PROVIDER_BRANCH=release-X.Y.Z WEBSITE_BRANCH=release-X.Y.Z PROTOCOL_VERSION=5 PROTOCOL_VERSIONS=5.0 GOFLAGS=`
1. Once the release is complete there should be a new commit in the release branch, a new tag for the version in master (ex: `v3.18.0`) and the new version will appear at https://releases.hashicorp.com/terraform-provider-google/. Confirm before proceeding.
1. Update the CHANGELOG in `master` with the sections from the release branches to master for TPG/TPGB (must be done after the release is complete) by merging the PR you created last week
    * All the correct changelog items should appear under the newly released header. ex: `## 3.18.0 (April 20, 2020)`
	* The top of the changelog should have the next unreleased version as a heading. ex: `## 3.19.0 (Unreleased)`
1. Publish GitHub release (in TPG and TPGB repos)
    * Go to the Releases tab in GitHub and “Draft a new release”
    * Update the “Tag version” and the “Release title” boxes to be the exact tag you just released.
    * Copy the notes from the CHANGELOG into the release notes and “Publish release”

## On Wednesday

### Summary (details below)
For both TPG and TPGB:
```
# Fill these in
COMMIT_SHA= # build.vcs.number
RELEASE_VERSION=3.37.0
PREVIOUS_RELEASE_VERSION=3.36.0
REMOTE=upstream # or origin, or whatever you call the remote for this repo
MM_REPO="path/to/magic-modules"
export GITHUB_TOKEN= # https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token

COMMIT_SHA_OF_LAST_RELEASE=`git merge-base master v${PREVIOUS_RELEASE_VERSION}`
REPO_NAME=$(basename $(git rev-parse --show-toplevel))
git pull $REMOTE master --tags; git checkout $COMMIT_SHA; git checkout -b release-$RELEASE_VERSION; git push -u $REMOTE release-$RELEASE_VERSION
COMMIT_SHA_OF_LAST_COMMIT_IN_CURRENT_RELEASE=`git rev-list -n 1 HEAD`
go get github.com/paultyng/changelog-gen@master
changelog-gen -repo $REPO_NAME -owner hashicorp -changelog ${MM_REPO}/.ci/changelog.tmpl -releasenote ${MM_REPO}/.ci/release-note.tmpl -no-note-label "changelog: no-release-note" $COMMIT_SHA_OF_LAST_RELEASE $COMMIT_SHA_OF_LAST_COMMIT_IN_CURRENT_RELEASE
open https://github.com/hashicorp/$REPO_NAME/edit/release-$RELEASE_VERSION/CHANGELOG.md  # mac-only?
```
Paste in the generated changelog, make edits as appropriate, commit the changes, and create a PR from the release branch.

### Details
1. The last full test run before the release needs to be checked to make sure the release that’s going out is one we’re reasonably confident in.
    * This usually involves verifying that failures are problems with the test code or API flakes / quota issues
    * In the case of bug fixes being required for test failures, those fixes should be made on master and cherry-picked onto the release branch
    * The default reaction to a test failure should be to revert the PR responsible for that change, rather than allowing it to block the release. This will be done on the release branch, and thus a PR cannot be created against master for the Changelog. The Changelog should then be copy/pasted to master the following Monday after the release, if this is the case, please communicate with next week's release manager.
1. release-X.Y.Z branches need to be created from the commits those test runs ran with and pushed to terraform-provider-google and terraform-provider-google-beta
    * To find the commit a test run ran with, open the test run in TeamCity, choose the Parameters tab, scroll down to Actual Parameters on Agent, and look for “build.vcs.number”
    * ```git pull git@github.com:terraform-providers/terraform-provider-google.git master; git checkout $COMMIT_SHA; git checkout -b release-X.Y.Z; git push -u git@github.com:terraform-providers/terraform-provider-google.git release-X.Y.Z```

1. The CHANGELOG needs to be generated for TPG and TPGB
    * `go get github.com/paultyng/changelog-gen@master`
	* `export MM_REPO="/path/to/mm/repo"`
	* ```export COMMIT_SHA_OF_LAST_RELEASE=`git merge-base master v3.17.0` ``` // if v3.17.0 is the previous release
	* ```export COMMIT_SHA_OF_LAST_COMMIT_IN_CURRENT_RELEASE=`git rev-list -n 1 HEAD` ``` // latest commit in current branch
    * `changelog-gen -repo terraform-provider-google -owner hashicorp
-changelog ${MM_REPO}/.ci/changelog.tmpl
-releasenote ${MM_REPO}/.ci/release-note.tmpl
-no-note-label "changelog: no-release-note"
$COMMIT_SHA_OF_LAST_RELEASE
$COMMIT_SHA_OF_LAST_COMMIT_IN_CURRENT_RELEASE`
    * The same command needs to be run with `terraform-provider-google-beta` instead of `terraform-provider-google` for TPGB
1. Any CHANGELOG corrections need to be made
    * This will likely involve asking team members for input on any of their changelogs that need tweaking
    * The generated changelog will have a section at the top for PRs it doesn’t know what to do with, which is any PR without the “changelog: no-release-note” label and without a release note or with an unrecognised release note type
    * Any PRs that were already released (e.g., as part of a patch release) need to be removed
        * This can be done by just adding a “changelog: no-release-note” label to them
    * Any style guide violations should, as a best effort and as time permits, be fixed. The usual suspects are:
        * Not starting with a service
        * Starting with a resource instead of a service
        * Starting with a service, but including it within `` marks (this was a case of mistaken guidance telling people the wrong thing)
        * Not using the past tense--a changelog is read from the perspective of a user looking for what we did in a release, and so should be written in past tense
        * Not describing the change from a user’s perspective. Our user’s don’t know what “computed” means, so it’s not helpful to tell them we made a field computed in a release. A better way to phrase it is to focus on the user impact: “fixed spurious diffs in `google_compute_instance` when no description is set”.
1. Push your CHANGELOG.md changes to the release branch, and create a PR against master, allowing the team to review the changelog. Since master contains all changes in the release, this PR will only contain CHANGELOG.md changes.
1. Double-check for semver compliance--make sure we’re not accidentally releasing breaking changes as part of a minor release, etc.

# Backports

## When to backport

Given an out-of-band change to the API that causes issues for users of old TPG releases, we're able to release backports with cherry-picked changes into past major release series (`1.X`, `2.X`, etc.). However, there are significant downsides to backports and we want to use them only when necessary.

* "Users using backports in N.X who wish to upgrade to the next major release series will need to upgrade to to `N+1.Y`, where `Y` is the minor/patch version that the change was introduced.
    * Massive jumps _should_ be safe, but we've experienced in practice that there are often minor incompatibilities that can accumulate within a release. While going from `X.Y` -> `X.Y+1` is almost always safe, jumping directly to `X.Y+10` occasionally isn't.
* Users may demand backports for issues impacting them specifically
* Backports may cause users to stay on old major release series for longer. We don't run integration tests using old versions so they may behave unexpectedly as the API changes underneath them, particularly as defaults are added/changed or new fields added to existing nested objects. Additionally users will miss out on preventative fixes, new features, etc.

Releasing a backport immediately before another major release is especially dangerous, as it may cause users to stay 2 major releases behind HEAD. As such, we should consider these criteria when cutting one:

* When was the last major release?
    * ~6 months after a release is probably sufficient time for users to have upgraded, and leaves a window until our next major release.
* What is the issue? Is there a workaround?
    * Failures in `Read` cause users to be completely unable to work with a resource, including verifying that their current config is stable to upgrade.
    * Crashes, particularly in `Read`, are even worse. They cause the provider to be unable to be used on entire configs without `target`.
* How cleanly will the backport apply?
    * Resources like GKE may have drifted significantly since the last major version. If the backport behaves subtly differently than the code @ HEAD, users may have *no* viable alternative.

## Cutting a backport

1. Create a `release-X.Y.Z+1` based off the last release in the major release series.
2. Apply the backported commit with `git cherry-pick {{SHA}}` based off of the merged commit on `master`.
3. Add an appropriate changelog. Add a note including which future release includes the fix. eg: `2.20.3 is a backport release, and some changes will not appear in 3.X series releases until 3.11.0.`.
4. Update the upgrade guide for that release with the same note.
5. When releasing a backport to `2.20.X`, replace `PROTOCOL_VERSION` and `PROTOCOL_VERSIONS` in `/tcrelease` with `PROTOCOL_VERSION=4 PROTOCOL_VERSIONS="4.0, 5.0"` (the space between 4.0, 5.0 is very important!)

# Cherrypicking

## When to cherry-pick

In general cherrypicks should only be used to fix bugs with extreme impact, similar to the qualifications for a backport. For example, if Terraform failed to work entirely, a "perma-destroy" issue (a perma-diff on a `ForceNew` field), dropped resources from state inadvertently, or deleted a resource bypassing plan, a cherry-pick may be appropriate. A perma-diff alone is generally not a qualifier.

Features should generally never be cherry-picked, and should wait for the next release instead. Cherry-picking features incentivizes rushing a change in, and if we miss making an integration test run it's possible we won't catch failing tests introduced by the new feature.

Delaying a release so that it includes a change is roughly identical to a cherry-pick, and we should generally only do it for a reason we would cherry-pick.

## Making a cherrypick

For both `google` and `google-beta` as appropriate, prior to creating the changelog:

1. Identify the Git SHA of the commit you intend to include
1. Run `git cherry-pick {{sha}}`
1. Verify that the entry was added to the changelog correctly
1. Run an entire integration test run on each provider that a change was cherry-picked into.
1. Next week, ensure that the entry is removed from the changelog. Responsibility falls on the cherrypicker.
