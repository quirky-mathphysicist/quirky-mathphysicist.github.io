# Maintaining the academic website

This website is built with Jekyll and al-folio, with a site-specific academic design. You do not need to use Git commands or a terminal for normal updates. The GitHub website editor and file uploader are sufficient.

## One-time GitHub Pages setup

The repository builds the complete website itself and publishes the built files using GitHub's official Pages deployment actions.

1. Open the repository's [Pages settings](https://github.com/quirky-mathphysicist/quirky-mathphysicist.github.io/settings/pages).
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save the setting if GitHub presents a Save button.

Do not select `main` or `gh-pages` as a branch source. The workflow builds the site with the correct Ruby dependencies and deploys the finished static site as a Pages artifact.

## Replacing your CV

The CV page links to:

`assets/pdf/Academic_CV.pdf`

To replace the PDF, keep the same filename and upload the new file to that exact location. The download link and embedded preview on `/cv/` will continue to work.

## Teaching page

The Teaching page contains short descriptions of the modules and teaching areas. There are intentionally no module PDF upload areas or module-resource lists.

To amend a module description, edit:

`_data/teaching.yml`

The SALT 2026 teaching presentation has its own PDF area; see below.

## Uploading the SALT Swansea 2026 teaching presentation

Upload the slides or handout as a PDF into:

`assets/pdf/teaching-talks/SALT-Swansea-2026/`

The Teaching page automatically lists the PDFs and embeds a preview of the first one. The page describes SALT as Swansea University's Academy of Learning and Teaching and links to the University's public information about the annual conference.

## Uploading a research talk PDF

Each research talk has its own folder so that a PDF appears alongside the correct event. The current Wales Mathematics Colloquium talk uses:

`assets/pdf/talks/noncommutative-morse-theory-wales-mathematics-colloquium-may-2026/`

Upload the talk's PDF into that folder. The Talks page automatically displays the file link and embeds a preview. When adding a future talk, create a matching folder for its PDF and add a corresponding event block in `_pages/talks.md`.

## Uploading your thesis

Upload the final, shareable thesis PDF into:

`assets/pdf/thesis/`

The Thesis page automatically lists the PDFs and embeds a preview of the first one. Check university repository rules, copyright and any embargo before making the thesis public.

## Adding publications and paper PDFs

Add verified BibTeX entries to:

`_bibliography/papers.bib`

For a shareable PDF, upload it to:

`assets/pdf/papers/`

In the BibTeX record, use a path relative to `assets/pdf/`, for example:

`pdf = {papers/my-research-paper.pdf}`

Add only accurate bibliographic data. Keep preprints, submitted manuscripts and published papers clearly distinguished.

## Uploading a PDF using GitHub in your browser

1. Open the repository and navigate to the exact folder listed above.
2. Select **Add file → Upload files**.
3. Drag the PDF into the upload area.
4. Check that the filename and destination folder are correct.
5. Select **Commit changes**.

When replacing a file, keep the existing filename so that links continue to work. If GitHub does not offer an overwrite option, remove the old file first and then upload the replacement with the same name.

## How publishing works

Changes pushed to the `main` branch trigger the **Deploy site** workflow. It builds the website and deploys it directly to GitHub Pages. You do not need to edit the `gh-pages` branch or run a manual deployment. A new PDF will appear after the successful deployment finishes.

Check the repository's **Actions** tab if a change does not appear on the website. The **Deploy site** workflow should finish successfully, and the deploy job should report a GitHub Pages URL.

## Public files and permissions

The repository is public. All PDFs uploaded here can be accessed by anyone. Do not upload student work, marks, personal data, internal course material, confidential documents, embargoed thesis files or manuscripts that you are not permitted to distribute.
