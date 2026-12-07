# Maintaining the academic website

This website is built with Jekyll and al-folio. You can make normal updates through GitHub in your browser; no terminal or Git commands are needed.

## GitHub Pages setup

Open the repository's [Pages settings](https://github.com/quirky-mathphysicist/quirky-mathphysicist.github.io/settings/pages). Under **Build and deployment**, keep **Source** set to **GitHub Actions**. The deployment workflow builds the site and publishes it automatically.

## Replacing your CV

The CV page uses `assets/pdf/Academic_CV.pdf`. Upload a replacement with the same filename so the existing download and preview continue to work.

## Teaching page

The Teaching page contains short module descriptions and has no module-PDF resource areas. To change module descriptions, edit `_data/teaching.yml`.

The SALT Final 2026 presentation has its own upload area:

`assets/pdf/teaching-talks/SALT-Swansea-2026/`

You can upload the original PowerPoint (`.pptx`), a PDF export, or both. The Teaching page lists either file type and embeds a preview when a PDF is present.

## Research talk PDF

The Wales Mathematics Colloquium presentation has its own folder:

`assets/pdf/talks/noncommutative-morse-theory-wales-mathematics-colloquium-may-2026/`

Upload its PDF there. The Talks page lists and previews PDFs in that folder.

## Thesis PDF

Upload the final, shareable thesis PDF into `assets/pdf/thesis/`. The Thesis page automatically lists the file and embeds the first PDF. Check university repository rules, copyright and any embargo before publishing it.

## Publications and paper PDFs

Add verified BibTeX entries to `_bibliography/papers.bib`. Upload permitted paper PDFs to `assets/pdf/papers/`. In the BibTeX entry, use a path relative to `assets/pdf/`, for example `pdf = {papers/my-research-paper.pdf}`.

## Uploading a file with GitHub in your browser

1. Open the repository and navigate to the exact folder.
2. Select **Add file → Upload files**.
3. Drag the PDF or PowerPoint into the upload area.
4. Check the filename and destination.
5. Select **Commit changes**.

A change committed to `main` triggers the **Deploy site** workflow. You do not need to publish manually or edit the `gh-pages` branch.

## Public files and permissions

The repository is public, so uploaded files can be accessed by anyone. Do not upload student work, marks, personal data, internal course documents, confidential material, embargoed thesis files or manuscripts you are not permitted to distribute.
