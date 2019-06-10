_The release owner for each sprint is expected to address each item in a checklist ([example](https://github.com/mozilla-mobile/firefox-tv/issues/2338)): this document is intended to provide elaborations on each of these tasks where appropriate. The canonical release process per sprint is available [in the GitHub issue templates.](https://github.com/mozilla-mobile/firefox-tv/blob/master/.github/ISSUE_TEMPLATE/---relman-checklist.md)_

## Builds
During a sprint, we release three builds:
- LAT1 is intended to test our a-c upgrade
- LAT2 is intended to test the code we intend to release (occurs after soft code freeze)
- The final build is intended to be released to users

### Versioning
Our versioning is **Major**.**Minor**.**Bugfix**-**Identifier**. The use of identifiers is as follows:

* `LAT1`: This signifies Live App Test builds, which will be sent out to testers before a release. The number is bumped for each subsequent LAT. For example, the second LAT sent out to test the 3.3 build would be `3.3-LAT2`.
* `A`: The single alphabetical letter signifies a general population release. If we do a subsequent version-bump only release, that letter will be bumped instead of the version number. Ideally, if a version is bumped only the letter will change, but in some cases (like when there needs to be a rollback), we will also bump the version numbers.
* `RO`: This signifies a staged-rollout.

## SUMO
**TODO: we don't have checklist items for SUMO in our release process: should we be doing something here?**
- [ ] [File a bug for SUMO](https://bugzilla.mozilla.org/enter_bug.cgi?product=support.mozilla.org&component=Knowledge+Base+Content) and include screenshots for feature. Alternatively, assign someone from SUMO to the bug and @mention them.

## Final builds
To create a release (or LAT) build:
- Update the app version. Notice that some of the version names have "v" and some do not.
  - Ensure the `app/build.gradle` version has been bumped (e.g. `3.10-LAT1`)
  - Create a branch for your release (e.g. named `releases/v3.10-LAT1`) and push it upstream.
  - Create a git tag for your release (e.g. named `v3.10-LAT1`) and push it upstream (i.e. `git push --tags`)
- On GitHub, draft a GitHub Release for your git tag, which will start a release build on Taskcluster. **Important: the app version, git tag, and branch name must all be the same version** or the validation task will fail.
  - If you need to retrigger the release build task then delete both the git tag _and_ GitHub Release (the GitHub UI is a little confusing for this, but after you delete a release, the tag remains and you need to click it to delete it separately). Then repeat the steps above to make a release again.
- Download the `app-release-unsigned.apk` build from Taskcluster artifacts. See ["Downloading builds from Taskcluster"](https://github.com/mozilla-mobile/firefox-tv/wiki/Release-Management-Checklist#downloading-builds-from-taskcluster) below for instructions on how to download the build.
  - These builds will include the necessary API keys
  - If the task is failing, you may need to edit `.taskclaster.yml` to fix the task.
- Smoke test: sign the build locally (otherwise you can't install it on device) with a debug key and smoke test it.
  - There's a rough signing script in `tools/sign_apk.sh` that can be run with:
`sh tools/sign_apk.sh <path-to-unsigned-apk> <path-to-signing-keys>`
  - The default Android debug keys can be found at `~/.android/debug.keystore`. The store/key password is "android".
- Upload the signed APK to your GitHub release & update the release notes (e.g. from the CHANGELOG). These builds are used by QA to bisect and are not intended for users.
- Upload the unsigned (or signed) APK to the Amazon Developers page as a LAT for QA to test (and this can later be turned into a release) ([instructions here](https://developer.amazon.com/docs/app-testing/live-app-testing-getting-started.html)).

### Downloading builds from Taskcluster
- Go to [the firefox-tv GitHub homepage](https://github.com/mozilla-mobile/firefox-tv)
- Click the "Branch:" dropdown and select the git tag for your release (e.g. `v3.10`)
- Click Commits (just above the "Branch:" dropdown)
- On the tagged commit (it should be the topmost one; if not, there may be a problem), click the CI icon (green check or red X)
- In the dropdown, you should see "Taskcluster (release)". When that task completes, click "details" next to that item. See screenshot below:

![Screenshot](https://i.imgur.com/ImEqD1Y.png)

- Select the single task, click the "Run artifacts" tab, and download the unsigned build.

### Local release builds
All release builds intended for production should be built on Taskcluster: see instructions above. However, if you ever need to build a release build locally, see the project README.md.

## Release announcement emails
When publishing each build, the release owner should send an email to notify the team. All emails for a single release should be in the same thread titled, **"FFTV vX.X release"**. The release owner can use the email template below.

### Template
> Hi all,
>
> I just pushed vX.X-LATX. The major changes included are:
>
> - ...
>
> As a reminder:
> - LAT1 is intended to test our a-c upgrade
> - LAT2 is intended to test the code we intend to release (occurs after soft code freeze)
> - The final build is intended to be released to users
>
> Thanks,