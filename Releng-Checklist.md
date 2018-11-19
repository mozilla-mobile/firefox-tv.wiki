## Overview
For major releases, code freeze is the second Wednesday of the sprint (**Wednesday # 2**), followed by two days of UX polish.

For non-major releases, code freeze is the second Friday (**Friday # 2**).

## Sprint start [Monday # 1]
- [ ] Bump app version on `master` branch (versioning follows: Major-Release.Sprint.Bugfix.LAT)

## String freeze [Wednesday # 2]
- [ ] Export strings

## SUMO
- [ ] File bug for SUMO and include screenshots for feature

## Release notes
- [ ] Update the CHANGELOG: glance over the changelog to see if any major features are missing and add the new release header (don't forget to add the diff links at the bottom).
- [ ] If there are release notes, there must be French and German translations. Contact @bbinto for strings once code-frozen. English strings can be inspired by the changelog.

## Final builds
- [ ] Draft a release, following the format of previous releases for the tag and release notes. This will kick off a Taskcluster build where the unsigned apks can be downloaded (these builds will include the necessary API keys). (If this is failing, see `.taskclaster.yml` to fix the task.)
- [ ] Download the `app-release-unsigned.apk` build and sign it locally with a debug key and do some smoke tests. There's a rough signing script in `tools/sign_apk.sh` that can be run with:
`sh tools/sign_apk.sh <path-to-unsigned-apk> <path-to-signing-keys>`
* To build manually, you can run `./gradlew clean assembleRelease` to build a release build, and sign the build using `tools/sign-apk.sh` for testing.


### Release troubleshooting
If you need to retrigger a release build, you need to make a release tag. Delete the tag AND release (the GitHub UI is a little confusing for this, but after you delete a release, the tag remains and you need to click it to delete it separately).