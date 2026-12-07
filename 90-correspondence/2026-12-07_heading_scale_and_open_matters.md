# Heading font and size — what was wrong, what was applied

**File:** `Annual_Report_FY2025-26_CLEAN_final.docx` · 112 pages · validation passed · rendered

---

## 1. Why the headings looked uneven

Two separate causes.

**The styles were incomplete.** Heading 4, 5 and 6 had **no font size defined at all**, so they fell back to the
document default and rendered at roughly body size. Heading 5 and 6 were **not bold**. Six heading levels carried
**five different blues**, two of them (`#2E74B5`, `#1F4D78`) Word defaults rather than RURA colours. Spacing was set
inconsistently — Heading 1 had space after but none before, Heading 2 the reverse, Heading 5 and 6 neither.

**Direct formatting overrode the styles.** Individual headings carried their own font sizes and colours, so two
headings at the same level rendered differently depending on which paragraph they were:

| Level | Sizes found in the document |
|---|---|
| Heading 1 | 28pt, 27pt, **11.5pt** |
| Heading 2 | 18pt, 16pt, **8.5pt** |
| Heading 4 | 14pt, 12pt, 10.5pt |
| Heading 5 | 12pt, plus four different colours |

Two of these were outright defects: **"Executive Summary" was a Heading 1 rendered at 11.5pt**, smaller than some
Heading 3s, and **"Conclusion" was a Heading 2 at 8.5pt — smaller than body text**.

---

## 2. The scale applied

One Tahoma scale, descending in size and weight, using RURA colours only:

| Level | Size | Weight | Colour | Space before / after |
|---|---|---|---|---|
| Heading 1 | 22 pt | Bold | RURA Blue `#004589` | 0 / 14 pt |
| Heading 2 | 16 pt | Bold | RURA Blue `#004589` | 18 / 6 pt |
| Heading 3 | 13 pt | Bold | Navy `#17365D` | 14 / 5 pt |
| Heading 4 | 11.5 pt | Bold | Navy `#17365D` | 12 / 4 pt |
| Heading 5 | 10.5 pt | Bold | Slate `#5B6573` | 10 / 3 pt |
| Heading 6 | 10 pt | Bold italic | Slate `#5B6573` | 8 / 3 pt |

**The reasoning:**

- **Three colours, not five.** Brand blue for the chapter and section levels, navy for the two numbered levels
  inside a section, slate for the two lettered levels. Colour now signals depth instead of varying at random.
- **Heading 6 is italic** because levels 5 and 6 both use letters now. Without a weight or style difference, `a.`
  inside `a.` is ambiguous. Italic separates them without adding another size.
- **All levels bold.** Heading 5 and 6 were not, which made them read as body text that happened to be coloured.
- **`keepNext` and `keepLines` on every level**, so no heading is left stranded at the foot of a page.
- Sizes step down by roughly 10–15% per level: large enough to distinguish, small enough that six levels fit
  between 22 pt and body size.

**Applied by:** redefining the six styles, then **stripping direct size, colour and font overrides from 19
headings** so they follow the styles. The **nine designed display headings were preserved** — the white-on-blue
chapter covers and sector banners keep their deliberate formatting.

---

## 3. Also fixed in this pass

The three staff charts that shared one title. Opening the images settled it — each chart states its own subject,
so no guess was needed:

| Was | Now |
|---|---|
| Figure 57: Staff Gender and Age Distribution | **Staff by Gender, FY 2024/25 and FY 2025/26** |
| Figure 58: Staff Gender and Age Distribution (2) | **Staff by Age Group, FY 2024/25 and FY 2025/26** |
| Figure 59: Staff Gender and Age Distribution (3) | **Staff by Qualification, FY 2024/25 and FY 2025/26** |

---

## 4. The two matters that remain, and how to close them

### 4.1 Financial performance — three options

The chapter is now titled "Corporate Governance and Stakeholder Engagement" and the annex no longer lists audited
financial statements, because the document contains neither. The only financial content is one line noting the
Board approved the FY 2025/26 budget review and the FY 2026/27 budget and action plan.

| Option | What it needs | Effort |
|---|---|---|
| **A. Add a short Financial Performance section** to chapter 3 | From Finance: budget approved against actual expenditure for FY 2025/26, revenue by source, and the regulatory levy collected. Three or four paragraphs and one table | Low — a day once the figures arrive |
| **B. Add the audited statements as an annex** | The signed audited financial statements for FY 2025/26 | Depends entirely on whether the audit is complete |
| **C. Point to where they are published** | One sentence in chapter 3: the Authority's audited accounts are published in [the Auditor General's report / RURA's website], with the reference | Minutes |

**Recommendation: A, with C as the fallback.** Option B is the fullest answer but ties the report's publication to
the audit timetable. Option A gives readers the financial picture without that dependency, and most regulators
publish the full statements separately in any case. If neither is possible before publication, C is still better
than silence — a reader who wonders where the finances are gets an answer.

**The ask:** write to Finance for the FY 2025/26 budget-versus-actual summary and revenue by source, and ask
whether the audited statements are signed.

### 4.2 Energy compliance and enforcement — the content does not exist anywhere

I checked whether the material was simply filed under another heading. **It is not.** Across the whole Energy
chapter there are only two passing references to compliance activity, both generic: one in the Sector Profile
describing the mandate, and one bullet about fuel-quality test results supporting inspections. There is no
inspection count, no complaint data, no enforcement action.

So this cannot be fixed by reorganising. It needs new content from the Energy department.

**To make the ask concrete,** the other four sectors answer the same three questions, and Energy should answer
them too:

| What the other sectors report | What Energy needs to supply |
|---|---|
| **Inspections** — how many, of what, where, and what was found | Inspections of electricity, petroleum and LPG operators in FY 2025/26: number, type, and outcome |
| **Complaints** — received, resolved, by category | Energy consumer complaints received and resolved during the year, by category |
| **Consumer awareness** — campaigns run and reach | Awareness activities on electricity safety, LPG safety and fuel quality |

Even a short section answering those three is enough to close the gap, and the data almost certainly exists in the
department's own records.

**Why it matters more than it did:** the harmonised structure means every other sector chapter has this section in
the same place. An empty slot is now conspicuous rather than hidden by a different layout. Energy is also the
sector where this year's figures most need an enforcement narrative — grid losses rose to 16.77% and recorded
outages rose 14.4%.

**The ask:** write to the Energy department for inspections, complaints and awareness activity for FY 2025/26.
Section 2.2.5 is ready to receive it, and once it arrives the structure is complete across all five sectors.

---
---

# Full title harmonisation — what the audit found and fixed

**7 December 2026.** 111 pages · validation passed · rendered.

## 5. The thing in the screenshot was a structural fault, not a formatting one

```
b. Subscriptions          ← level 5
   a. WASAC Group         ← level 6
```

A lettered heading nested inside another lettered heading reads as a contradiction, and no font or size change
fixes that. The underlying fault was that **"WASAC Group" appeared as a heading three times**, under Subscriptions,
under Production and Supply, and under Water Billed and Non-Revenue Water. A heading that repeats three times is
not a section — it is a label saying which operator the next paragraph is about.

**Fix: heading level 6 has been removed from the report entirely.** The seven operator headings are now bold
labels in the text, carrying no letter:

```
b. Subscriptions
WASAC Group
Urban water subscriptions rose from 263,344 in 2020/21 to 472,418…
```

The document now has **five heading levels, not six**, so the rule — numbers to level 4, letters at level 5 —
applies at exactly one lettered level. The ambiguity cannot recur.

## 6. A full audit of every heading

| Check | Before | After |
|---|---|---|
| Heading levels in use | 6 | **5** |
| Level jumps (a child more than one level below its parent) | 0 | **0** |
| Headings with identical text | 3 ("a. WASAC Group") | **0** |
| ALL-CAPS headings | 5 sector banners | **0** |
| Headings with double spaces or trailing punctuation | 1 | **0** |

**The five sector banners were in capitals** — "2.2 STATUS OF ENERGY" — while the chapter banners beside them were
in title case. Both are white-on-blue display headings, so there was no reason for them to differ. They now read
"2.2 Status of Energy", matching the chapters. Two of them also carried double spaces inside the text and were
split awkwardly across runs; both are now single-spaced and whole.

## 7. Captions and sources

| Check | Result |
|---|---|
| Captions below their exhibit | **119 of 119** — two were sitting above their image and have been moved |
| Captions in the Caption style with SEQ numbering | 119 of 119 |
| Source lines with a spaced colon ("Source : RURA") | 1, corrected |

## 8. Where the report now stands on titles

Every heading follows one rule, one type scale and one colour logic; every exhibit carries a numbered caption in
the same style, below the exhibit; and no heading text repeats anywhere in the document. The remaining open items
are the two content matters in §4 above — financial performance and the Energy compliance section — neither of
which is an editing question.
