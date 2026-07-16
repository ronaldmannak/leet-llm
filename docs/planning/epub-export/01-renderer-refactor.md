# [EPUB 1/6] Refactor generate_book.py behind a format-renderer interface (pure refactor, PDF unchanged)

Part of the EPUB export effort (see tracking issue). This is the foundation
issue: isolate every LaTeX-specific construct in `Book/generate_book.py` behind
a renderer interface so an EPUB renderer can be added later without touching
chapter-assembly logic. **This issue changes no output** — it is a pure
refactor, reviewable by diffing the generated manuscript before and after.

## Context

`generate_book.py` emits raw LaTeX inline in more places than just callout
boxes:

- `convert_details()` → `\begin{hintbox}` for `<details>` blocks
- `exercise_section()` → `\begin{exercisebox}`
- `solution_section()` → `solutionstrategy` / `invariantbox` / `pitfallbox` /
  `implementationpoint` / `readingguide` environments, plus raw
  `\begin{itemize}` and `\textbf{\texttt{...}}` lines in the code map
- `convert_mermaid()` → TikZ figures via `tikz_flowchart()`
- `generate()` → `\part{...}`, `\appendix`, and `\clearpage` joins between
  sections
- `tex_escape()` applied to solution-note **prose**, declaration lines, and
  file paths throughout
- The full-book invariant at the end of `generate()` counts `\begin{figure}`
  occurrences and raises when the count isn't 49; `main()` reports counts the
  same way. Both are LaTeX-specific and would break any non-LaTeX mode.
- `Book/frontmatter.md` contains a raw `\begin{chapterfocus}` environment. The
  branching *mechanism* for frontmatter belongs here; EPUB-specific frontmatter
  *content* belongs in EPUB 2/6.

## Scope

- [ ] Introduce a renderer interface with methods for: text escaping, callout
      blocks (hint / exercise / solution-strategy / invariant / pitfall /
      implementation-point / reading-guide / chapter-focus), the code-map list,
      diagrams (takes the parsed `Flowchart`), part markers, the appendix
      marker, and section separators (the current `\clearpage` join).
- [ ] Implement a `LaTeXRenderer` that reproduces current behavior exactly,
      including `tex_escape` as its escaping method.
- [ ] Escaping is **owned by the renderer** — no direct `tex_escape()` calls
      from shared assembly code.
- [ ] Add `--format {pdf,epub}` to the CLI, defaulting to `pdf`. `--format
      epub` exits with a clear "not implemented yet" error until EPUB 2/6.
- [ ] Make the full-book invariants format-independent: count diagrams from
      parsed `Flowchart` objects (or a renderer-reported count), not by
      scanning output for `\begin{figure}`. Same for counts printed by
      `main()`.
- [ ] Route `frontmatter.md` through the renderer path so its format-specific
      constructs have a branching point.

## Acceptance criteria

- `python3 generate_book.py --output build/manuscript.md` produces a manuscript
  **byte-identical** to the pre-refactor output (demonstrate in the PR, e.g.
  with a before/after diff).
- `make book` and `make check` pass unchanged.
- No function outside the LaTeX renderer emits a backslash escape or
  `\begin{...}` string.

## Out of scope

- The EPUB renderer, link rewriting, frontmatter copy changes (EPUB 2/6).
- SVG diagrams (EPUB 3/6).

## Dependencies

None — this unblocks EPUB 2/6 and 3/6.
