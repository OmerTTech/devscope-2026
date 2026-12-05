# DevScope 2026 — "Developer in the Age of AI"

A data analytics project that visualises how AI is reshaping the developer
profession, based on the **Stack Overflow Developer Survey 2026**, presented
across 9 panels.

**N = 28,941 respondents · 109 countries** — raw data supplied as a 39-column CSV.

| Excel version | Power BI version |
|:---:|:---:|
| ![Excel infographic](DevScope_2026_Excel.png) | ![Power BI dashboard](DevScope_2026-PBIX.png) |
| 9 percentage-based panels | The same data as a Power BI dashboard |

---

## Key findings

| # | Metric | Result | Base (N) |
|---|--------|--------|----------|
| 1 | Developers using AI tools | **91.3%** | 28,941 |
| 2 | AI usage among developers with 6+ years of experience | **94.0%** | 13,779 |
| 3 | AI usage among respondents without professional coding experience | 81.3% | 1,635 |
| 4 | Most-used tool — Anthropic Claude Code | **34.0%** | 19,167 |
| 5 | Second — GitHub Copilot | 15.1% | 19,167 |
| 6 | Developers who trust AI-written code (fully + mostly) | **16.1%** | 10,124 |
| 7 | Developers who do not trust AI code at all | 19.9% | 10,124 |
| 8 | Most widespread language — Python | 62.7% | 28,941 |
| 9 | JavaScript / SQL | 61.3% / 50.8% | 28,941 |
| 10 | Expect to write more code with AI | **60.0%** | 19,924 |
| 11 | Expect to write less code with AI | 8.2% | 19,924 |
| 12 | Largest respondent groups: United States / India / Germany | 2,657 / 2,583 / 1,890 | 28,941 |

> The bases differ because not every question was asked of everyone: 10,124
> answered the trust question, 9,799 the workload question, 19,924 the
> expectation question, and 19,167 named a single most-used tool. Blank answers
> are excluded from the base, and every panel shows its own N at the bottom.

---

## Files

| File | What it is |
|------|------------|
| `devscope_2026.csv` | Cleaned dataset — 28,941 rows × 39 columns |
| `DevScope_2026.pbix` | Power BI dashboard — all queries, measures and visuals |
| `DevScope_2026-PBIX.png` | Screenshot of the Power BI version |
| `DevScope_2026_Excel.png` | Infographic built in Excel |
| `DevScope_2026_LinkedIn.md` | Text of the LinkedIn post |

---

## Methodology

1. **Loading** — the raw survey export (39 columns) was imported; data types and
   missing answers were checked.
2. **Cleaning** — categorical answers were normalised to a single spelling
   (spacing and symbol variants) and HTML leftovers such as `<em>` were removed.
3. **Multi-select questions** — questions such as "languages you use" were split
   into individual 0/1 columns: `uses_python`, `uses_javascript`,
   `uses_typescript`, `uses_java`, `uses_csharp`, `uses_cpp`, `uses_go`,
   `uses_rust`, `uses_php`, `uses_sql`. Percentages are computed over all
   respondents who answered.
4. **Grouping** — cross-tabulations by experience (`code_yrs`), age
   (`age_range`), country (`country`) and AI usage (`ai_user`).
5. **Rounding** — all percentages are rounded to one decimal place; rounding
   differences never exceed ±0.1 percentage points.
6. **Visualisation** — two versions from the same dataset: a panel-by-panel
   infographic in Excel and a Power BI dashboard.

**Tools:** Microsoft Excel (cleaning, percentage calculations, infographic) ·
Power BI Desktop (dashboard).

---

## Verifying the numbers

### In Excel

Open `devscope_2026.csv` via Data → From Text/CSV. In the `ai_user` column
1 = uses AI tools and 0 = does not. `=AVERAGE(ai_user)` returns **0.913**.
Use `COUNTIF` on `ai_trust` for the trust shares and `AVERAGEIFS` on `code_yrs`
for AI usage by experience group.

### In Power BI

Open `DevScope_2026.pbix` — the Data view holds every column, and the Report
view holds the 9 panels together with their measures.

### Quick check script (optional — Python was not used to build the project)

```python
import csv

rows = list(csv.DictReader(open("devscope_2026.csv", encoding="utf-8")))

print(len(rows))                                        # 28941
print(len(rows[0]))                                     # 39
print(round(100 * sum(r["ai_user"] == "1" for r in rows) / len(rows), 1))  # 91.3
```

---

## Source & licence

- **Data:** Stack Overflow Developer Survey 2026, published under the
  [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) licence. The dataset
  is included here for analysis purposes only; credit the source when reusing it.
- **Calculations, charts and text:** Omer Tapdiqov.

## Author

**Omer Tapdiqov** — Baku Business University, project for the VSA course.
Instructor: Ramin Kazimov.
