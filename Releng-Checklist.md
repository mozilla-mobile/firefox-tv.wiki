## Overview
For major releases, code freeze is the second Wednesday of the sprint (**Wednesday # 2**), followed by two days of UX polish.

For non-major releases, code freeze is the second Friday (**Friday # 2**).

### Versioning
Our versioning is **Major**.**Minor**.**Bugfix**-**Identifier**. The use of identifiers is as follows:

* `LAT1`: This signifies Live App Test builds, which will be sent out to testers before a release. The number is bumped for each subsequent LAT. For example, the second LAT sent out to test the 3.3 build would be `3.3-LAT2`.
* `A`: The single alphabetical letter signifies a general population release. If we do a subsequent version-bump only release, that letter will be bumped instead of the version number. Ideally, if a version is bumped only the letter will change, but in some cases (like when there needs to be a rollback), we will also bump the version numbers.
* `RO`: This signifies a staged-rollout.

### Android-Components Upgrades
We upgrade our android-components version twice a sprint. The first update is on **Wednesday # 1** and the second is on **Thursday # 2**. Each upgrade will be to the latest version along with the associated GeckoView nightly version upgrade<sup>1</sup>. Both upgrades will be included in our weekly beta build (on Wednesday # 1) to be tested by QA. 

<sup>1</sup> This version can be found in the a-c changelog under the Gecko link for the current release.

## String freeze [Wednesday # 2]
- [ ] Export strings

## Weekly Beta Build [Wednesday # 2]
We release a weekly LAT on every Wednesday. The first LAT contains the latest version of android-components. This LAT will serve the purpose of testing the latest a-c upgrade for regressions. The second LAT is our normal release candidate build (see [Final Builds](https://github.com/mozilla-mobile/firefox-tv/wiki/Releng-Checklist/_edit#final-builds)).

- [ ] Release a beta LAT cut from master (see [Final Builds](https://github.com/mozilla-mobile/firefox-tv/wiki/Releng-Checklist/_edit#final-builds) for detailed instructions)

## SUMO
- [ ] [File a bug for SUMO](https://bugzilla.mozilla.org/enter_bug.cgi?product=support.mozilla.org&component=Knowledge+Base+Content) and include screenshots for feature. Alternatively, assign someone from SUMO to the bug and @mention them.

## Release notes
- [ ] Update the CHANGELOG: glance over the changelog to see if any major features are missing and add the new release header (don't forget to add the diff links at the bottom).
- [ ] If there are release notes, there must be French and German translations. Contact @bbinto for strings once code-frozen. English strings can be inspired by the changelog.

## Final builds
- [ ] Draft a release, following the format of previous releases for the tag and release notes. *The tag, branch name, and app version must be of the same version*, e.g. `releases/v4.0` must have the tag `v4.0` (notice the **v**), and have `versionName` 4.0 when creating the release. Otherwise, this will fail the validation task.
This will kick off a Taskcluster build where the unsigned apks can be downloaded (these builds will include the necessary API keys). (If this is failing, see `.taskclaster.yml` to fix the task.)
- [ ] Download the `app-release-unsigned.apk` build from the Taskcluster artifacts and sign it locally with a debug key and do some smoke tests. There's a rough signing script in `tools/sign_apk.sh` that can be run with:
`sh tools/sign_apk.sh <path-to-unsigned-apk> <path-to-signing-keys>`
* To build manually, you can run `./gradlew clean assembleRelease` to build a release build, and sign the build using `tools/sign-apk.sh` for testing.
- [ ] Upload the unsigned (or signed) apk to the Amazon Developers page as a LAT for QA to test (and this can later be turned into a release) ([instructions here](https://developer.amazon.com/docs/app-testing/live-app-testing-getting-started.html)).


### Release troubleshooting
Retriggering a release build is done making a release. If you want retrigger a release, then you need to delete the old Tag AND Release (the GitHub UI is a little confusing for this, but after you delete a release, the tag remains and you need to click it to delete it separately). Then just follow the steps to make a release again, as above.