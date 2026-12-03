# Om Prakash — Academic Homepage

Minimal, responsive academic homepage for GitHub Pages. No build system is required.

## Publish / update on GitHub Pages

1. Extract this ZIP.
2. Upload the **contents** of `om-prakash-academic-site` to the root of your repository named `YOUR-USERNAME.github.io`.
3. If GitHub asks, choose **Commit changes**. Existing files with the same names will be updated.
4. In Settings → Pages, use Deploy from a branch → `main` → `/ (root)`.
5. Visit `https://YOUR-USERNAME.github.io/`.

## Update publications

Edit `data/publications.json`. Each entry supports `year`, `type`, `title`, `authors`, `venue`, `dblp`, `paper`, `doi`, and `bibtex`. Remove a link field if you do not have a verified URL. The list is rendered automatically.

The initial list was populated from the supplied DBLP profile: https://dblp.org/pid/06/8718-2.html. The 2025 FSTTCS paper links to its arXiv preprint and LIPIcs DOI. Please verify all author names and bibliographic details before treating the page as final.

## Add talks, slides and videos

Edit `data/talks.json`. Example entry:

```json
[
  {
    "year": 2025,
    "type": "Conference presentation",
    "title": "Talk title",
    "event": "Conference or seminar name",
    "location": "City / online",
    "description": "Optional short description",
    "slides": "talks/my-slides.pdf",
    "video": "https://www.youtube.com/watch?v=VIDEO_ID",
    "abstract": "https://example.org/abstract"
  }
]
```

Create a `talks/` folder in the repository and upload the PDF there. Use a relative path such as `talks/my-slides.pdf`. For YouTube, use the normal watch URL; the website displays it as a link.

## Important

- The initial talks list is based on the supplied Google Sites Publications and Talks page. Dates and recordings were not stated there. Two IIT Madras presentation links are included as supplied by that page. The IMSc talk has no slide or video link listed. The FSTTCS presentation is listed, but a separate slide-deck URL was not available in the page text.
- Replace the CV link with a current public PDF when ready.
- Check institutional designation, department, email addresses and course list before public release.
- Preview by serving the folder with a local web server (e.g. `python -m http.server`) because browser `fetch()` does not load JSON files reliably from a `file://` URL.


## Recent homepage edits

- Research interests are limited to computational complexity (especially algebraic complexity) and combinatorics (especially graph polynomials).
- Galgotias University has been removed from the academic background timeline.
- YouTube links in `data/talks.json` are automatically embedded in the Talks section. Add the verified YouTube URL to the `video` field for the IMSc talk, “A Characterization of the Exponential Series”.
