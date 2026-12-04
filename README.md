# ScanTax: Receipt Extraction Accuracy & Review-Flag Dashboard

**AC 547 Final Project · Track B (Build) · University of Alabama · Fall 2026**

ScanTax reads receipt images, pulls out the **vendor, date, and total**, and suggests a **Schedule C expense category**. It also **flags transactions that a person should review**. The product is an interactive Streamlit dashboard. It lets an accountant or bookkeeper see **how accurate the tool is, where it goes wrong, and whether its review flags catch the errors**.

> **Scope note.** After instructor feedback on our proposal, we narrowed the project. Building a better receipt reader is no longer the main work. The main work is **measuring and showing how accurate the reader is**. We run a batch of labeled receipts through the tool, and the dashboard shows where the tool succeeds and fails. See [Design Changes](#design-changes-from-the-proposal).

---

## Table of Contents
1. [Questions the Dashboard Answers](#questions-the-dashboard-answers)
2. [Key Insights](#key-insights)
3. [Data Sources](#data-sources)
4. [Repository Structure](#repository-structure)
5. [How to Run](#how-to-run)
6. [Pipeline Overview](#pipeline-overview)
7. [How Accuracy Is Measured](#how-accuracy-is-measured)
8. [Verification & Testing](#verification--testing)
9. [Traceability](#traceability)
10. [User Feedback](#user-feedback)
11. [Design Changes from the Proposal](#design-changes-from-the-proposal)
12. [Limitations](#limitations)
13. [Keeping the Dashboard Current](#keeping-the-dashboard-current)
14. [Team & Contributions](#team--contributions)

---

## Questions the Dashboard Answers

The dashboard is for an **accountant, bookkeeper, or engagement manager** who is deciding whether to rely on AI-extracted receipt data and how much of it to review manually.

1. **How accurate is extraction, field by field?** Does the tool read totals more reliably than dates or vendor names?
2. **Where does it fail?** Do error rates differ by receipt type, such as restaurant vs. retail, printed vs. faded, or long vs. short receipts?
3. **How much gets flagged for review?** What share of transactions would a person still need to look at?
4. **Do the flags catch the errors?** Of the transactions the tool got wrong, how many did it flag, and how many flags were unnecessary?
5. **Which Schedule C categories get confused with each other?** For example, how often are Meals classified as Supplies?

## Key Insights

> *Fill in after running the final evaluation batch. Every number must come from `outputs/metrics/` (see [Traceability](#traceability)).*

1. **Insight 1:** _e.g., "Totals were extracted correctly X% of the time, but dates only Y%, mostly because of nonstandard formats."_
2. **Insight 2:** _e.g., "Flags caught X of Y extraction errors (Z% catch rate), at the cost of reviewing W% of all receipts."_
3. **Insight 3:** _e.g., "The most common category confusion was ___ → ___, driven by mixed-use vendors such as big-box retailers."_

---

## Data Sources

All data is public or created by the team. **No confidential or client data is used.**

| Dataset | What it contains | How we use it | Source |
|---|---|---|---|
| **ICDAR 2019 SROIE** | Scanned receipts with labeled company, date, address, total | Ground truth for vendor/date/total extraction accuracy | ICDAR 2019 SROIE competition (see `data/README_data.md` for download steps) |
| **CORD** | Receipts with line-item and total labels | Additional extraction test set; line items help category suggestions | CORD dataset (see `data/README_data.md`) |
| **Team-labeled demo set** | Small set of receipts our team created or labeled, **including a Schedule C category label** for each | Live demo and category-level accuracy (the confusion matrix) | `data/demo/` (created by the team; contains no personal information) |

**Important:** SROIE and CORD do **not** include Schedule C categories. All category accuracy, including the confusion matrix, is measured **only on receipts our team labeled by hand**. Labeling rules are documented in `docs/labeling_guide.md`.

Raw datasets are not committed because of their size and licensing. Run `python src/get_data.py` or follow `data/README_data.md`. A **cached copy of the processed demo data** is in `data/processed/`, so the live demo runs without an internet connection.

---

## Repository Structure

```
scantax/
├── README.md
├── requirements.txt
├── app.py                      # Streamlit dashboard entry point
├── data/
│   ├── README_data.md          # How to obtain SROIE / CORD
│   ├── demo/                   # Team-created/labeled demo receipts + labels.csv
│   └── processed/              # Cached, cleaned outputs used by the dashboard
├── src/
│   ├── get_data.py             # Download / unpack public datasets
│   ├── ocr_extract.py          # OCR + field extraction (vendor, date, total)
│   ├── clean.py                # Standardize dates, amounts, vendor names
│   ├── classify.py             # Rule-based Schedule C category suggestion
│   ├── flagging.py             # Review-flag logic (confidence + rules)
│   ├── evaluate.py             # Compare predictions to labels; compute metrics
│   └── run_batch.py            # Runs the full pipeline on a labeled batch
├── notebooks/
│   └── evaluation_walkthrough.ipynb  # Narrated walkthrough of metrics
├── outputs/
│   └── metrics/                # Saved metric tables feeding the dashboard
├── tests/
│   ├── test_clean.py           # Known-answer tests for cleaning functions
│   ├── test_evaluate.py        # Metrics checked against hand calculations
│   └── excel_checks/           # Excel workbooks reproducing dashboard figures
├── docs/
│   ├── labeling_guide.md       # How we assigned Schedule C labels
│   ├── user_feedback.md        # Feedback log and fixes
│   └── screenshots/            # Backup for the live demo
└── slides/
```

---

## How to Run

**Requirements:** Python 3.10+ and a local OCR engine (see `requirements.txt` for the engine we used and how to install it).

```bash
# 1. Clone the repository
git clone <repo-url>
cd scantax

# 2. Install dependencies
pip install -r requirements.txt

# 3. (Optional) Download the public datasets and re-run the batch evaluation
python src/get_data.py
python src/run_batch.py --dataset sroie --out outputs/metrics/

# 4. Launch the dashboard (uses cached data in data/processed/)
streamlit run app.py
```

Run the tests:
```bash
pytest tests/
```

---

## Pipeline Overview

```
Receipt image
   → OCR (raw text)
   → Field extraction (vendor, date, total + confidence)
   → Cleaning (standardize date format, amounts to 2 decimals, normalize vendor names)
   → Category suggestion (Schedule C rules on vendor + line items)
   → Review flag (low confidence, missing field, ambiguous vendor, rule conflict)
   → Evaluation (compare to labels)
   → Dashboard
```

All processing, extraction, classification, flagging, and metric calculations are written in **Python**. Streamlit is used only for the interface.

**Category suggestion** uses transparent rules (vendor keyword lists, plus line-item keywords where available) so that each suggestion can be explained. Mixed-use vendors (e.g., big-box retailers) are **flagged** instead of being assigned a deductible category automatically, because the receipt alone cannot show business purpose.

**Flagging rules** (documented in `src/flagging.py`) include:
- OCR or extraction confidence below a set threshold
- Any of vendor, date, or total missing or unparseable
- Vendor on the mixed-use list
- Category rules returning more than one candidate, or none

---

## How Accuracy Is Measured

The labeled batch is run through the full pipeline, and every prediction is compared to its label. Our matching rules:

| Field | Counted as correct when… |
|---|---|
| **Total** | Extracted amount equals the label after rounding to the cent |
| **Date** | Extracted date, standardized to YYYY-MM-DD, equals the labeled date |
| **Vendor** | Normalized vendor name matches the label (case, punctuation, and extra spaces removed; similarity threshold documented in `src/evaluate.py`) |
| **Category** | Suggested Schedule C category equals the team's hand label (demo set only) |

### Views in the dashboard

1. **Field accuracy:** % correct for vendor, date, and total, overall and filtered by dataset or receipt type.
2. **Error breakdown by receipt type:** where errors concentrate (e.g., restaurant vs. retail, image quality, receipt length).
3. **Review workload:** % of receipts flagged, and the main reason for each flag.
4. **Flag effectiveness (2×2 matrix):** each receipt is classified as flagged or not flagged, and as having any error or none.

   |  | **Has an error** | **No error** |
   |---|---|---|
   | **Flagged** | Caught error ✅ | Unnecessary review |
   | **Not flagged** | **Missed error ⚠️** | Correctly passed ✅ |

   - **Error catch rate (recall)** = caught errors ÷ all receipts with errors
   - **Flag precision** = caught errors ÷ all flagged receipts
   - From an internal-control standpoint, **missed errors** are the cell that matters most, because they go straight into the books without review.

5. **Category confusion matrix (multi-class):** rows show the true Schedule C category and columns show the suggested category. Values on the diagonal are correct. Each value off the diagonal shows one specific mix-up (e.g., true *Meals* suggested as *Supplies*). Per-category precision and recall are shown beside the matrix.

Interactive controls (dataset, receipt type, category, date range, flag status, flag reason) recompute every view.

---

## Verification & Testing

The dashboard figures are checked in three ways:

1. **Against original labels.** `src/evaluate.py` compares each extracted value directly to the dataset's labels. Mismatches are saved in `outputs/metrics/errors.csv` for inspection.
2. **Against hand and Excel calculations.** For a fixed sample, field accuracy, flag rate, catch rate, and the confusion-matrix counts are recomputed independently in Excel (`tests/excel_checks/`). The results must match the dashboard exactly.
3. **Known-answer unit tests.** `tests/` contains `pytest` cases with inputs and expected outputs worked out by hand (e.g., `"12/03/2019"` → `2019-12-03`, `"RM 1,234.50"` → `1234.50`, and a small confusion matrix calculated on paper).

---

## Traceability

Every figure on the dashboard can be traced back to its source:
- Each receipt keeps its **original file ID** through every pipeline stage.
- Metric tables in `outputs/metrics/` are produced only by `src/evaluate.py`, never edited by hand.
- The dashboard includes a **drill-down view**. Clicking any metric or matrix cell lists the receipts behind it, with the image, the raw OCR text, the extracted values, and the label side by side.

---

## User Feedback

At least one person who had never seen the dashboard tested it before the presentation. Their comments and our fixes are logged in `docs/user_feedback.md`:

| What confused them | What we changed |
|---|---|
| _to be completed_ | _to be completed_ |

---

## Design Changes from the Proposal

| Proposal | Final design | Why |
|---|---|---|
| Train our own receipt-reading model | Use an existing OCR engine plus our own extraction and cleaning logic; spend most of the effort on evaluation | Instructor guidance: training a model is too large for the project scope, and the analytics are the deliverable |
| Dashboard centered on uploading and categorizing receipts | Dashboard centered on **accuracy, error patterns, review workload, and flag effectiveness** | Track B requires a tool for exploring data that reveals insights |
| Category accuracy on public datasets | Category accuracy on a **team-labeled set** | Public datasets do not have Schedule C labels |
| Sample/placeholder results in the prototype | Results come from real labeled batches | Requirement for a tool that runs end to end on real data |

---

## Limitations

- **The datasets are not U.S. receipts.** SROIE is Malaysian and CORD is Indonesian, so formats, currencies, tax lines, and vendors differ from what a U.S. Schedule C filer would submit. Accuracy on U.S. receipts may differ.
- **Small category sample.** The confusion matrix uses only our hand-labeled receipts, so the category rates have wide uncertainty.
- **Labeling judgment.** Schedule C labels reflect our team's judgment, made without knowing business purpose. Two labelers might disagree.
- **Deductibility is not decided here.** A receipt shows *what* was bought, not *why*. ScanTax suggests categories and flags uncertainty. It **does not determine deductibility** and does not replace an accountant's professional judgment.
- **Rule-based classification** will miss vendors and items not in our keyword lists.
- **Image quality.** Results depend heavily on scan quality. Photos taken by phone in poor lighting were not well represented in the evaluation data.

## Keeping the Dashboard Current

- **Data refresh:** add newly labeled receipts to `data/demo/` (or a new batch folder), then run `python src/run_batch.py` to regenerate `outputs/metrics/`.
- **Rule maintenance:** review the vendor and keyword lists in `src/classify.py` and the mixed-use vendor list each period, especially for vendors that appear in the missed-error cell.
- **Threshold tuning:** revisit the confidence threshold in `src/flagging.py` when the catch rate or review workload drifts.
- **Tax rule changes:** check category mappings against the current year's Schedule C instructions (IRS Form 1040 Schedule C) each filing season.

---

## Team 

| Member |
| [Winston Hill] |
| [Elijah Gillette] |
| [Nolan Kostenko] |
| [Joey Dollard] |
| [Dylan Roulaine] |

Each member committed their own work from their own GitHub account (see the commit history).

**AI assistance disclosure:** _List any AI tools used (e.g., for code help or documentation drafting) and how their output was reviewed._

**Course:** AC 547 · University of Alabama · Presentation: 7 December 2026