# Dataverse Bridge

Dataverse Bridge copies a project's stable versions from GitHub to the project's dataset in
LibraData, the University of Virginia's Dataverse. You publish a release on GitHub. GitHub then
zips the project's installers and teaching material, sends both zips to LibraData, publishes a
new LibraData version, and saves the zips in the project's repository. The cadlibrary.org site
reads its download links from LibraData, so the site offers the new zips as soon as LibraData
publishes them.

Ordinary saved changes go nowhere. Only a published release reaches LibraData.

This repository holds the steps in one file, `.github/workflows/dataverse-bridge.yml`. Each
project repository holds a short file that names that file, so a fix made here applies to every
project at its next release.

## Words used in this guide

| Word | Meaning |
|---|---|
| Repository | A project's folder on GitHub. GitHub keeps every saved version of every file in it. |
| Commit | One saved change to a repository. |
| Default branch | The repository's official copy, usually named `main`. |
| Workflow | A list of steps GitHub carries out by itself when something happens, such as a new release. |
| Release | A numbered snapshot of a repository that you publish on GitHub's Releases page. |
| Tag | The release's number, such as `v1.2`. |
| Pre-release | A release marked as not yet stable. Dataverse Bridge ignores pre-releases. |
| Updater | A small program installed beside a project's program. It downloads newer versions of the program's files. |
| Secret | A password stored in a repository's settings. Workflows can use it; nobody can read it back. |
| LibraData | The University of Virginia's Dataverse, at <https://dataverse.lib.virginia.edu>. |
| Dataset | One project's entry in LibraData: its description and its files. |
| DOI | The dataset's permanent identifier, such as `doi:10.18130/V3/LXPYQH`. It never changes between versions. |
| API token | A password that lets a program act in LibraData as your account. |

## How a project repository is laid out

```
Installation Package/      installers (Windows, Mac, Chromebook, ...) and text files on how to use them
Instruction Package/       teaching material, added by hand
Dataverse Packages/
    dataverse.json         the LibraData dataset's DOI
    Fabrication_<Title>_<Version>.zip   newest zips, saved by Dataverse Bridge
    Instruction_<Title>_<Version>.zip
    Archive/               earlier zips, moved here by Dataverse Bridge
.github/workflows/dataverse-bridge.yml   the short file that starts Dataverse Bridge
```

* `Installation Package` holds only installer files and text files explaining how to use them.
  When the project's own build makes new installers, the build saves them here.
* `Instruction Package` holds teaching material. People add it by hand.
* `<Title>` is the dataset's title in LibraData, with every space and every character a file name
  cannot hold turned into `_`. "Sangala Studio: Vector Editor" becomes `Sangala_Studio_Vector_Editor`.
* `<Version>` is the release's tag without a leading `v`. Tag `v1.2` gives `1.2`.

## What happens when you publish a release

1. GitHub starts the project's short file, which starts Dataverse Bridge. Changing a pre-release into a
   release has the same effect.
2. Dataverse Bridge reads the DOI from `Dataverse Packages/dataverse.json`.
3. It reads the dataset's title from LibraData.
4. It zips `Installation Package` into `Fabrication_<Title>_<Version>.zip` and `Instruction Package` into
   `Instruction_<Title>_<Version>.zip`, using the files exactly as they were when you published the
   release. Inside each zip, the files sit in one folder with the zip's name. A folder with no files
   gets no zip.
5. It wraps each zip in a second zip and sends it to LibraData. LibraData unpacks one layer of every
   zip it receives, so the second layer makes LibraData keep the real zip whole. The new zip replaces
   the dataset's existing Fabrication or Instruction file, or joins the dataset if there is none.
6. It publishes the dataset as a new major version, such as 3.0 after 2.0. Dataverse, the software
   LibraData runs, requires a major version whenever files are added or removed.
7. It saves the new zips in `Dataverse Packages` on the default branch and moves the zips they
   replace into `Dataverse Packages/Archive`.
8. It attaches the zips to the release's page on GitHub, so people can download the same files there.

## Setting up a new project repository (once)

1. **Create the dataset and make its first deposit by hand,** as "First deposit, by hand" below
   describes. Dataverse Bridge sends only later versions, and stops if the dataset has never been
   published. Write down the dataset's DOI.
2. **Create the folders** `Installation Package`, `Instruction Package` and `Dataverse Packages`. Git does not
   save an empty folder, so put an empty file named `.gitkeep` in any folder that has no files yet.
   Dataverse Bridge leaves hidden files (names that start with `.`) out of the zips.
3. **Record the DOI.** Create `Dataverse Packages/dataverse.json` containing:

   ```json
   { "doi": "doi:10.18130/V3/XXXXXX" }
   ```

4. **Create a LibraData API token.** In LibraData, click your account name, choose **API Token**, then
   **Create Token**. The account must be allowed to edit the dataset. Anyone holding the token can add
   and delete files as that account, so treat it as a password. LibraData tokens can expire; when one
   does, choose **Recreate Token** on the same page and repeat the next step.
5. **Store the token as a secret.** In the project repository on GitHub, open **Settings**, then
   **Secrets and variables**, then **Actions**, and choose **New repository secret**. Name it
   `LIBRADATA_TOKEN` and paste the token as its value.
6. **Add the short file** `.github/workflows/dataverse-bridge.yml` to the project repository:

   ```yaml
   name: Dataverse Bridge

   on:
     release:
       types: [released]

   permissions:
     contents: write

   jobs:
     bridge:
       if: ${{ !github.event.release.prerelease }}
       uses: watts-j/dataverse_bridge/.github/workflows/dataverse-bridge.yml@main
       secrets:
         LIBRADATA_TOKEN: ${{ secrets.LIBRADATA_TOKEN }}
   ```

   `types: [released]` starts Dataverse Bridge when you publish a release, and when you change a
   pre-release into a release. Publishing a pre-release does not start it.
   `permissions: contents: write` lets Dataverse Bridge save the zips and attach them to the release.
   `@main` means every project uses the newest copy of Dataverse Bridge.

7. **Check access.** A public project repository can use Dataverse Bridge only while this repository
   is public. While this repository is private, only private repositories of the same owner can use it,
   and only after this repository's **Settings → Actions → General → Access** allows them.

## First deposit, by hand

A dataset's first version goes into LibraData by hand. Dataverse Bridge sends every later version.

1. In LibraData, create the dataset and fill in its description.
2. Zip the contents of `Installation Package` as `Fabrication_<Title>_<Version>.zip`, and the contents
   of `Instruction Package` as `Instruction_<Title>_<Version>.zip`, with `<Title>` and `<Version>` formed as
   "How a project repository is laid out" describes. Inside each zip, put the files in one folder with
   the zip's name. Each name must start with "Fabrication" or "Instruction", because Dataverse Bridge and
   the cadlibrary.org site find the files by those first letters. A file named otherwise stays in the
   dataset, and the first release adds a second file beside it.
3. Zip each zip a second time, so that the outer zip holds only the first zip. LibraData may unpack an
   uploaded zip into loose files, and loose files do not carry the "Fabrication" or "Instruction" names.
4. Upload the outer zips to the dataset. The dataset's file list must then show each zip by its full
   name, such as `Fabrication_Sangala_Studio_1.0.zip`, and no loose files. If loose files appear,
   delete them and repeat steps 3 and 4.
5. Publish the dataset.

## Publishing a stable version (each time)

1. Put the installers and their how-to text files in `Installation Package`, and the teaching material
   in `Instruction Package`. Save these changes to the default branch. If the project's own build saves
   files to the default branch after each change, wait until it has finished. The release's tag marks
   the default branch's newest commit at the moment you publish, and updaters download from that commit.
2. On the project's GitHub page, open **Releases** and choose **Draft a new release**.
3. Create a tag for the version number, such as `v1.2`. Leave **Set as a pre-release** unticked. Tick
   **Set as latest release**, so that updaters find this release.
4. Choose **Publish release**.
5. Open the **Actions** tab to follow the run. When it finishes, its summary lists each file sent, the
   LibraData version published, and each zip moved to `Archive`.

## How installed programs update

Every project's updater must take these steps each time it runs. No computer receives a change saved to the
default branch until a release includes it.

1. **Find the latest release's tag.** Send a request to
   `https://github.com/<owner>/<repository>/releases/latest` and follow the address GitHub sends back.
   That address ends in `/releases/tag/<tag>`, and the tag is the part after `/releases/tag/`. With curl:

   ```
   curl -Ls -o /dev/null -w "%{url_effective}" https://github.com/<owner>/<repository>/releases/latest
   ```

   On Windows, write `NUL` in place of `/dev/null`. If the final address does not contain
   `/releases/tag/`, treat the step as failed (step 6).
2. **Compare it with the installed tag.** Read the file `installed-release.txt` beside the program. If
   it holds the same tag, download nothing and start the program. A new installation has no such file,
   so its updater downloads the latest release once, at its first run.
3. **Download the release's files.** Download each file the program needs from
   `https://raw.githubusercontent.com/<owner>/<repository>/<tag>/<path>`. `<path>` is the file's place in
   the repository, with each space written as `%20`. At this address GitHub returns the file as it stood
   in the release's commit. Download the updater itself the same way, so that a release can change it.
   Never download from the default branch, which can hold changes no release includes yet.
4. **Check every download before changing anything.** If a download failed or arrived incomplete,
   delete the downloads, leave the installed files as they are, and start the program. Each project's authors
   decide how to recognize a complete file; a web page, for example, must end with `</html>`.
5. **Replace the files, then record the tag.** Move the new files into place, then write the tag into
   `installed-release.txt`. If an update stops halfway, the file still holds the old tag, and the updater
   tries again at its next run.
6. **Start the program even when the update fails.** If GitHub does not answer within a short limit,
   such as 20 seconds, or any step fails, start the installed version and try again at the next run.

**The project repository must be public.** Updaters download without signing in to GitHub. Without a
sign-in, GitHub answers "not found" for a private repository's releases and files.

## Rules Dataverse Bridge follows

| Rule | Reason |
|---|---|
| It zips the files as they were when you published the release. | The zips then match the version number in their names. |
| It skips a folder with no files, and stops if both folders are empty. | A release can carry only teaching material or only installers, but a release with neither is a mistake. |
| It replaces the dataset's file whose name starts with "fabrication" or "instruction", in any capitals. | The cadlibrary.org site finds its two download links by those first letters. |
| It stops if the dataset holds two files starting with the same word. | The site would show only one of them. |
| It stops if LibraData already holds an unpublished draft of the dataset. | Publishing would also publish whatever someone left in that draft. |
| It stops if the dataset has never been published. | A dataset's first deposit is made by hand. |
| It stops if a zip is larger than 100 MiB (about 105 MB). | GitHub refuses files larger than that. |
| It ignores pre-releases. | Only stable versions belong in LibraData. |
| It runs when a pre-release is changed into a release. | GitHub then treats that release as the latest, so updaters install it. LibraData must hold the same version. |
| It saves its commit with GitHub's built-in key. | GitHub starts no other workflow because of that commit, so a project's own build does not run again. |
| Before saving, it downloads the newest default branch and places its commit on top. | Another workflow may save to the branch while Dataverse Bridge runs. |
| A second run of the same release changes only what is still missing. | It builds identical zips, sends nothing LibraData already holds, makes no empty commit, and uploads nothing the release page already holds. |

**Repository size.** Moving a zip to `Archive` does not delete it. Git keeps every version of every
file, so each release makes the repository permanently larger by the size of its two zips.

## When a run stops

Open the run on the **Actions** tab; its summary gives the reason. To try again after fixing the
cause, open the run and choose **Re-run all jobs**.

| Message | What to do |
|---|---|
| The release has no `Dataverse Packages/dataverse.json` | Add the file, save it, and publish a new release. A re-run uses the old release, which still lacks the file. |
| LibraData answered 401 | The token is wrong or has expired. Recreate it in LibraData, replace the `LIBRADATA_TOKEN` secret, then re-run. |
| LibraData answered 403 | The token's account may not edit this dataset. Ask the dataset's owner for edit rights, then re-run. |
| LibraData already holds an unpublished draft | In LibraData, publish or delete the draft, then re-run. |
| The dataset holds 2 files whose names start with ... | In LibraData, delete the extra file, publish the dataset, then re-run. |
| The LibraData dataset ... has never been published | Make the first deposit by hand, as "First deposit, by hand" describes, then re-run. |
| ... are both empty in this release | Add files to `Installation Package` or `Instruction Package` and publish a new release. |
| ... GitHub refuses files larger than 100 MiB | Make the folder's contents smaller, then publish a new release. |
| Warning: LibraData stored ... without unpacking the outer zip | The download holds a zip inside a zip. Ask the LibraData team whether zip unpacking is turned off. |
| Could not save the zips | The default branch may be protected against workflows saving to it. Ask the repository's owner to allow it, then re-run. |

## Changing Dataverse Bridge

Every project uses the newest copy of `.github/workflows/dataverse-bridge.yml` on this repository's
`main` branch. A change saved there applies to every project at its next release, so try a change on
a test repository before saving it to `main`.

This repository currently belongs to `watts-j` for testing. After it moves to the maketolearn
organization, change `watts-j` to `maketolearn` in the `uses:` line of every project's short file.
