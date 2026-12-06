# Releasing and archiving on Zenodo

A Zenodo DOI turns a release into a **permanent, public, citable record**. Its
files can never be changed or deleted; its metadata (authors, description,
license, links) can still be edited after publishing. Work through this list
before tagging the first version.

Releases are uploaded to Zenodo **by hand**, not through Zenodo's GitHub
integration: Zenodo does not read `CITATION.cff` here, so its upload form is
filled in from that file (see [Uploading to Zenodo](#uploading-to-zenodo)).
The advantage is that the DOI can be reserved before publishing, so the
archived release already contains its own DOI. Items come from the FAIR review of 2 November 2026 (section numbers
refer to that review) plus items found while addressing it.

Legend: ✅ done in the repository · 👤 needs the author · 🏛️ needs the
supervisor, LSU or the sponsor

## Before the first release (v1.0.0)

### Decisions and permissions

- [ ] 🏛️ **License (§4.1).** Confirm with LSU and the sponsor (MIT and
  BSD-3-Clause are common). Then add `LICENSE`, add `license: <SPDX id>` to
  `CITATION.cff`, and update the *License* section of the README. The same
  license is chosen on the Zenodo form. Without it the permanent record
  carries no license.
- [ ] 🏛️ **Repository ownership (§8.1).** If the repository moves to the LSU
  or lab GitHub organization, do it **before** tagging, then update
  `repository-code` in `CITATION.cff` and the `repository` URL in
  `chirp-control-web/package.json`, so the archived copy links to the final
  location. If the repository stays private, remove `repository-code` instead:
  readers of the record could not open the link.
- [ ] 🏛️ **Site coordinates (§8.2).** ✅ Removed from code and screenshots
  (default is now Baton Rouge, LA). Restore the real site only if CPRA agrees.
- [ ] 🏛️ **CPRA logo (§8.3).** ✅ Removed from the web app and screenshots.
  Restore `chirp-control-web/src/assets/CPRA-LOGO.jpg` (see git history) and
  the `SideNavBar` mark only if CPRA grants permission.
- [x] ✅ **Other third-party images.** Reviewed by the author:
  - `chirp_control/assets/erosion.jpg` is the projected land-loss map from
    CPRA's Coastal Master Plan. Kept as is for now.
  - `chirp_control/assets/radar-sonar.svg` and
    `chirp-control-web/src/assets/radar-sonar.svg`: confirmed fine to use.
- [x] ✅ **Photos (§8.4).** `chirp_control/assets/system-being-used.jpeg` shows
  two identifiable people; both have consented to its publication.
  GPS coordinates and camera metadata were stripped from this photo and from
  `field-deployment.jpeg`; both embedded the field-site location.
- [x] ✅ **Example report (§8.5).** Checked: it is a settling-column test with
  no site name and empty notes. It predates 1.0.0. Regenerate it after
  deploying 1.0.0 so it shows the Processing and Acquisition sections.
  When you regenerate it, keep it small: the current file is 29 MB, over half
  of the archive.
- [x] ✅ **Stray files (§8.6).** Removed, and `.gitignore` updated so they
  can't come back. The FAIR review PDF and the npm lockfile were removed too;
  pnpm (`pnpm-lock.yaml`) is the only package manager for the web app.
- [x] ✅ **Support address.** The "Contact HQ" link to
  `support@chirpsonar.com`, a domain the project does not own, was removed
  from both apps' Settings screens (and the mobile app's `url_launcher`
  dependency with it). The App Version row there now shows the real version
  instead of a hard-coded `v0.0.1`.
- [ ] 👤 **Git history.** A Zenodo release archives only the tagged snapshot,
  but the GitHub repository keeps every past commit. Still in the history:
  the site coordinates (29.7977, −93.3251; first in `3e47b84`),
  `chirp-control-web/src/assets/CPRA-LOGO.jpg`, the photos with their GPS
  metadata, and the FAIR review PDF. No credentials or AWS endpoints were
  found in the history. If these must not stay public on GitHub, rewrite the
  history (e.g. `git filter-repo`) **before** the transfer and before making
  the repository more widely known.

### Metadata

- [x] ✅ **Authors (R1.2).** All five are in `CITATION.cff` and the README
  *Authors* section: Ikaika Lee, Kevin Agrawal, Cyrus Bahman, Celalettin Emre
  Ozdemir, Navid H. Jafari.
- [ ] 👤 **ORCIDs.** Add each author's ORCID iD to `CITATION.cff`
  (`orcid: "https://orcid.org/..."`) and to the Zenodo form. Optional, but it
  links the record to their profiles.
- [x] ✅ **Funding.** CPRA is credited in the README *Funding* section. CFF
  has no funding field; CPRA is entered on the Zenodo form (step 4 below).
  - [ ] 👤 Add the award or contract number there, if there is one.
- [ ] 👤 Validate: `pip install cffconvert && cffconvert --validate`.

### Scientific choices (approved)

- [x] ✅ **Settled-depth window.** Approved: the mean of the last **30 s**
  (`SETTLED_WINDOW_S` in `bathymetry.ts`, `depth_processing.dart` and
  `chirp_bathymetry.py`, and `generate.py` for the tests). A future change
  must update all four and rerun the tests.
- [x] ✅ **PRO+ 2 blind-spot offset.** Approved: the software applies no
  correction by default, and a signed offset is applied only when entered in
  a scan's acquisition settings (README §3).

### Release mechanics

- [ ] 👤 Deploy the 1.0.0 `scan_handler.py`. The web app needs it to save
  acquisition settings.
- [ ] 👤 Regenerate the example report (above) from the deployed 1.0.0.
- [ ] 👤 All tests pass (`pnpm test`, `flutter test`, `python -m pytest`), and
  so does the GitHub Actions workflow.
- [ ] 👤 Versions match the tag: `chirp-control-web/package.json` →
  `version`, `chirp_control/pubspec.yaml` → `version` (the part before `+`),
  `chirp_control/lib/utils/config.dart` → `appVersion`, `CITATION.cff` →
  `version`.

## Uploading to Zenodo

Do these in order. Steps 1–2 put the DOI into the release before it is
archived; steps 3–5 archive exactly the tagged commit.

1. [ ] 👤 **Reserve the DOI.** On <https://zenodo.org>, sign in and click
   **New upload**. Under *Digital Object Identifier*, answer "Do you already
   have a DOI?" with **No**, then **Get a DOI now!**. Click **Save draft**.
   Keep this draft: deleting it discards the reserved DOI. This is the
   **version DOI** of 1.0.0. The **concept DOI**, which always resolves to
   the latest version, is created only when the record is published.
2. [ ] 👤 **Put the DOI and date in the repository**, then commit:
   - `CITATION.cff`: `doi: 10.5281/zenodo.NNNNNNN` (version DOI) and
     `date-released: YYYY-MM-DD`;
   - `README.md`: the DOI badge at the top (placeholder comment there) and the
     DOI in *How to cite*;
   - `CHANGELOG.md`: change "unreleased" to the date.

   Validate with `cffconvert --validate`, push, and wait for the tests to pass.
3. [ ] 👤 **Tag and build the archive** from the tag, never from the working
   folder. `git archive` includes only committed files, so `.env.local`,
   `env.json`, `node_modules/`, build output and raw scans stay out:

   ```bash
   git tag -a v1.0.0 -m "COE-CHIRP 1.0.0"
   git push origin v1.0.0
   git archive --format=zip --prefix=COE-CHIRP-1.0.0/ \
     -o COE-CHIRP-1.0.0.zip v1.0.0
   unzip -l COE-CHIRP-1.0.0.zip | less   # check: LICENSE present, nothing private
   ```

   Optionally also create a GitHub release for the tag and attach the zip.
4. [ ] 👤 **Fill in the draft from step 1.** Upload `COE-CHIRP-1.0.0.zip`,
   then copy the fields from `CITATION.cff`:

   | Zenodo field | Value |
   | ------------ | ----- |
   | Resource type | Software |
   | Title | `title` |
   | Publication date | `date-released` |
   | Creators | `authors`, in the same order, with affiliations and ORCIDs |
   | Description | `abstract`, plus a link to the README |
   | License | the license in `LICENSE` |
   | Keywords | `keywords` |
   | Version | `1.0.0` |
   | Funding | Louisiana Coastal Protection and Restoration Authority (CPRA), with the award number if any. If CPRA is not in Zenodo's funder list, name it in *Additional description*. |
   | Related works | `https://github.com/iittqq/COE-CHIRP` as *Is supplement to* (only if the repository is public); the thesis as *Is described by* once it has a DOI or URL |

   Check the preview, then **Publish**. The files can never be changed after
   this.
5. [ ] 👤 **Record the concept DOI.** The published record shows it under
   *Versions* ("Cite all versions"). Add it to the README *How to cite* and
   to `data_visualization/sample_dataset.json` (`software.doi`). Commit; it
   ships in the archive of the next version.

### Releasing a later version

1. Bump the version everywhere (list under *Release mechanics*) and add a
   CHANGELOG section.
2. Open the published record and click **New version**. That creates a draft
   linked to the same concept DOI. Reserve its DOI as in step 1.
3. Repeat steps 2–4 with the new version number. Zenodo carries over the
   previous version's metadata; update the version, date and anything that
   changed.

## Sample dataset (§6, can follow 1.0.0)

The software DOI does not cover data, and the repository contains no real scan
data. The package for a **separate Zenodo dataset record** is built by
`data_visualization/build_sample_dataset.py` from the four settling-column
runs `scan_data_7_deg_{0,6,12,18}_cm`. These are laboratory scans with no GPS
positions, and the builder refuses any scan that has positions. A draft has
been built and checked: the raw files are byte-identical to the originals, all
checksums verify, and all four NetCDF files pass CF-1.8 at the strict level.

1. [ ] 👤 Fill in every `TODO` in `data_visualization/sample_dataset.json`:
   ORCID, data license, sonar model, sediment description, and confirmation of
   the 69 cm water height. Add the software concept DOI (step 5 above).
2. [ ] 👤 Build the final package (needs the raw scans in
   `data_visualization/scans/`):
   `cd data_visualization && python build_sample_dataset.py`
   → `build/sample-dataset/COE-CHIRP-settling-column-sample-1.0.0.zip`.
   Review its `README.md` and `figures/`.
3. [ ] 👤 On Zenodo: *New upload*, upload type **Dataset**. Upload the
   **contents** of the package folder (or the zip) and copy the fields from
   `metadata/zenodo.json` (title, creators, description, keywords, license,
   related identifiers). Publish.
4. [ ] 👤 Link the two records: edit the published software record's metadata
   (no new version needed) and add the dataset DOI under *Related works* as
   *Is supplemented by*. The dataset record already lists the software as
   `isSupplementTo`. Add the dataset DOI to the README (*Repository layout*
   and *How to cite*) and to `CITATION.cff` `references`.

## Later versions

From the review's checklist, items 8–14:

- [x] ✅ Read CSV columns by header name, with validation (§5.1)
- [x] ✅ Show dropped points; settled depth by time window; signed depth change (§5.3–5.5)
- [x] ✅ Store acquisition metadata with every scan (§5.8)
- [ ] ISP records in the backend (§5.9). ✅ Interim: JSON export, and the
  README warns that records stay in the browser. A backend store needs a
  table, a Lambda and a migration like the one used for scans.
- [x] ✅ Real tests of the depth computations (R3)
- [x] ✅ Annotated CSV export and NetCDF (CF-1.8) export (§9.13)
- [ ] Sample dataset on Zenodo: ✅ package builder and checked draft; deposit pending (above)
