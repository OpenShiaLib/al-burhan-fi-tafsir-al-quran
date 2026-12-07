# Source QA — al-burhan-fi-tafsir-al-quran (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 119 |
| blocks | 70475 |
| source → extracted chars | 8,890,484 → 8,936,938 (-0.523% lost) |
| print page markers | 19 |
| footnote refs / bodies | 12629 / 0 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x5: اشارة
- duplicate chapter title x5: تعريف مرکز
- 3333 paragraph(s) shorter than 12 chars — check for fragments
- 5 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 12203 footnote reference(s) with no body (first: ch-003: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
