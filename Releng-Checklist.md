## Overview
For major releases, code freeze is the second Wednesday of the sprint (**Wednesday # 2**), followed by two days of UX polish.

For non-major releases, code freeze is the second Friday (**Friday # 2**).

## Sprint start [Monday # 1]
- [ ] Bump app version on `master` branch (versioning follows: Major-Release.Sprint.Bugfix.LAT)

## String Import
TBD on automation - import regularly

## String freeze [Wednesday # 2]
- [ ] Export strings

## SUMO
- [ ] File bug for SUMO and include screenshots for feature

## Release notes
- [ ] If there are release notes, there must be French and German translations. Contact @bbinto for strings once code-frozen

## Final builds
- [ ] Add Sentry keys: instructions are [in the KDoc](https://github.com/mozilla-mobile/firefox-tv/blob/master/app/src/main/java/org/mozilla/focus/telemetry/SentryWrapper.kt). **If the configuration was unsuccessful, it won't be obvious ([#747](https://github.com/mozilla-mobile/firefox-tv/issues/747))!** The gradle output (see the docs) is the only way to verify the key was added, but it won't indicate if the key is invalid.

# Release troubleshooting
If you need to retrigger a release build, you need to make a release tag (but you can delete the previous one).