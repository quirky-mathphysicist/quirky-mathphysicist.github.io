# Research and academic posters

Upload shareable poster PDFs directly into this folder using GitHub's **Add file → Upload files** option. Use a lowercase `.pdf` extension and a unique filename, such as `my-research-poster.pdf`.

The [Posters page](https://quirky-mathphysicist.github.io/posters/) automatically lists PDFs from this folder, with an open link, download link and expandable PDF viewer. A filename-based title is shown if no metadata has been added.

## Add a description and presentation details

Edit [`_data/posters.yml`](https://github.com/quirky-mathphysicist/quirky-mathphysicist.github.io/blob/main/_data/posters.yml). Replace `entries: {}` with a mapping like this (illustrative example; replace all details with your own):

```yaml
entries:
  "my-research-poster.pdf":
    title: "Full title of the poster"
    authors: "Author names"
    event: "Conference or academic event"
    venue: "Institution or location"
    date: "May 2026"
    description: >-
      A brief description of the research question, mathematical methods,
      and main results presented on the poster.
```

For additional posters, add further filename keys under the same `entries:` mapping. Each key must exactly match the corresponding uploaded PDF filename, including capitalisation. All metadata fields are optional. Only upload PDFs that you have permission to share publicly.

Commit the files to `main`; the updated Posters page will appear after a successful website deployment.
