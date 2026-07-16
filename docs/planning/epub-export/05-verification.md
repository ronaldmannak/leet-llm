# [EPUB 5/6] Extend verify_book.py with EPUB package, content, and link-integrity checks

Part of the EPUB export effort (see tracking issue). Extend
`Book/verify_book.py` so `make check` fails when the EPUB is structurally
invalid, missing required content, leaking LaTeX, or shipping broken links —
while keeping every existing PDF check intact. This issue can be developed
against the spec below in parallel with EPUB 2–4 and integrated once EPUB 4/6
lands.

## Scope

### Arguments

- [ ] Add `--epub` and `--published-epub` arguments; existing PDF arguments and
      checks stay required and unchanged. `make check` passes all of them.

### Package structure (Python `zipfile`, no new dependencies)

- [ ] `mimetype` is the **first** zip entry, stored uncompressed, containing
      exactly `application/epub+zip`.
- [ ] `META-INF/container.xml` exists and points to an existing OPF file.
- [ ] An EPUB3 navigation document is present.
- [ ] Published copy in `dist/` is byte-for-byte identical to the build copy.

### Content checks (extract XHTML from the zip, strip tags)

- [ ] The same required book text as the PDF check (share the
      `REQUIRED_PDF_TEXT` constant): "Start Here: Build an LLM Inference
      Engine", "Vector Dot Product", "Capstone Inference Engine", "Anatomy of
      One Generated Token", "Math Primer", "Complete canonical listings".
- [ ] Counts: 48 chapter anchors (`chapter-000`–`chapter-047`), 47 exercise
      callouts, 47 worked solutions, 2 appendix anchors, 49 diagram images —
      each SVG both present in the package **and** referenced from content.
- [ ] TeX-leakage scan: fail on `\begin{`, `\part{`, `\textbackslash{}`,
      `\texttt{`, or other TeX-only commands in any XHTML file.
- [ ] Images carry non-empty `alt` text.

### Link integrity

- [ ] Every internal `href` resolves to a file (and anchor, where one is
      specified) inside the package; everything else must be an absolute
      `http(s)` URL. This permanently guards the repo-relative-link rewriting
      from EPUB 2/6 against regressions.

### Optional strict validation

- [ ] If an `epubcheck` binary is on `PATH`, run it and hard-fail on errors;
      if absent, print a warning and continue. (The repository currently has
      no CI, so this stays a local-optional check; revisit as a required step
      if CI is added.)

## Acceptance criteria

- `make check` verifies manuscript, TeX, log, PDF, published PDF, EPUB, and
  published EPUB in one run, and its success summary reports the EPUB counts
  alongside the existing PDF counts.
- Deliberately corrupting the EPUB (dropping a diagram, injecting `\begin{`,
  breaking an internal link, reordering the zip so `mimetype` isn't first)
  makes `make check` fail with a specific message — demonstrate at least the
  first three in the PR.
- All existing PDF checks still pass unmodified.

## Dependencies

Spec-parallel with EPUB 2–4; end-to-end integration requires EPUB 4/6.
