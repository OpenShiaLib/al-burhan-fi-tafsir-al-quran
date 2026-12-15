# Source QA — al-burhan-fi-tafsir-al-quran (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 119 |
| blocks | 59463 |
| source → extracted chars | 8,889,676 → 8,936,578 (0.0% lost) |
| print page markers | 19 |
| footnote refs / bodies | 0 / 0 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x5: تعريف مرکز
- 1764 junk paragraph(s) ('-', 'Unknown', ...)
- 2379 paragraph(s) shorter than 12 chars — check for fragments
- 5 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
