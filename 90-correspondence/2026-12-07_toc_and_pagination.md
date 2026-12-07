# Charts in the List of Figures, and page numbering

**7 December 2026** · 107 pages rendered · validation passed

---

## 1. The chart in the List of Figures — my error, now fixed

**Cause.** A `TOC \c "Figure"` field builds the List of Figures by copying the *whole content* of each
Caption-styled paragraph. Three caption paragraphs contained **both the caption text and the image itself**, so
when Word rebuilt the list it copied the chart in along with the words.

This was introduced by me. In an earlier pass I restyled six figure captions from body text to the Caption style so
they would appear in the List of Figures. Three of those paragraphs held the image in the same paragraph as the
caption, which I did not check.

| Paragraph | What was wrong | Fix |
|---|---|---|
| Figure 11: Trend in Fixed Telephone Voice Traffic | Caption and chart in one paragraph | Chart split into its own paragraph above the caption |
| Figure 55: Radiation Inspections by District | The chart appeared **twice** — once in the body, once inside the caption | Duplicate removed from the caption |
| (untitled) | An image-only paragraph was styled as a Caption, so it entered the list as a blank entry | Restyled to body text |

**Verified:** zero caption paragraphs now contain an image.

## 2. Text inside the table of contents — checked

All three field ranges were examined directly. The contents list holds 54 paragraphs, the List of Figures 63, the
List of Tables 44 — **all of them entries, no stray text and no images**.

The one remaining issue is the stale entries noted previously: the contents still lists "Outlook and Priorities",
"Sector priorities" and "Conclusion". Those are cached field results from before the sections were cut, and they
disappear when the fields are refreshed.

## 3. Page numbering — the convention applied

**Before:** the front matter was numbered "Page 1" to "Page 7"; **the entire body and annex had no page number at
all**, because the second section pointed at an empty footer.

**Now, the standard scholarly and institutional convention:**

| Part | Numbering | Why |
|---|---|---|
| Cover | none shown | The full-bleed cover carries no furniture |
| Contents, List of Figures, List of Tables, Acronyms | **i, ii, iii …** (lower roman) | Preliminaries are numbered separately so that adding or removing a page of front matter — one more figure in the list, say — does not repaginate the whole report |
| Main report and annex | **1, 2, 3 …** (arabic, restarting at 1) | The body is the document people cite, so page 1 is where the report proper begins |

The annex **continues the arabic sequence** rather than restarting as A-1, A-2. Both are defensible; continuous
numbering is simpler for the contents page and for cross-references, and it is what the report's own contents
field expects.

The running header and footer are now shared by both sections, so **every page carries a number** and the same
header. Previously the body had neither.

## 4. Also found: "Draft" was in the running header of every page

The header read **"Draft Annual Report |FY 2025–2026"** on all 107 pages. It now reads **"Annual Report |
FY 2025–2026"** — and the missing space before "FY" is closed.

This is the same fault as the word "draft" that was in the table of contents, and it would have been on every page
of a printed final report.

---

## 5. What this changes for the DG email

**The page numbers quoted in the draft email are no longer right.** With the front matter in roman, the body now
starts at page 1 and the numbers run lower than the physical sheet count.

In this render the body and annex run **1 to 97**, with the **annex beginning at page 90**. Word paginates
slightly differently, so the figures must be read off Word after:

1. Opening the file,
2. Pressing **Ctrl+A then F9** to rebuild the contents, List of Figures and List of Tables,
3. Reading the page number on the Annexes divider and on the last page.

Give me those two numbers and I will correct the email. Until then it should not be sent with "98" and "99" in it.
