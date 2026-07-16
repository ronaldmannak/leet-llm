# EPUB export — GitHub issue drafts

Issues are currently disabled on this repository, so the EPUB export plan is
staged here as ready-to-file issue drafts. To use them:

1. Enable Issues: repository **Settings → General → Features → Issues**.
2. File `00-tracking-issue.md` first, then `01` through `06` in order,
   using each file's H1 as the issue title and the rest as the body.
3. Add issues 1–6 as sub-issues of the tracking issue, and fix up the
   `EPUB n/6` cross-references with the real issue numbers.

Dependency shape (what can run in parallel):

```
01 renderer refactor ──┬── 02 EPUB manuscript renderer ──┬── 04 Pandoc build ── 06 docs + release
                       └── 03 SVG diagrams ──────────────┘        │
                                    05 verification ──────────────┘
                                    (spec-parallel; end-to-end needs 04)
```

Issues 02 and 03 can be implemented in parallel once 01 lands. Issue 05 can be
written against its spec in parallel with 02–04 and integrated when 04 lands.
