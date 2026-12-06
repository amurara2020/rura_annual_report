# Final cleanup — change log

**Input:** `Annual_Report_FY2025_2026_-_Final.docx`
**Output:** `Annual_Report_FY2025-26_CLEAN.docx`
**Date:** 6 December 2026 · Data Analytics Team

**Result:** 17,377 → **16,811 words** · 119 pages · structure, images, tables and numbering intact ·
XSD validation passed · rendered and checked.

---

## 1. Corrections

| # | Change | Why |
|---|---|---|
| 1 | "the first quarter of **2025/25**" → "the fourth quarter of **2024/25**" | Typo |
| 2 | Used international bandwidth **283,607 → 345,864 Mbps (▲22.0%)** replaced with **285,720 → 379,980 Mbps (▲33.0%)** in all four places: at-a-glance card, §2.1.4 narrative, Figure 20 caption, statistical annex | The published ICT Sector Statistics Report for **Q2 2026** — same reference date as this report — gives 285.7 → 379.9 Gbps. The Q1 2026 report records 351,015 Mbps at March 2026, already above the figure the report gave for June. Equipped bandwidth matched exactly; only the *used* series was wrong, consistent with a unit error when the quarterly series moved from Mbps to Gbps |
| 3 | "The energy priorities are stated in the challenges paragraph reproduced in **chapter 7 (Energy)**…" → "**In the coming financial year, the Authority will prioritise** accelerating…" | The report has five chapters. There is no chapter 7. The priorities are now stated directly instead of pointing elsewhere |

## 2. Removals — placeholders and drafting language

| # | Removed | Where |
|---|---|---|
| 4 | **"SOURCE TO CONFIRM"** ×2 | Table 43 source (annex); transport complaints source (§2.4.5) |
| 5 | **"reported in the draft"** ×3 | Chapter 4 heading, the table of contents, and the chapter contents list |
| 6 | **"as reported in the draft"** | Annex, statistical tables introduction |
| 7 | **"(cached data of the draft charts)"**, and "Several **draft** chart series mix" → "Some series mix" | Table 41 source |

"SOURCE TO CONFIRM" in a published national report states that the Authority printed a figure it had not finished
verifying. "The draft" appeared in the table of contents, on the second page.

## 3. Stopped promising content the report does not contain

| # | Change | Why |
|---|---|---|
| 8 | Chapter 3 retitled **"Corporate Governance and Stakeholder Engagement"** (heading and TOC) | The chapter contained no financial performance section |
| 9 | Removed **"Audited financial statements"** and **"Indicator definitions"** from the Annexes contents list | Neither section exists |
| 10 | Removed **"Priorities with targets and dates"** and **"Regulatory agenda"** from the Chapter 4 contents list | Neither section exists |

A reader who checks a contents list and finds nothing loses confidence in the rest. These lines now match the
document. **Adding the content instead remains open — see §7.**

## 4. Summarisation

| # | Change | Saved |
|---|---|---|
| 11 | **Conclusion** reduced to its opening and "Looking ahead" paragraphs; the six sector paragraphs removed | **331 words** |
| 12 | **Water §2.3.5.2.2** faecal sludge projections condensed from five paragraphs to two | **~130 words** |
| 13 | **Water §2.3.5.1.5** three "effects of undersized mains" bullets merged into one sentence | **~60 words** |

On 11: the Conclusion restated the Executive Summary sector by sector. A reader who reads only the summary and the
conclusion was getting the same text twice. Every figure removed still appears in its own sector chapter.

On 12 and 13: the findings are retained in full — 12% treatment coverage, 783,000 m³ untreated by June 2029, both
qualifications on the projection. What went was repetition of the same point in successive paragraphs.

## 5. Consistency

| # | Change |
|---|---|
| 14 | "ABOUT THE RWANDA UTILITIES REGULATORY AUTHORITY" → "About the Rwanda Utilities Regulatory Authority" (heading and TOC) |
| 15 | "CONCLUSION" → "Conclusion" (heading and TOC) |

## 6. Addition

| # | Change | Why |
|---|---|---|
| 16 | A **note on sources** added at the end of the Executive Summary: all data is from RURA operator returns, licensing records and inspection registers for the year ended 30 June 2026 unless an exhibit states otherwise | 145 exhibits carried 32 source lines. This covers the majority in one sentence and leaves only genuinely external exhibits to cite individually |

---

## 7. Not done — these need a decision or content

| Item | Status |
|---|---|
| **Financial statements** | The chapter title and annex line no longer promise them. Whether the report should *carry* them is a management decision. If yes, both need restoring |
| **Indicator definitions annex** | Removed from the contents list. The project holds a 16-indicator dictionary with definitions, formulas and units that could populate it, subject to approval |
| **Energy §2.2.5 Compliance Monitoring and Enforcement** | Still absent; every other sector has one. This needs content from the Energy department, not editing |
| **ICT and Water forward priorities** | Chapter 4 covers three of five sectors |
| **Moving Water operational tables to the annex** | Recommended in the advice note and not done here: captions use SEQ fields so renumbering is automatic, but relocating tables is a larger change better made with sight of the final layout. Would remove a further ~8 tables from the chapter |
| **Per-exhibit source lines** | The blanket statement covers most; exhibits drawing on WASAC, REG or NISR should still be cited individually |

---

## 8. Before sending to print

Open in Word and press **Ctrl+A then F9** to rebuild the three field-driven lists — table of contents, list of
figures and list of tables. Caption numbers are SEQ fields and renumber themselves; the page numbers in the three
lists will not update until the fields are refreshed.

---
---

# Second pass — table relocation and title harmonisation

**6 December 2026.** Applied to `Annual_Report_FY2025-26_CLEAN.docx` (same file, updated).
XSD validation passed · rendered at **120 pages** · **16,863 words**.

## 9. Water tables moved to the annex

Eight operational tables moved from §2.3.5 to a new annex section, **"Water and sanitation operational tables"**,
each carrying its source line and a numbered caption:

| Now | Table |
|---|---|
| Table 46 | Water Access in Areas Served by Water Access Rwanda Ltd, June 2025 and June 2026 |
| Table 47 | Water Access Rwanda Customers by Category, FY 2024/25 and FY 2025/26 |
| Table 48 | Water Treatment Plant Capacity and Production by Province, June 2025 and June 2026 |
| Table 49 | Water Production and Water Supplied to the Network, FY 2024/25 and FY 2025/26 |
| Table 50 | Water Access Rwanda Installed Production Capacity and Abstraction, FY 2024/25 and FY 2025/26 |
| Table 51 | Water Access Rwanda Water Supplied to the Network, FY 2024/25 and FY 2025/26 |
| Table 52 | WASAC Distribution Network Length by Period Laid, June 2026 |
| Table 53 | Faecal Sludge Treatment Plants Outside the City of Kigali, FY 2025/26 |

**§2.3.5 drops from 14 tables to 6.** The five that carry findings stay in the chapter and now have numbered
captions of their own — water access in WASAC areas, licensed rural operations by province, WASAC customers by
category, rural connections and billing coverage, and water supplied, billed and non-revenue water.

Twenty-one blank paragraphs left behind by the moved tables were collapsed.

## 10. All fourteen Water tables were uncaptioned

Every table in §2.3.5 previously had only a plain title line above it and no numbered caption, so none of them
appeared in the List of Tables. All now carry a numbered caption below the table, in the Caption style, matching
the rest of the report. This was the single largest title inconsistency in the document.

## 11. Titles harmonised document-wide

| Change | Count |
|---|---|
| **"Trend of" / "Trends of" → "Trend in"** | 16 captions |
| **Captions written as findings restated as titles** — e.g. *"Equipped international bandwidth grew faster (+58.7%) than bandwidth used (+33.0%)"* → *"Equipped and Used International Internet Bandwidth, FY 2024/25 and FY 2025/26"*; *"Active pay TV subscribers rose 56.2% to 193,312"* → *"Active Pay TV Subscribers, June 2025 and June 2026"*; *"Huye recorded the most radiation inspections (21)…"* → *"Radiation Inspections by District, FY 2025/26"* | 3 |
| **Case normalised to title case** — e.g. *"Fixed telephone penetration"*, *"Vehicles with valid licenses"*, *"Water end-user tariffs, urban"*, *"Schools and Health facilities connected by district"* | 14 |
| **Figure captions in body style given the Caption style** so they appear in the List of Figures (Figures 11, 28, 36, 43, 44, 55) | 6 |
| **Figure 43 caption split off the sentence it was glued to** | 1 |
| **"ICT Licenses Issued (Annex)" → "ICT Licenses Issued"** | 1 |

Captions written as findings were the most important of these: they date quickly, they repeat what the chart
already shows, and they read differently from every other caption in the report.

## 12. Numbering is now clean throughout

**All 121 captions are Caption-styled with SEQ fields** — none left in body text. Tables number **1 to 56** and
figures **1 to 65**, both sequential with no gaps or duplicates. Cached field values have been pre-set so the
numbers display correctly as soon as the document opens, before any field refresh.

## 13. Still outstanding

Unchanged from §7 above, plus one title item:

- **Figures 57, 58 and 59** are all captioned *"Staff Gender and Age Distribution"*, the second and third
  distinguished only by "(2)" and "(3)". These need the right titles from whoever produced the charts — naming
  them from the outside would risk mislabelling an exhibit.
- **Figures 53 and 56** are near-duplicates: *"Radiation Inspections by Province and Facility Type"* and
  *"Radiation Inspections by Province"*. One is understood to be a map; the caption should say so.

---
---

# Third pass — heading-level rule applied

**6 December 2026.** `Annual_Report_FY2025-26_CLEAN.docx` updated. 119 pages · XSD validation passed · rendered.

## 14. The rule

**Levels 1 to 4 are numbered; below level 4, letters.**

| Level | Form | Example |
|---|---|---|
| 1 | `2` | 2 Status of Regulated Sectors |
| 2 | `2.2` | 2.2 STATUS OF ENERGY |
| 3 | `2.2.2` | 2.2.2 Regulatory Environment |
| 4 | `2.2.2.3` | 2.2.2.3 Tariffs |
| 5 | `a.` `b.` `c.` | **a. Electricity** |
| 6 | `i.` `ii.` `iii.` | i. WASAC Group |

Letters restart under each level-4 parent; roman numerals restart under each level-5 parent.

**Assumption to confirm:** the rule you gave covers level 5. Level 6 exists only inside Water §2.3.5 (seven
headings) and has been set in roman numerals so it reads distinctly from level 5. If you would rather level 6 also
used letters, or would rather those seven were promoted or removed, say so and it is a small change.

## 15. What was inconsistent

Four different conventions were in use at level 5:

| Convention | Where | Example |
|---|---|---|
| No prefix at all | ICT, Energy, Water, Nuclear | `Electricity`, `Postal Boxes` |
| Numbered to five levels | Water §2.3.5 | `2.3.5.1.1 Operators` |
| Plain digits | Nuclear §2.5.4 | `1. Protecting Patients, Workers, and Communities` |
| **Correct letters** | Energy §2.2.4.3 | `a. Fuel storage capacity` |

Energy was already right. That pattern is now applied throughout.

## 16. Changes made — 63 headings

- **39 level-5 headings** lettered `a.` to `i.`, restarting under each parent.
- **7 level-6 headings** set in roman numerals, restarting under each parent.
- **9 level-4 headings carried no number at all** and have been numbered: Transport §2.4.4.1 to §2.4.4.4 and
  §2.4.5.1, Nuclear §2.5.3.1, §2.5.4.1 and §2.5.5.1.
- **Wording harmonised to title case on the same pass**, e.g. "Mobile money services" → "Mobile Money Services",
  "Liquid petroleum fuels" → "Liquid Petroleum Fuels", "Trend of Fixed broadband by speed" → "Fixed Broadband by
  Speed". Two typos fixed: "Ready Respond in an Emergency" → "Ready to Respond in an Emergency", and a trailing
  full stop removed from a heading.
- **One cross-reference updated**: the text referred to "(section 2.3.5.1.2)", which no longer exists under the
  new scheme; it now reads "(section 2.3.5.1 b)".

Chapters 1, 3, 4 and 5 keep unnumbered headings, which is the document's existing convention — only chapter 2 is
numbered.

## 17. Heading alignment harmonised

45 headings carried direct formatting that overrode their style: 27 alignment overrides (justified or centred
where the style is left-aligned) and 25 indent overrides. This is why, for example, "2.2.2.2 Strategic Regulatory
Initiatives" sat centred between two left-aligned siblings. All now inherit their heading style. The centring on
the "FY 2025/26 in Numbers" display page was left as it is.

## 18. Verified

A rule check over every heading in the document reports **zero violations**: no level-4 heading without a number,
no level-5 heading without a letter, no level-6 heading without a roman numeral, and no lettering above level 4.
