# [EPUB] Publish the companion book as EPUB alongside the PDF (tracking issue)

Extend the book pipeline so `make book` publishes both `dist/LeetLLM-Companion.pdf`
and `dist/LeetLLM-Companion.epub` from the same curriculum sources in `Problems/`,
`Sources/LeetLLMExercises/`, and `Sources/LeetLLMSolutions/` — without changing the
curriculum source of truth or destabilizing the existing PDF output.

## Architecture

- `Book/generate_book.py` gains a `--format {pdf,epub}` option behind a renderer
  interface. Chapter assembly stays shared; only format-sensitive constructs
  (callouts, diagrams, parts, appendix markers, page breaks, escaping) branch.
- EPUB mode emits portable Markdown/HTML (semantic fenced divs, SVG diagrams,
  rewritten links) instead of raw LaTeX/TikZ.
- Pandoc converts the EPUB manuscript to EPUB3 with a dedicated stylesheet and
  MathML math.
- `Book/verify_book.py` gains EPUB structural, content-count, TeX-leakage, and
  link-integrity checks; `make check` verifies both artifacts.

## Sub-issues

- [ ] EPUB 1/6 — Refactor `generate_book.py` behind a format-renderer interface (pure refactor, PDF unchanged)
- [ ] EPUB 2/6 — EPUB manuscript renderer: portable callouts, escaping, link rewriting, frontmatter
- [ ] EPUB 3/6 — SVG diagram generation for EPUB (reuse flowchart parser and layout)
- [ ] EPUB 4/6 — Pandoc EPUB build: Makefile targets, `epub.css`, metadata, math, deterministic output
- [ ] EPUB 5/6 — Extend `verify_book.py` with EPUB package, content, and link-integrity checks
- [ ] EPUB 6/6 — Documentation, release workflow, and first published EPUB

Dependencies: 1 blocks 2 and 3; 2 and 3 are parallel; 4 needs 2 + 3;
5 can be developed against its spec in parallel and integrates after 4;
6 is last.

## Acceptance criteria (whole effort)

- `make book` publishes both PDF and EPUB into `dist/`; `make epub` rebuilds only
  the EPUB; `make check` verifies manuscript, PDF, EPUB, and both published copies.
- The EPUB opens in Apple Books and at least one browser-based reader with
  readable chapters, math, diagrams, code listings, callouts, and working
  internal links.
- The generated PDF manuscript is unchanged except for intentional shared-content
  changes (the renderer refactor itself is output-identical).
- No raw LaTeX (`\begin{...}`, `\part{`, `tex_escape` artifacts) appears in the
  EPUB content.

## Risks and mitigations

- **Raw LaTeX leakage into EPUB** — all format-specific constructs live behind
  the renderer interface; verification scans EPUB XHTML for TeX-only commands.
- **Math rendering across readers** — MathML is the EPUB3 baseline (Apple Books
  renders it); issue 4 records the tested readers and the fallback option.
- **Broken internal links** — chapter READMEs contain repo-relative links
  (`../../Sources/...`) that must be rewritten for EPUB; verification checks
  every internal href resolves inside the package.
- **Diagram fidelity** — SVG reuses the existing parser and layout math;
  representative diagrams are snapshotted during review.
- **Reader-specific CSS behavior** — conservative styling, no fixed positioning,
  manual pass in multiple readers before publishing.
- **Long code listings on small screens** — wrapping/overflow set in `epub.css`,
  representative Swift and Metal listings verified manually.
