We're still in the process of integrating FirefoxTV with l10n.

[l10n repo, listing supported locales](https://github.com/mozilla-l10n/firefoxtv-l10n/tree/master/locales)

Locale completion [status](https://pontoon.mozilla.org/projects/firefox-for-fire-tv/)

---

Firefox for Fire TV is getting localized on [Pontoon](https://pontoon.mozilla.org/projects/firefox-for-fire-tv/).

For converting between Android XML files and Gettext PO files (to be consumed by Pontoon) we use a local, slightly modified version of [android2po](https://github.com/miracle2k/android2po) (See `tools/l10n/android2po`).

## Committing new strings
If you're updating an existing string, the string name **must** be changed in order for it to show up in Pontoon as a new string to translate. (Usually we just suffix with an integer, or bump the suffix if it already has one.)

If you're replacing or deleting a string, you also need to **export** BEFORE you **import** strings again, otherwise, the previously deleted/changed strings will still be in the translations. (For now, the import script resets the state of the l10n repo so you need to comment out the lines of `import-strings.sh` that hard-reset the l10n repo.)

Here is the [punctuation guide](https://design.firefox.com/photon/copy/punctuation.html) for localization - the main gotcha is to use an apostrophe `'` instead of an escaped \\`, see example [commit](https://github.com/mozilla-mobile/firefox-tv/commit/dd9af2fc1fd4b0a6c7b59b0e7a29c01d00d6959d).

## Localization Scripts Setup

1. Python, Pip and Git need to be installed.  
 
   Set up a virtualenv for running all these scripts in. (You'll need to have `virtualenv` installed from Brew or `pip`.) 
   ```shell
   virtualenv -p python2.7 venv # creates ./venv/ dir
   source venv/bin/activate
   ```  
   
   Remember to exit the virtualenv when you've finished with everything.  
   ```shell
   deactivate
   ```  
   
1. Install the dependencies.

   ```shell
   pip install -r tools/l10n/android2po/requirements.txt
   ```

## Exporting strings for translation
1. Activate your virtualenv: `source venv/bin/activate`. If you haven't set up your virtualenv yet, see Setup instructions above. If you run the export without activating your virtualenv, **it will silently fail** (i.e. they'll create a PR but it will be incorrect).

1. In your `firefox-tv/` repo, export the string changes into a branch against the firefoxtv-l10n repo.
   ```shell
   sh tools/l10n/export-strings.sh
   ```  
  
   This will clone the l10n Firefox TV repo into the firefox-tv directory if it doesn't already exist, update to the most recent commit, and create a new branch with the string changes per locale in separate commits.

   The l10n strings repo will be located at `$topsrcdir/l10n-repo`. `cd` into the `l10n-repo` dir. We're now **in the l10n repo**, on a **new branch** that has been created by the script - this branch will be of the format `export-YYYY-MM-DD` (`git branch` to check this).


1. Now that you're in the l10n-repo, verify that the changes made to the file `locales/templates/app.pot` are the strings added.

   *Note: Do not be alarmed if there are whitespace changes unrelated to your string changes in the individual language locale files - these are a result of different serializers being used when reading/writing the localization files. There may also be changes in the header items, that are related to the metadata changes made by the POEdit editor.*

1. Now we want to push our changes. Add your fork of [firefoxtv-l10n repo](https://github.com/mozilla-l10n/firefoxtv-l10n) as a remote if it doesn't already exist. Note that `origin` _must_ refer to the upstream `mozilla-l10n` repository.

   `git remote add <username> git@github.com:<username>/firefoxtv-l10n.git`

   You can type `git remote -v` to check what your remotes are, it should look something like:

   ```
   liuche	git@github.com:liuche/firefoxtv-l10n.git (fetch)
   liuche	git@github.com:liuche/firefoxtv-l10n.git (push)
   origin	https://github.com/mozilla-l10n/firefoxtv-l10n.git (fetch)
   origin	https://github.com/mozilla-l10n/firefoxtv-l10n.git (push)
   ```

1. Push the branch to your forked repo and make a PR against the mozilla-l10n/firefoxtv-l10n repo.

   `git push <username> <export-branch>`
    
1. Since many contributors modify the l10n files, you need to make sure to coordinate with the L10N team because a PR can go stale very quickly and result in conflicts. Ping the L10N team to review your PR.

## Manually importing translated strings

There are now daily automated imports from the L10N repo, so there's no need to manually import the strings anymore.

However, here are the instructions if you do need to manually import strings.

1. Run the import script with `sh tools/l10n/import-strings.sh`. This will update the l10n repo (or clone it if it doesn't exist) and import the strings.

    Troubleshooting:
    
    `Error: [values-<locale>/strings.xml] missing placeholder in translation, key: <key_name>`
        
    * This is an error. A placeholder (%1$s) was omitted in the translation. Remove the problematic line/string from the file (it will default to the non-localized string). Also file a [bug](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20Localizations) and select the appropriate locale, and cc delphine on the bug.
    
    `Warning: [values-<locale>/strings.xml] number of placeholders not matching, key: <key_name>`
       
    * This is just a warning, and no action needs to be taken.

1. Verify the changes and then commit and push the updated XML files to the app repository.

## Adding new locales

`tools/l10n/locales.py` is the master list for the locales that will be included in the release. Usually, the locales that need to be added are already included in `ADDITIONAL_SCREENSHOT_LOCALES`, so they just need to be moved to `RELEASE_LOCALES`.

## Screenshots

Screenshots from the application can be produced using Fastlane and a supplied test-script. For Firefox TV, we have a set of scripts located at [app/src/androidTest/java/org/mozilla/tv/firefox/ui/screenshots](app/src/androidTest/java/org/mozilla/tv/firefox/ui/screenshots).

Run with `download-build-run-locale-screenshots.sh`