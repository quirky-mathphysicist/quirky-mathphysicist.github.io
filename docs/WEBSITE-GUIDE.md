# Maintaining the academic website

This website is built with Jekyll and al-folio, with a site-specific academic design. You do not need to use Git commands or a terminal for normal updates. The GitHub website editor and file uploader are sufficient.

## One-time GitHub Pages setup

The repository builds the complete website itself and publishes the built files using GitHub's official Pages deployment actions.

1. Open the repository's [Pages settings](https://github.com/quirky-mathphysicist/quirky-mathphysicist.github.io/settings/pages).
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save the setting if GitHub presents a Save button.

Do not select `main` or `gh-pages` as a branch source. The workflow builds the site with the correct Ruby dependencies and deploys the finished static site as a Pages artifact. This avoids GitHub's separate default Jekyll builder trying to load the local `al_folio_core` theme.

## Uploading or replacing your CV

The CV page currently links to:

`assets/pdf/Academic_CV.pdf`

To replace the CV, keep the same filename and upload the new PDF to that location. The download link and embedded preview on `/cv/` will continue to work without changing the page.

## Uploading teaching module PDFs

Each module has its own folder. Upload any number of PDFs to the appropriate directory. The Teaching page automatically lists all PDFs in each folder after the site is rebuilt.

- **MA-111 — Foundations of Algebra:** `assets/pdf/teaching/MA-111/`
- **MA-282 — Game Theory and Optimization:** `assets/pdf/teaching/MA-282/`
- **EGA-228 — Aerospace Control:** `assets/pdf/teaching/EGA-228/`
- **MA 142 — Mechanics and Dynamics:** `assets/pdf/teaching/MA-142/`
- **MA-212 — Groups and Rings:** `assets/pdf/teaching/MA-212/`
- **EGA-126 — Applied Mechanics (Laboratories):** `assets/pdf/teaching/EGA-126/`

Suggested file names include `MA-111-module-outline.pdf`, `MA-111-problem-sheet-01.pdf`, and `MA-111-worked-examples.pdf`. You can add multiple PDFs to a module directory.

## Uploading the SALT Swansea 2026 teaching talk

Upload the talk slides or handout as a PDF into:

`assets/pdf/teaching-talks/SALT-Swansea-2026/`

The Teaching page automatically lists the PDFs and embeds a preview of the first one. The Talks page also records SALT as a teaching presentation. The acronym and talk title have intentionally not been expanded or invented.

## Uploading research talks, conference presentations and posters

Upload PDF files into:

`assets/pdf/talks/`

The Talks & Conferences page automatically lists every PDF in that folder. Use meaningful filenames, such as `A-Quantum-of-Noncommutativity-2025-slides.pdf` or `Negative-Mass-Poster-2019.pdf`.

The event descriptions on the page come from the CV. Add or correct the talk title, event name, venue or date in `_pages/talks.md` when you have the confirmed information.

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

After the one-time Pages setup above, changes pushed to the `main` branch trigger the **Deploy site** workflow. It builds the website and deploys it directly to GitHub Pages. You do not need to edit the `gh-pages` branch or run a manual deployment. A PDF will appear in the automatic page listings after it has been committed and the deployment has completed.

Check the repository's **Actions** tab if a change does not appear on the website. The **Deploy site** workflow should finish successfully, and the deploy job should report a GitHub Pages URL.

## Public files and permissions

The repository is public. All PDFs uploaded here can be accessed by anyone. Do not upload student work, marks, personal data, internal course material, confidential documents, embargoed thesis files or manuscripts that you are not permitted to distribute.
