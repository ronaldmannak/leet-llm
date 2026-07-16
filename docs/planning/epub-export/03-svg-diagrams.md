# [EPUB 3/6] SVG diagram generation for EPUB (reuse flowchart parser and layout)

Part of the EPUB export effort (see tracking issue). Emit the book's 49
flowchart diagrams as SVG for the EPUB, reusing the existing Mermaid-subset
parser and layout math so EPUB diagrams match the PDF's TikZ diagrams
conceptually and visually.

## Context

`generate_book.py` already parses the curriculum's Mermaid flowchart subset
(`parse_flowchart`, `flowchart_levels`) and computes node coordinates
(`HORIZONTAL_LEVEL_SPACING`, `VERTICAL_GROUP_SPACING`, `VERTICAL_LEVEL_SPACING`,
readability guard `MAXIMUM_HORIZONTAL_DIAGRAM_ASPECT_RATIO`) before handing off
to `tikz_flowchart()`. Only the final emission step is TikZ-specific. The PDF
palette lives in `Book/preamble.tex`: LeetInk `#17212B`, LeetBlue `#2E668F`,
LeetBlueSoft `#E8F2F8`, LeetGold `#9A6915`, LeetGoldSoft `#FBF2DE`.

## Scope

- [ ] Add an SVG emitter that consumes the same `Flowchart` + level/coordinate
      data as `tikz_flowchart()`: rounded rectangles for nodes, diamonds for
      decisions, arrowhead edges, white-backed edge labels, curved routing for
      back-edges (mirroring the `bend left` case), using the PDF palette.
- [ ] Handle label line breaks (`\n` in Mermaid labels) and wrap long labels to
      roughly match the TikZ `text width` behavior; include the subscript-digit
      handling that `tex_diagram_label()` performs for the PDF.
- [ ] Write files to `Book/build/epub-assets/diagrams/<identifier>.svg` and
      have the EPUB renderer reference them as Markdown images with the
      existing caption text and a `{#fig:<identifier>}` anchor.
- [ ] Alt text: the figure caption, plus a short textual edge summary
      (e.g. "A to B, B to C when converged") where practical, for
      accessibility.
- [ ] Deterministic output: stable element ordering and no timestamps, so
      rebuilds produce identical SVG bytes.
- [ ] Reuse the aspect-ratio readability guard so an unreadably wide layout
      fails generation just as it fails PDF verification today.

## Acceptance criteria

- Full-book EPUB generation produces exactly 49 SVG files, all referenced from
  the manuscript.
- A representative sample (e.g. one LR flowchart, one TD flowchart, one with a
  decision diamond and labeled edges, one with a back-edge) is attached to the
  PR for visual review next to the PDF rendering.
- SVGs are self-contained (no external fonts or scripts — Pandoc must be able
  to package them directly and readers render them offline).
- Regenerating without source changes produces byte-identical SVGs.

## Out of scope

- EPUB packaging and figure CSS (EPUB 4/6).

## Dependencies

Requires EPUB 1/6 (renderer interface). Parallel with EPUB 2/6.
