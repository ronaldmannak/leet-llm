# [EPUB 4/6] Pandoc EPUB build: Makefile targets, epub.css, metadata, math, deterministic output

Part of the EPUB export effort (see tracking issue). Wire the EPUB manuscript
(EPUB 2/6) and SVG diagrams (EPUB 3/6) into `Book/Makefile` so `make book`
publishes both artifacts, and settle the two release-blocking decisions this
issue owns: **math rendering** and **cover**.

## Scope

### Makefile

- [ ] Variables: `EPUB := $(BUILD_DIR)/$(BOOK_NAME).epub`,
      `EPUB_MANUSCRIPT := $(BUILD_DIR)/manuscript.epub.md`, and an
      `EPUB_ASSETS` directory variable for `build/epub-assets/`.
- [ ] `make epub` builds the EPUB alone; `make book` builds and copies **both**
      `../dist/$(BOOK_NAME).pdf` and `../dist/$(BOOK_NAME).epub`.
- [ ] `make sample-epub` (chapter `001` only) from the start — CSS and diagram
      iteration is exactly where a fast loop pays off, and it mirrors the
      existing `sample` target cheaply.
- [ ] `make clean` already removes `build/`; confirm EPUB assets live under it.
- [ ] EPUB manuscript dependencies mirror `$(MANUSCRIPT)`'s (lesson READMEs,
      exercise/solution sources, solution notes, appendices, frontmatter).

### Pandoc conversion

- [ ] `--to epub3` with `--mathml` for the `$`/`$$` math used across all 47
      course chapters. MathML is the EPUB3 baseline and renders in Apple Books;
      record in `Book/README.md` which readers were tested and note
      `--webtex` (prerendered images) as the documented fallback if a target
      reader can't render MathML.
- [ ] Split level / top-level division so parts and chapters land correctly in
      the spine and TOC (part headings as nav sections, one XHTML file per
      chapter).
- [ ] Syntax highlighting consistent with the PDF's `tango` style.
- [ ] Metadata: reuse `Book/metadata.yaml` for title/subtitle/author/date/lang.
      Note the file also carries LaTeX-only keys (`documentclass`,
      `classoption`, `geometry`, `colorlinks`…) — either confirm Pandoc's EPUB
      writer ignores them cleanly or split shared vs. PDF-only metadata. Add
      EPUB-only fields as needed: `identifier`, `publisher`, `rights`,
      `cover-image`.
- [ ] Cover: decide generated vs. hand-authored before the first published
      EPUB (Apple Books shows a generic tile without one). A simple generated
      SVG/PNG title cover is acceptable for v1.

### Stylesheet

- [ ] `Book/epub.css` styling the semantic classes from EPUB 2/6 (`callout`,
      `hint`, `exercise`, `solution-strategy`, `invariant`, `pitfall`,
      `implementation-point`, `reading-guide`, `chapter-focus`) using the PDF
      palette; code blocks with wrapping/overflow that survives narrow screens
      (long Swift and Metal listings are the stress case); figures constrained
      to viewport width; readable tables; part-opening pages.
- [ ] Conservative CSS only: no fixed positioning, no JS, degrade gracefully
      where readers ignore styles; sane behavior in dark mode.

### Reproducibility

- [ ] EPUB zip output embeds timestamps, so identical content otherwise
      produces different bytes on every rebuild — bad for a committed
      `dist/` artifact. Set `SOURCE_DATE_EPOCH` in the Makefile (e.g. from
      `git log -1 --format=%ct`) so rebuilds without content changes are
      byte-stable, and verify Pandoc honors it.

## Acceptance criteria

- `make book` publishes both artifacts into `dist/`; `make epub` and
  `make sample-epub` work standalone; the PDF path is untouched.
- The chapter-001 sample EPUB opens in Apple Books and one browser-based reader
  with rendered math, a styled callout of each kind, a diagram, and a wrapped
  Metal listing.
- Building the EPUB requires only Python 3 and Pandoc (no LaTeX toolchain).
- Two consecutive `make epub` runs with no source changes produce byte-identical
  files.

## Dependencies

Requires EPUB 2/6 and 3/6. Blocks end-to-end integration of EPUB 5/6 and 6/6.
