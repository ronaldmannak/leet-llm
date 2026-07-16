# [EPUB 6/6] Documentation, release workflow, and first published EPUB

Part of the EPUB export effort (see tracking issue). Final integration issue:
document the new pipeline, run the manual reader pass, and publish the first
`dist/LeetLLM-Companion.epub`.

## Scope

### Documentation

- [ ] `Book/README.md`: document `make book`, `make epub`, `make sample-epub`,
      and `make check`; split the requirements by artifact (PDF: Pandoc,
      LuaLaTeX, latexmk, Ghostscript; EPUB: Pandoc only); describe the two
      published artifacts and the math-rendering choice with tested readers
      (from EPUB 4/6); state that the committed EPUB follows the same
      regenerate-and-commit policy as the PDF.
- [ ] Root `README.md`, "Companion book" section: it currently offers only the
      545-page PDF — add the EPUB download link and a one-line note on when to
      prefer which format. Check for any other spot that mentions the PDF
      artifact alone.

### Manual reader pass (release gate)

- [ ] Apple Books **and** at least one browser-based reader, full book:
      - TOC shows parts, 48 chapters, and both appendices in order
      - Math renders in a math-heavy chapter (e.g. softmax, RoPE)
      - Diagrams are sharp and legible, including the widest LR flowchart
      - Representative long Swift **and** Metal listings wrap acceptably on a
        phone-sized viewport
      - Each callout kind is visually distinct and readable
      - Internal links (appendix references, chapter anchors) navigate
        correctly
- [ ] Record the checklist results in the PR.

### Publish

- [ ] Regenerate and commit `dist/LeetLLM-Companion.epub` (and the PDF if
      shared-content changes moved it).
- [ ] `make check` green on the exact committed artifacts.

## Acceptance criteria

- A reader following only `Book/README.md` can build both artifacts from a
  clean checkout.
- `dist/` contains both published artifacts, verified and byte-identical to a
  fresh build.
- Reader-pass checklist completed and recorded.

## Dependencies

Requires EPUB 1–5.
