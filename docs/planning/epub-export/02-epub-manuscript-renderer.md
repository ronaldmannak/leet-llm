# [EPUB 2/6] EPUB manuscript renderer: portable callouts, escaping, link rewriting, frontmatter

Part of the EPUB export effort (see tracking issue). Add the EPUB renderer to
`Book/generate_book.py` so `--format epub` emits a portable Markdown manuscript
with no raw LaTeX, ready for Pandoc EPUB3 conversion (EPUB 4/6).

## Scope

### Portable block constructs

- [ ] Implement an `EPUBRenderer` (interface from EPUB 1/6) emitting Pandoc
      fenced divs with semantic classes: `callout` as the shared base plus
      `hint`, `exercise`, `solution-strategy`, `invariant`, `pitfall`,
      `implementation-point`, `reading-guide`, and `chapter-focus`. Include the
      callout title (e.g. "Common failure mode") as visible content, not just a
      class, so the EPUB degrades gracefully in readers that ignore CSS.
- [ ] Part markers → unnumbered top-level headings (with stable anchors) that
      Pandoc places correctly in the EPUB nav/TOC; the appendix marker → a
      "Reference" part heading. Keep the existing `{#chapter-XXX}` and
      `{#appendix-...}` anchors.
- [ ] Section separators: drop `\clearpage`; chapter file splits come from
      Pandoc's split level (EPUB 4/6).
- [ ] Code map: Markdown list with inline code instead of raw
      `\begin{itemize}` / `\textbf{\texttt{...}}`.
- [ ] Escaping: Markdown-appropriate escaping for prose and code paths. No
      `\&`, `\_`, or `\textbackslash{}` artifacts may appear (solution notes
      and Metal/Swift file paths are the high-risk inputs).

### Link rewriting (required — chapter READMEs are full of repo-relative links)

- [ ] Rewrite repo-relative links like
      `[P001VectorDotExercise.swift](../../Sources/LeetLLMExercises/...)` to
      absolute GitHub blob URLs. Left as-is they become broken hrefs that fail
      `epubcheck` (RSC-007).
- [ ] Links to `docs/ONE-TOKEN.md` and `docs/MATH-PRIMER.md` become internal
      `#appendix-...` anchors when the appendices are included (full book);
      otherwise GitHub URLs.

### Frontmatter

- [ ] Render the `chapterfocus` box via the renderer.
- [ ] Replace the PDF-specific closing paragraph of `frontmatter.md` ("The PDF
      is vector-first. Equations are typeset by LaTeX and curriculum flowcharts
      are translated to TikZ…") with format-appropriate wording per output.

### Invariants

- [ ] Full-book generation in EPUB mode passes the format-independent
      invariants from EPUB 1/6: 48 readable chapters, 47 exercise sections,
      47 worked solutions, 49 diagrams, 2 appendices.

## Acceptance criteria

- `python3 generate_book.py --format epub --output build/manuscript.epub.md`
  succeeds for chapter `001` alone and for the full book.
- The EPUB manuscript contains no `\begin{`, `\part{`, `\clearpage`,
  `\textbackslash`, or `\texttt{` (add a temporary grep to the PR description;
  the durable check lands in EPUB 5/6).
- Default `--format pdf` output is byte-identical to before this change.
- Every link in the EPUB manuscript is either an internal anchor that exists or
  an absolute `https://` URL.

## Out of scope

- Diagram SVG emission (EPUB 3/6) — this issue may leave a clearly marked
  placeholder call into the diagram renderer.
- Pandoc conversion, CSS, math flags (EPUB 4/6).

## Dependencies

Requires EPUB 1/6. Parallel with EPUB 3/6.
